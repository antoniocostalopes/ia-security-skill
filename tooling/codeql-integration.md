# CodeQL — Dataflow / Taint Analysis

> Motor de análise semântica da GitHub. Mais lento e pesado que Semgrep, mas faz **dataflow/taint cross-file** real — materializa o que o [`../analises/00-tecnicas-verificacao.md`](../analises/00-tecnicas-verificacao.md) descreve a olho. Reservar para **deep audit**, não para triagem rápida. Proveniência: `[tool:codeql]`.

## Quando usar

- Auditoria completa de código fonte de alto valor (auth, pagamentos, multi-tenant).
- Quando interessa **provar o fluxo source → sink** (input do utilizador até query/comando), não só fazer pattern match.
- **Não** usar em quick scan nem em projetos sem build reproduzível para linguagens compiladas (Java/C#/Go/C++ precisam de build; JS/TS/Python/Ruby não).

## Deteção

```bash
codeql --version    # se falhar → indisponível, salta sem erro
```

O **CodeQL CLI é cross-platform** — bundle oficial para Windows, macOS e Linux (sem `semgrep-core`/OCaml envolvido). Se não estiver no PATH, salta para Semgrep + IA. Pela exigência de build em linguagens compiladas, reserva-o para deep audit em ambiente preparado (tipicamente CI), não para correr ad-hoc em qualquer máquina.

## Comandos (read-only no projeto)

A base de dados CodeQL é escrita num diretório **temporário fora do projeto**, nunca dentro do código auditado.

```bash
# 1. Criar a base de dados (linguagens interpretadas: sem build)
codeql database create /tmp/codeql-db --language=javascript --source-root=<path> --overwrite

#    Linguagens compiladas precisam do comando de build:
codeql database create /tmp/codeql-db --language=java --command='<build cmd>' --source-root=<path> --overwrite

# 2. Correr as queries de segurança e emitir SARIF
codeql database analyze /tmp/codeql-db \
  --format=sarifv2.1.0 --output=/tmp/codeql.sarif \
  codeql/<lang>-queries:codeql-suites/<lang>-security-extended.qls
```

Usa o suite `security-extended` (mais recall) ou `security-and-quality`. Limpa `/tmp/codeql-db` no fim.

## Parsing do SARIF

Igual ao Semgrep ([`semgrep-integration.md`](semgrep-integration.md#parsing-do-sarif)), mais o **path do dataflow** quando presente:

```
codeThreadFlows / relatedLocations  →  cadeia source → ... → sink
```

Esse path é ouro para a secção de exploração do achado: mostra exatamente por onde o input contaminado viaja. Inclui-o resumido na "Explicação"/"Exploração" do achado.

## Mapeamento regra → categoria

As queries CodeQL já trazem CWE no metadata (`@tags`, `properties.cwe`). Mapeia pelo CWE:

| CWE | Categoria da skill |
|---|---|
| CWE-89 | SQL Injection |
| CWE-79 | XSS |
| CWE-78 / CWE-77 | Server-side injections (command) |
| CWE-22 | Server-side injections (path traversal/LFI) |
| CWE-918 | Open Redirect / SSRF |
| CWE-502 | Server-side injections (deserialization) |
| CWE-327 / CWE-328 | Criptografia |
| CWE-200 | Exposição de dados |
| CWE-352 | CSRF |

## Regras da skill na Fase 5

- Um achado CodeQL com **dataflow path completo** é forte evidência → confidence alta (mas a IA confirma que o source é mesmo controlável pelo atacante).
- CodeQL + IA no mesmo sink → fonte `CodeQL + IA`, confidence máxima.
- A severidade final é da skill (exploitabilidade real), não o `security-severity` do CodeQL.
- O custo é alto: se o tempo/ambiente não permitir build, regista "CodeQL não corrido (sem build)" nos anexos e cai para Semgrep + IA.
