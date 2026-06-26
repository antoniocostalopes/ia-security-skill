# Usar a IA Security Skill no Claude Code

Guia prático para developers que já têm Claude Code instalado e querem fazer auditoria de segurança defensiva ao seu código antes do deploy.

---

## Quick start (60 segundos)

```bash
# 1. Instalar (uma vez)
git clone https://github.com/antoniocostalopes/ia-security-skill ~/.claude/skills/seguranca

# 2. Usar (em qualquer projeto)
cd ~/projetos/o-meu-projeto
claude
> audita este projeto      # só relatório
# ou
> blinda este projeto      # relatório + aplica os fixes (confirmando cada um)
```

Pronto. Em ~30 segundos tens um relatório Markdown completo (com score, mapa de postura e fixes). Em modo `blinda`, a skill aplica cada correção depois de te mostrar o diff e tu confirmares.

---

## Como invocar a skill

O Claude Code lê o frontmatter de [`SKILL.md`](SKILL.md) e ativa a skill quando o teu prompt bate com a descrição. Estes prompts funcionam:

| Quando queres | Diz (linguagem natural) | Slash command |
|---|---|---|
| Auditoria completa do projeto (só relatório) | `audita este projeto` | `/audita` |
| **Auditar E corrigir** (aplica fixes com confirmação) | `blinda este projeto` | `/blinda` |
| Security review do diretório atual | `faz security review aqui` | `/audita .` |
| Auditar 1 ficheiro/pasta específico | `audita src/auth/` | `/audita src/auth/` |
| Auditar antes de commit / PR | `audita o diff vs main` | `/audita-diff` |
| Triagem rápida (só Críticos/Altos) | `triagem rápida — só críticos e altos` | `/audita-rapido` |
| Re-auditoria depois de fix | `audita de novo e mostra o que mudou` | `/audita` |

A skill também ativa quando dizes coisas como *"vê se isto tem vulnerabilidades"*, *"isto está seguro?"*, *"que problemas de segurança tem este código?"*, *"corrige o que encontrares"*.

> **Dois modos, uma diferença simples:** `/audita` (e frases tipo *"audita"*) só **relata**; `/blinda` (e *"blinda"* / *"corrige"*) relata **e aplica** os fixes — mostrando cada diff e pedindo `Aplicar? (s/n)` antes de tocar no código. Os slash commands são opcionais (ver [INSTALL.md](INSTALL.md) para os ativar); as frases em linguagem natural funcionam sempre.

---

## O que acontece nos bastidores

### Fase 0 — Scoping
Clarifica alvo, profundidade (triagem vs completa), modo (`/audita` só relatório vs `/blinda` com correção) e autorização de scanners — **só se o pedido for ambíguo**. Caso contrário salta.

### Fase 1 — Reconhecimento
O Claude Code lê manifests (`package.json`, `composer.json`, `requirements.txt`, `pyproject.toml`, `Gemfile`, `go.mod`, `pom.xml`, `*.csproj`, `mix.exs`, `Cargo.toml`, `Info.plist`, `AndroidManifest.xml`, `pubspec.yaml`, `Dockerfile`, `*.tf`, `*.sol`, etc.) para detetar:
- Linguagens dominantes
- Frameworks específicos
- Plataforma (web/mobile/cloud/IaC/web3)

### Fase 1.5 — Tooling sweep (opcional)
Se autorizado e disponível, corre scanners (Semgrep/CodeQL/gitleaks) para uma camada determinística — candidatos com tag `[tool:…]`. Sem ferramentas, a auditoria segue 100% IA sem erro. Ver [`tooling/README.md`](tooling/README.md).

### Fase 2 — Análise universal
Aplica as **24 categorias** de [`analises/`](analises/) a qualquer projeto: XSS, SQLi, CSRF, permissões, REST API, uploads, tokens, exposição, criptografia, auth, hardening, headers, dependências, business logic, server-side injections, SSRF, DoS, logging, APIs modernas, email/SMS.

### Fase 3 — Análise específica
Carrega só os ficheiros de [`linguagens/`](linguagens/) e [`frameworks/`](frameworks/) que correspondem ao stack detetado. Tipicamente 2-5 ficheiros, não 52.

### Fase 4 — Attack chains (mínimo 3)
Cruza achados procurando combinações que escalam severidade. Ex: *XSS armazenado + admin sem 2FA + cookies sem `HttpOnly` = ATO completo*.

