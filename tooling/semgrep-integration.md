# Semgrep — Integração SAST

> Scanner SAST multi-linguagem, rápido, baseado em regras. É a camada determinística principal. Carregar só na Fase 1.5 e só se `semgrep` existir e o developer autorizar. Proveniência: `[tool:semgrep]`.

## Deteção (escada de fallback — funciona em qualquer SO)

Tenta por ordem e usa o primeiro que responder. **Windows nativo não corre `semgrep-core`** — por isso o degrau Docker existe.

```bash
semgrep --version                      # 1. binário nativo (Linux/macOS/WSL)
docker run --rm semgrep/semgrep semgrep --version   # 2. Docker (qualquer SO)
# 3. nenhum → salta sem erro, a IA cobre, regista nos anexos
```

## Comandos (read-only)

Correr a partir da raiz do projeto auditado. Nunca escreve no projeto — só lê e emite relatório para um ficheiro temporário do SO (`/tmp` em Unix, `%TEMP%` em Windows). O agente adapta a shell (PowerShell/bash) e os paths.

```bash
# --- Degrau 1: binário nativo ---
# Pack próprio da skill, offline (preferido):
semgrep scan --config=./tooling/rules --sarif --output=<tmp>/semgrep.sarif --metrics=off <path>
# Registry oficial (precisa de rede):
semgrep scan --config=auto --sarif --output=<tmp>/semgrep.sarif --metrics=off <path>

# --- Degrau 2: Docker (qualquer SO, incl. Windows) ---
# Monta o projeto em /src dentro do container:
docker run --rm -v "<path>:/src" -v "<repo>/tooling/rules:/rules" semgrep/semgrep \
  semgrep scan --config=/rules --sarif --output=/src/.semgrep.sarif --metrics=off /src
# (lê o SARIF de <path>/.semgrep.sarif e apaga-o no fim — não deixar artefactos no projeto)
```

Notas:
- `--metrics=off` — não envia telemetria. Coerente com offline-by-design.
- `--config=auto` precisa de rede (vai buscar regras ao registry). Se o developer exigir 100% offline, usa só `--config=./tooling/rules` (regras locais) e diz no relatório que a cobertura Semgrep foi limitada às regras locais.
- Para diff/PR: `semgrep ci` ou `--baseline-commit <sha>` limita aos ficheiros mudados.

## Parsing do SARIF

Cada `result` no SARIF vira um candidato:

```
{
  ficheiro:   runs[].results[].locations[].physicalLocation.artifactLocation.uri
  linha:      runs[].results[].locations[].physicalLocation.region.startLine
  regra:      runs[].results[].ruleId
  severidade: runs[].results[].level   (error/warning/note)
  mensagem:   runs[].results[].message.text
  fonte:      [tool:semgrep]
}
```

## Mapeamento regra → categoria universal

Mapeia o `ruleId` para uma das 24 categorias da skill para coerência no relatório. Exemplos:

| Padrão no ruleId | Categoria da skill |
|---|---|
| `sql`, `tainted-sql`, `formatted-sql-string` | SQL Injection |
| `xss`, `raw-html`, `dangerouslySetInnerHTML` | XSS |
| `command-injection`, `os-command`, `subprocess-shell` | Server-side injections |
| `ssrf`, `request-forgery` | Open Redirect / SSRF |
| `hardcoded`, `secret`, `api-key`, `jwt` | Tokens / secrets |
| `path-traversal`, `lfi` | Server-side injections |
| `weak-hash`, `insecure-cipher`, `md5`, `des` | Criptografia |
| `cors`, `csrf`, `missing-auth` | conforme (Headers / CSRF / Permissões) |
| `deserialization`, `pickle`, `yaml-load` | Server-side injections |

Se não houver mapa óbvio, classifica pela mensagem e marca a categoria como "(via Semgrep)".

## Regras da skill na Fase 5

- Candidato Semgrep **não é achado** até a IA o confirmar no contexto (fluxo, sanitização a montante, exploitabilidade real).
- Semgrep + IA a apontar o mesmo `ficheiro:linha` → confidence sobe, fonte = `Semgrep + IA`.
- Semgrep sozinho num sink que a IA vê sanitizado → **descarta**, regista motivo nos falsos positivos.
- A severidade final é da skill, não o `level` do Semgrep (ver [`README.md`](README.md#mapeamento-de-severidade)).

## Pasta de regras locais da skill

`./tooling/rules/` contém um pack Semgrep **próprio**, distilado dos catálogos `analises/`/`linguagens/`/`frameworks/` — corre-o offline com `--config=./tooling/rules`. Cobertura atual e como expandir em [`rules/README.md`](rules/README.md). Usa este pack **antes** de `--config=auto`: é offline, afinado para baixo ruído, e cada regra mapeia para uma das 24 categorias universais da skill.
