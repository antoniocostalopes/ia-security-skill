# Pack de Regras Semgrep — próprio da skill

> Regras Semgrep **distiladas dos catálogos da skill** (`analises/`, `linguagens/`, `frameworks/`). Convertem o conhecimento que a IA lê como prosa em deteção determinística e reproduzível. Corre offline com `semgrep scan --config=./tooling/rules`.

## Princípio

Não são regras copiadas de terceiros — cada regra sai de um padrão já documentado num `analises/*.md`, com:

- `metadata.category` que **mapeia para uma das 24 categorias universais** da skill (coerência no relatório)
- `metadata.cwe` e `metadata.confidence`
- `metadata.source` apontando o catálogo de origem (rastreabilidade)
- `pattern-not` que codifica os **falsos positivos conhecidos** de [`../../analises/00-falsos-positivos-comuns.md`](../../analises/00-falsos-positivos-comuns.md) — o caso seguro (prepared statement, sanitização, placeholder) é excluído

## Cobertura atual (categorias core)

| Ficheiro | Categoria universal | Linguagens | Destilado de |
|---|---|---|---|
| `secrets.yml` | Tokens / secrets | generic | `analises/08-tokens.md` |
| `sqli.yml` | SQL Injection | php, python, js/ts | `analises/02-sql-injection.md` |
| `xss.yml` | XSS | js/ts, php | `analises/01-xss.md` |
| `injection.yml` | Server-side injections | python, php | `analises/19-injection-server-side.md` |
| `crypto.yml` | Criptografia | python, js/ts, php, java | `analises/13-criptografia.md` |

Estas são as categorias **pattern-matcháveis**. Categorias contextuais — IDOR/authz, business logic, race conditions, attack chains — **não** têm regras (não são SAST-amenable) e continuam a ser cobertas só pela IA. Ver a divisão em [`../README.md`](../README.md).

## Como a skill usa o pack (Fase 1.5)

```bash
# offline, só regras da skill
semgrep scan --config=./tooling/rules --sarif --output=/tmp/semgrep.sarif --metrics=off <path>
```

Os resultados entram como **candidatos** `[tool:semgrep]` — não viram achados até a IA os confirmar no contexto (Fase 2-5). Detalhe do fluxo em [`../semgrep-integration.md`](../semgrep-integration.md).

## Estado e expansão

- **Starter set, conservador.** Severidade e `pattern-not` afinados para baixo ruído; a severidade final do relatório é sempre a da skill, não o `level` do Semgrep.
- **Verificação:** YAML válido (todos os ficheiros parseiam). A validação semântica completa (`semgrep --validate --config=./tooling/rules`) corre **no CI em Linux** — ver o job `semgrep-rules` em `.github/workflows/validate.yml`. O Semgrep não corre em Windows nativo (precisa de Linux/macOS/WSL), por isso a validação vive no CI, não na máquina do developer.
- **Expansão por categoria:** próximos candidatos a ganhar regras — `ssrf-redirect`, `headers-config`, `uploads`, e packs por linguagem em `rules/lang/`. Usa a metodologia do `semgrep-rule-creator` (Trail of Bits) aplicada aos catálogos, nunca copiando regras de terceiros.

## Manutenção

Quando um catálogo (`analises/*.md`) ganha um padrão novo, avalia se é pattern-matchável e, se sim, adiciona a regra correspondente aqui — mantendo `metadata.source` para rastreabilidade entre prosa e regra.