### Fase 5 — Self-review, reconciliação e confidence
Re-avalia cada achado com pergunta *"isto é exploit real ou pattern match?"*. Quando houve tooling sweep, reconcilia candidatos de ferramentas com os achados da IA (dedupe; confirmação cruzada sobe confiança; falsos positivos de SAST descartados com contexto). Atribui confidence:
- **95%** — verificado, exploração confirmada
- **80%** — alta confiança, contexto típico
- **60%** — provável, requer verificação manual
- **40%** — suspeita, pode ser falso positivo

Achados <40% são descartados. Ver [`analises/00-falsos-positivos-comuns.md`](analises/00-falsos-positivos-comuns.md).

### Fase 6 — Score & postura
Aplica fórmula de [`relatorio/score-blindagem.md`](relatorio/score-blindagem.md):
- **0-30** Crítico
- **31-50** Vulnerável
- **51-70** Aceitável
- **71-85** Sólido
- **86-100** Blindado

Depois classifica **todas** as áreas aplicáveis (seguro 🟢 / menos seguro 🟡 / inseguro 🔴 / N.A. / não verificado) segundo [`relatorio/postura-matriz.md`](relatorio/postura-matriz.md) — o relatório mostra o que está bem, não só o que está mal.

### Fase 7 — Relatório
Markdown único usando o template fixo em [`relatorio/template.md`](relatorio/template.md), anexa [`relatorio/checklist-producao.md`](relatorio/checklist-producao.md).

### Fase 8 — Remediação assistida (só `/blinda`)
Para cada achado, mostra o fix como diff, pergunta `Aplicar? (s/n)` e edita o working tree só após confirmação. Re-verifica e regista aplicado/recusado/parcial, com score e postura antes/depois. Em `/audita` esta fase não corre.

---

## Anatomia do relatório

Todo o output segue esta estrutura (10 secções):

```markdown
# Auditoria de Segurança — <projeto>
> Data · Stack · Auditor

## 1. Score
**62/100 — Aceitável (mas com 3 Críticos a fechar antes do deploy)**

## 1B. Mapa de postura
Cobertura: 22 áreas · 15 🟢 · 4 🟡 · 3 🔴
Cada área classificada seguro / menos seguro / inseguro, com evidência.

## 2. Resumo executivo (cliente)
3 parágrafos em linguagem clara, sem jargão.

## 3. Resumo técnico
Lista bullet por categoria com counts.

## 4. Mapa de superfícies de ataque
- Entry points HTTP / API / WebSocket
- Trust boundaries
- Dados sensíveis (PII, tokens, secrets)

## 5. Attack chains (mínimo 3)
Chain #1: <vetor inicial> → <escalação> → <impacto final>

## 6. Achados detalhados
### CRÍTICO #1 — SQL Injection em /api/users [confidence 95%]
- Fonte: Semgrep + IA
- Localização: src/routes/users.js:42
- Código vulnerável: ...
- Exploração: ...
- Correção (copy-paste): ...

## 7. Plano de correção em 4 fases
- Fase 1 (HOJE): Críticos
- Fase 2 (esta semana): Altos
- Fase 3 (este sprint): Médios
- Fase 4 (hardening): Baixos

## 7B. Correções aplicadas (só /blinda)
Aplicado / recusado / parcial por achado · score e postura antes/depois.

## 8. Checklist pré-produção
- [ ] Headers HTTP (CSP, HSTS, X-Frame-Options)
- [ ] Auth/sessão (...)
- [ ] ...

## 9. Recomendações estratégicas
Próximos passos para subir maturidade.

## 10. Notas e limitações
O que a skill não verificou (ex: pentest live, runtime) + ferramentas corridas.
```

---

## Aplicar fixes

Depois do relatório, podes:

**Manual:** copiar o bloco "Correção" de cada achado e colar no ficheiro.

**Automático via Claude Code:**
```
aplica os fixes Críticos
```
ou
```
aplica todos os fixes do relatório, mostra-me o diff antes de gravar
```

A skill segue as correções tal como propostas. Para fixes complexos pede revisão antes de aplicar.

---

## Re-auditoria / iteração

Depois de aplicar fixes:

```
audita de novo e compara com o relatório anterior
```

O Claude Code reexecuta o workflow e mostra:
- Score antes / depois
- Achados resolvidos
- Achados que persistem
- Novos achados introduzidos pelos fixes (raro mas acontece)

Iterar até score >85 ou Críticos = 0.

---

## 5 cenários típicos

### 1. Pre-deploy de feature nova
```
audita src/checkout/ — vou fazer deploy esta tarde
```
Skill foca em superfícies novas, attack chains que cruzam código novo + existente.

