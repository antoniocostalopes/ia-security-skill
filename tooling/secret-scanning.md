# Secret Scanning — gitleaks / trufflehog

> Deteta segredos (API keys, tokens, chaves privadas, credenciais) no código **e no histórico git** — onde a análise por IA num único snapshot não chega. Reforça a categoria [`../analises/08-tokens.md`](../analises/08-tokens.md). Proveniência: `[tool:secret-scan]`.

## Porquê uma ferramenta dedicada

A IA lê o estado atual dos ficheiros. Um segredo **removido num commit recente mas ainda no histórico** continua comprometido (qualquer um com o repo faz `git log -p` e encontra-o) — e isso a IA não vê sem percorrer o histórico. Os scanners de segredos varrem todos os commits e têm entropy detection + centenas de regras de provider.

## Deteção (escada de fallback — funciona em qualquer SO)

O **gitleaks tem binário nativo para Windows, macOS e Linux** (ao contrário do Semgrep) — é a opção mais portável. Docker como fallback universal.

```bash
gitleaks version                                     # 1. binário nativo (qualquer SO)
trufflehog --version                                 # 1b. alternativa nativa
docker run --rm zricethezav/gitleaks:latest version  # 2. Docker (qualquer SO)
# 3. nenhum → salta sem erro, regista nos anexos
```

## Comandos (read-only)

```bash
# gitleaks — working tree + histórico completo, output JSON
gitleaks detect --source=<path> --report-format=json --report-path=/tmp/gitleaks.json --redact

# só o estado atual (sem histórico), mais rápido
gitleaks detect --source=<path> --no-git --report-format=json --report-path=/tmp/gitleaks.json --redact

# trufflehog — filesystem ou git, só resultados verificados
trufflehog filesystem <path> --json --only-verified
trufflehog git file://<path> --json
```

Notas:
- **`--redact`** (gitleaks) / não imprimir o segredo em claro. Coerente com offline-by-design: o valor do segredo nunca sai para fora nem fica no relatório em claro — reporta-se `ficheiro:linha`, tipo de segredo e os últimos 4 chars no máximo.
- **`--only-verified`** (trufflehog) valida o segredo contra o provider via rede. **Requer autorização explícita** (faz pedidos externos) — por omissão usar a deteção offline.

## Parsing

```
{
  ficheiro:   File / SourceMetadata.Filesystem.file
  linha:      StartLine
  tipo:       RuleID / DetectorName   (ex: aws-access-key, github-pat, private-key)
  commit:     Commit (se vier do histórico)
  fonte:      [tool:secret-scan]
}
```

## Mapeamento e severidade

Categoria da skill: **Tokens / secrets** (e cruza com **Exposição de dados** se for PII/credencial de produção).

| Tipo de segredo | Ponto de partida (a IA ajusta) |
|---|---|
| Chave de produção viva (cloud, pagamento, DB) | **Crítico** |
| Token/PAT com escopo amplo | Alto |
| Segredo em histórico mas já rotacionado | Médio → Baixo (ainda assim reporta a má prática) |
| Exemplo/placeholder/teste (`sk_test_`, `PLACEHOLDER`, fixtures) | **Falso positivo** — descarta |

## Regras da skill na Fase 5

- **Distingue segredo real de placeholder/fixture.** O scanner não sabe o contexto; a IA sim. `sk_test_...`, `EXAMPLE`, `PLACEHOLDER`, ficheiros `.example`/`tests/` → descartar como falso positivo (ver [`../analises/00-falsos-positivos-comuns.md`](../analises/00-falsos-positivos-comuns.md)).
- **Segredo no histórico ⇒ comprometido.** Mesmo que já não esteja no working tree, recomenda **rotação** da chave (removê-la do código não chega — está no git para sempre sem rewrite de histórico).
- **Nunca incluir o valor do segredo em claro** no relatório. Só localização, tipo e prova mínima.
- Segredo + uso confirmado pela IA (a chave é mesmo usada em código de produção) → confidence alta, fonte `secret-scan + IA`.
