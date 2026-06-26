# Tooling — Camada Determinística (opcional)

> Integrações com scanners externos que dão à skill uma camada **reproduzível e de recall alto** por baixo do raciocínio da IA. Carregadas na **Fase 1.5** do workflow, e **só** quando o binário existe e o developer autoriza. Sem ferramentas, a auditoria corre 100% IA como sempre — esta camada é aditiva, nunca um requisito.

## Filosofia: tools-first, knowledge-anchored, graceful degradation

```
Ferramentas (Camada 1)  →  recall alto, determinístico, barato
        ↓ candidatos com ficheiro:linha + [tool:<nome>]
IA (Camada 2)           →  contexto, cross-file, business logic, attack chains
        ↓
Reconciliação (Fase 5)  →  dedupe, confirma, mata falsos positivos, confidence
```

- **As ferramentas não decidem.** Produzem *candidatos*. A IA confirma, contextualiza e filtra antes de qualquer coisa entrar no relatório. Um SAST grita "SQLi" num sink já sanitizado a montante — a IA vê o fluxo e descarta.
- **A IA não é substituída.** Business logic, IDOR, race conditions, authz, attack chains — nada disto sai de Semgrep/CodeQL. É a mais-valia da skill sobre SAST puro.
- **Proveniência sempre.** Cada achado carrega a fonte (`IA`, `Semgrep`, `CodeQL`, `secret-scan`, ou combinação) para a coluna "Fonte" do relatório. Mostra rigor e reprodutibilidade ao cliente.

## Sem dependência de outras skills

Esta camada deteta **binários CLI** diretamente (`semgrep`, `codeql`, `gitleaks`/`trufflehog`). **Não** exige que skills de terceiros estejam instaladas. Mantém-se a promessa "git clone único, zero config": se as ferramentas não estiverem lá, salta-se.

## Portabilidade — funciona em qualquer equipamento

**O runtime é o Claude Code, e é ele a camada de portabilidade.** O núcleo da skill usa as tools nativas do Claude Code — `Read`, `Grep`, `Glob` para analisar, `Edit` para aplicar fixes — que são cross-platform por construção. Por isso a auditoria completa (`/audita`), o mapa de postura, o score e a remediação (`/blinda`) **funcionam em qualquer equipamento onde o Claude Code corra** (Windows, macOS, Linux, web, IDE), sem instalar nada. Esta camada de ferramentas é **aditiva** — nunca um requisito para a skill produzir resultado.

Para os scanners externos (única parte sensível ao SO), o agente Claude Code já sabe em que sistema está e usa a sua própria shell tool (`Bash` em Unix, `PowerShell` em Windows). Os comandos abaixo são **ilustrativos** — o agente adapta-os ao host.

A única parte sensível ao SO são os scanners externos. Para que também eles funcionem em qualquer equipamento (incluindo Windows, onde o `semgrep-core` nativo não corre), cada scanner tenta uma **escada de fallback**, por ordem, e usa o primeiro que funcionar:

```
1. Binário nativo no PATH      (semgrep / codeql / gitleaks)   → mais rápido
2. Docker                      (docker run --rm ...)           → funciona em qualquer SO com Docker
3. Saltar com nota             → a IA cobre a categoria; regista "scanner indisponível" nos anexos
```

Regras de portabilidade:
- **Nunca falhar por falta de ferramenta.** Se nenhum degrau da escada funcionar, salta-se sem erro e a auditoria continua 100% IA.
- **Comandos são ilustrativos.** O agente adapta-os à shell do host (PowerShell no Windows, bash em Unix) e às convenções de path. Os `/tmp/...` nos exemplos representam o diretório temporário do SO (`%TEMP%` no Windows).
- **Windows nativo:** o `semgrep-core` (OCaml) não corre nativamente — usa o degrau Docker (`docker run --rm semgrep/semgrep`) ou WSL. O gitleaks tem binário Windows nativo; o CodeQL CLI é cross-platform por download.

## Deteção e autorização

Antes de correr qualquer scanner:

1. **Autorização** — confirmada na Fase 0 (scoping). Correr ferramentas locais é uma ação que o developer deve permitir.
2. **Disponibilidade** — verifica se o binário existe (ex: `semgrep --version`). Se falhar, salta esse scanner sem erro e regista "scanner indisponível" nos anexos do relatório.
3. **Read-only** — todos os comandos aqui são de leitura/análise. Nenhum scanner escreve no projeto auditado. Coerente com os guardrails offline-by-design e de contenção do [`SKILL.md`](../SKILL.md).

## Scanners cobertos

| Ficheiro | Ferramenta | Para quê | Tag de proveniência |
|---|---|---|---|
| [`semgrep-integration.md`](semgrep-integration.md) | Semgrep | SAST multi-linguagem por regras (+ pack próprio em [`rules/`](rules/README.md)) | `[tool:semgrep]` |
| [`codeql-integration.md`](codeql-integration.md) | CodeQL | Dataflow/taint analysis profundo | `[tool:codeql]` |
| [`secret-scanning.md`](secret-scanning.md) | gitleaks / trufflehog | Segredos no código e no histórico git | `[tool:secret-scan]` |

A skill traz um **pack de regras Semgrep próprio** em [`rules/`](rules/README.md), distilado dos catálogos — corre offline (`--config=./tooling/rules`) e mapeia cada regra para as 24 categorias universais.

## Como os candidatos entram no workflow

1. Fase 1.5 corre o scanner → output SARIF/JSON.
2. Parseia para candidatos `{ ficheiro, linha, categoria, regra, severidade-tool, [tool:<nome>] }`.
3. Os candidatos **não** vão direto ao relatório — alimentam a análise das Fases 2-3 (a IA olha cada um no contexto) e a reconciliação da Fase 5 (dedupe vs achados da IA, confidence final).
4. Mapeia a categoria da ferramenta para uma das 24 categorias universais (ex: regra `tainted-sql-string` → `SQL Injection`) para coerência no relatório.

## Mapeamento de severidade

A severidade da ferramenta é **indicativa**, não final. A severidade do relatório é sempre a da skill (Crítico/Alto/Médio/Baixo segundo [`../relatorio/score-blindagem.md`](../relatorio/score-blindagem.md)), decidida pela IA com base em exploitabilidade real — não copiada do scanner.

| Severidade Semgrep/CodeQL | Ponto de partida na skill (a IA ajusta) |
|---|---|
| ERROR / high | Alto (sobe a Crítico se não-auth → RCE/DB/ATO) |
| WARNING / medium | Médio |
| INFO / low / note | Baixo |