### 2. Code review em PR
```
audita as alterações vs origin/main
```
Skill lê o diff e audita só o que mudou (mais rápido, menos ruído).

### 3. Triagem rápida
```
triagem rápida — só Críticos e Altos, output curto
```
Lista 1 linha por achado: `[Severidade] ficheiro:linha — descrição + fix em 1 linha`.

### 4. Auditoria completa periódica
```
audita o projeto todo, completo
```
Workflow completo (fases 1-7), relatório longo com mapa de postura. Para revisões trimestrais.

### 5. Hardening proativo
```
o projeto não tem vulnerabilidades críticas mas quero hardening — sugere melhorias
```
Skill foca em camadas defensivas extra: CSP estrito, rate limiting, defense-in-depth, observabilidade de segurança.

### 6. Auditar e corrigir na mesma sessão
```
blinda este projeto
```
Corre o workflow completo + Fase 8 (remediação): mostra cada fix como diff e aplica só após `Aplicar? (s/n)`. Equivale ao comando `/blinda`. Para só relatório, usa `/audita`.

---

## Limitações honestas

A skill **não** faz:

- **Pentest live** — não envia tráfego para o teu servidor, só lê código
- **Análise dinâmica / runtime** — não corre o código, não vê comportamento real
- **SAST com flow analysis profunda** — a skill *orquestra* Semgrep/CodeQL quando disponíveis (Fase 1.5), mas para dataflow exaustivo corre-os dedicadamente; Snyk para SCA
- **Compliance auditing formal** — para PCI-DSS/HIPAA/SOC2 contrata auditor certificado
- **Validação contra threat model do teu negócio** — só vê código, não conhece o teu modelo de ameaça
- **Deteção de vulnerabilidades em dependências (CVEs)** — usa `npm audit` / `pip-audit` / Dependabot

A skill **complementa** estas ferramentas, não substitui.

### Falsos positivos / falsos negativos

A skill tem self-review pass mas pode ainda:
- Reportar XSS num campo que afinal está sanitizado a montante (FP)
- Não detetar vulnerabilidade lógica de negócio que requer entender intenção (FN)

Trata o relatório como **ponto de partida da revisão**, não verdade absoluta. Confidence scores ajudam a priorizar.

---

## FAQ rápido

**P: Tenho de copiar ficheiros para os meus projetos?**
R: Não. Instalas uma vez em `~/.claude/skills/seguranca/` e funciona em qualquer projeto.

**P: A skill envia o meu código para algum servidor?**
R: Só para o Claude Code (Anthropic), tal como qualquer outra interação. A skill em si é só ficheiros locais.

**P: Posso usar esta skill em projetos privados/comerciais?**
R: Sim. MIT license. Vê [LICENSE](LICENSE).

**P: Funciona em Windows / Mac / Linux?**
R: Sim. Só requer `git clone` para `~/.claude/skills/seguranca/`. No Windows é `%USERPROFILE%\.claude\skills\seguranca\`.

**P: Como atualizo?**
R: `cd ~/.claude/skills/seguranca && git pull`.

**P: A skill conhece o framework X?**
R: Vê [`frameworks/`](frameworks/). Se não lá estiver, pede via issue ou contribui via PR.

**P: Posso desativar análises específicas?**
R: Sim. No prompt: *"audita mas ignora deteção de DoS — vamos tratar disso depois"*.

**P: A skill pesa muito no contexto do Claude Code?**
R: Não. Carregamento hierárquico — só carrega ficheiros do stack detetado (15-50 ficheiros tipicamente).

**P: Posso usar com Claude Code em CI/CD?**
R: Sim, via `claude --print` ou `claude --headless` em GitHub Actions. Vê [docs.claude.com/claude-code](https://docs.claude.com/claude-code).

**P: A skill foca em segurança ofensiva?**
R: **Não.** É 100% defensiva — auditoria pré-entrega de código próprio/autorizado. Rejeita pedidos de pentest contra terceiros.

---

## Próximos passos

1. Instala: `git clone https://github.com/antoniocostalopes/ia-security-skill ~/.claude/skills/seguranca`
2. Audita um projeto: `claude` → `audita este projeto`
3. Vê exemplos: [Node](examples/audit-example-node.md) · [Laravel](examples/audit-example-php-laravel.md) · [Django](examples/audit-example-python-django.md) · [Flutter](examples/audit-example-mobile-flutter.md) · [Solidity](examples/audit-example-web3-solidity.md)
4. Star o repo se ajudar: [github.com/antoniocostalopes/ia-security-skill](https://github.com/antoniocostalopes/ia-security-skill)
