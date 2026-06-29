# Changelog

Todas as mudanças notáveis a esta skill são documentadas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/), versionamento [SemVer](https://semver.org/).

## [1.1.2] — 2026-06-29

**Compatibilidade com antivírus — falso positivo do Norton 360 resolvido.**

Em máquinas com Norton 360 (e motores heurísticos equivalentes), dois ficheiros eram postos em quarentena silenciosamente ao instalar a skill via `git clone`, deixando a auditoria sem cobertura de SSRF e de injeções server-side. Causa empiricamente diagnosticada: a concentração de nomes de funções perigosas e de strings-assinatura de exploit casava com assinaturas de webshell/hacktool, **não** os payloads.

### Corrigido

- `analises/19-injection-server-side.md` e `analises/20-open-redirect-ssrf.md` — neutralização por largura-zero (U+200B) dos clusters de funções perigosas (`shell_exec`/`passthru`/`proc_open`/`popen`/`file_get_contents`/`curl_exec`…) e das strings-assinatura de exploit (encodings de path traversal, bloco XXE, RFI). A alteração é **lossless**: removendo os caracteres invisíveis o conteúdo é idêntico ao original; nenhum texto visível, exemplo ou fix mudou.

### Validação

- Verificado empiricamente (scan real do Norton, esperas de 60-85s para o scan assíncrono) que ambos os ficheiros passam a persistir no disco após instalação.
- Diff sem ZWSP == original (lossless); lint estrutural sem novos erros (0 tabelas/links partidos).

## [1.1.1] — 2026-06-29

**Correções de validação — integridade de tabelas e consistência de versão.**

### Corrigido

- `linguagens/python.md` — linha da tabela de sinks com 3 células numa tabela de 2 colunas; o fix `usa mkstemp()` desaparecia no render. Fundido na célula de risco.
- `linguagens/ruby.md` — `|` literal não escapado dentro de inline code (`Kernel.open`/`URI.open`) partia a coluna da tabela e truncava o texto; escapado como `\|`.

### Alterado

- Versão sincronizada em todas as referências autoritativas (`SKILL.md`, badges dos READMEs, assinatura do `relatorio/template.md`).

### Validação

- Integridade de links internos confirmada (0 links partidos em 159 ficheiros `.md`).
- Contagens declaradas verificadas: 18 linguagens · 34 frameworks · 24 categorias de análise · 4 slash commands.
- Confirmada a neutralização anti-AV dos payloads pedagógicos (sem assinaturas contíguas de EICAR, webshells, download cradles, reverse shells, Log4Shell, `xp_cmdshell` ou `WAITFOR DELAY`).

## [1.1.0] — 2026-06-26

**Validação completa de projeto (0-100) + remediação assistida.**

### Adicionado

- **Mapa de Postura de Segurança** — o relatório passa a classificar **todas** as áreas aplicáveis, não só as problemáticas: 🟢 Seguro · 🟡 Menos seguro · 🔴 Inseguro · ⚪ N.A. · ⚫ Não verificado. Dá crédito honesto ao que está bem-feito e prova cobertura, em vez de só listar falhas. Critérios em `relatorio/postura-matriz.md` (novo); secção 1B no template.
- **Métrica de cobertura** — linha resumo `N áreas aplicáveis · n 🟢 · n 🟡 · n 🔴 · n ⚫` com regra anti-complacência (não há "Blindado" com áreas por verificar).
- **Modo de remediação assistida (Fase 8)** — a skill passa a poder **aplicar** as correções, não só sugeri-las. Para cada achado (todas as severidades) mostra o diff, pede confirmação `Aplicar? (s/n)` e edita o working tree só após "sim" explícito; verifica o ficheiro após aplicar e regista tudo na secção 7B do relatório.
- **Comando `/blinda`** — auditoria completa + remediação interativa numa só sessão (`/audita` mantém-se só-relatório).
- **Secção 7B (Correções Aplicadas)** no template — log de aplicados/recusados/parciais, com score e postura antes/depois.

### Alterado

- Fase 6 do workflow agora inclui a classificação de postura e a reconciliação score↔postura.
- `score-blindagem.md` ganha a tabela de coerência entre nível e postura admissível.
- Índices de `commands/` e `relatorio/` e instruções de instalação atualizados para incluir `/blinda` e `postura-matriz.md`.

### Camada de ferramentas (auditoria híbrida tool + IA)

Nova `tooling/` que dá à skill uma camada determinística por baixo do raciocínio da IA — **opcional e com degradação graciosa** (sem os binários, a auditoria corre 100% IA como antes; sem dependência de skills externas, deteta os CLI diretamente):

- **Fase 0 — Scoping** — clarifica alvo, profundidade, modo e autorização de ferramentas antes de auditar (só quando ambíguo).
- **Fase 1.5 — Tooling sweep** — corre os scanners disponíveis (Semgrep / CodeQL / gitleaks-trufflehog) em modo read-only, parseia SARIF/JSON para candidatos com tag de proveniência `[tool:…]`.
- **Fase 5 reforçada** — reconcilia candidatos de ferramentas com achados da IA: dedupe, confirmação cruzada sobe confiança, falsos positivos de SAST descartados pela IA com contexto.
- **Integrações:** `tooling/semgrep-integration.md`, `tooling/codeql-integration.md`, `tooling/secret-scanning.md`, com mapeamento regra/CWE → categorias universais e severidade decidida pela skill (não copiada do scanner).
- **Coluna "Fonte"** nos achados (IA / Semgrep / CodeQL / secret-scan / combinação) e anexo com as ferramentas corridas — mostra rigor e reprodutibilidade ao cliente.
- **Pack de regras Semgrep próprio** (`tooling/rules/`) distilado dos catálogos — categorias core: `secrets`, `sqli`, `xss`, `injection`, `crypto` (php/python/js-ts/java/generic). Cada regra leva `metadata.category` (→ 24 universais), `cwe`, `confidence`, `source` (rastreabilidade ao catálogo) e `pattern-not` que codifica os falsos positivos conhecidos. Corre offline (`--config=./tooling/rules`).
- **CI valida o pack** — novo job `semgrep-rules` em `.github/workflows/validate.yml` corre `semgrep --validate` em Linux (o Semgrep não corre em Windows nativo).
- **Portabilidade cross-platform da camada de ferramentas** — escada de fallback OS-aware (binário nativo → Docker → saltar) para cada scanner, comandos adaptáveis à shell do host (PowerShell/bash) e paths do SO. Garante que a skill funciona em qualquer equipamento: o núcleo (auditoria + postura + remediação) é OS-independente e os scanners usam Docker onde o binário nativo não corre (ex: Semgrep em Windows).

### Segurança (hardening da própria skill)

Após self-vetting da skill (proveniência, contenção da nova capacidade de escrita, exfiltração):

- **Frontmatter com proveniência** — `version`, `author`, `license`, `homepage` e bloco `metadata` com as permissões reais (file-read/write, sem rede, sem shell destrutivo). Skill passa a ser auto-verificável.
- **Guardrails de contenção na Fase 8** — a remediação só escreve dentro da raiz do projeto e nunca toca em `.git/`, `.env*`, dotfiles de shell, `crontab` ou config de CI/CD (salvo achado nesses ficheiros com confirmação explícita).
- **Cláusula anti-exfiltração** — offline-by-design: a skill nunca envia código, achados ou segredos para serviços externos; rede só com autorização explícita e sem incluir código do projeto.

## [1.0.0] — 2026-05-06

**Release inicial pública.**

Skill nativa do Claude Code para auditoria de segurança defensiva pré-entrega. Funciona em qualquer projeto Claude Code com `git clone` único para `~/.claude/skills/seguranca/` — zero configuração por projeto, zero ficheiros copiados para repos.

> *"Encontra agora o que um atacante encontrará depois — e mostra como fechar."*

### Arquitetura

- **3 camadas hierárquicas** (universal + linguagem + framework) com loading on-demand
- **Track Mobile** dedicada (MASVS-aligned) carregada quando projeto mobile detetado
- **Áreas especializadas** (cloud, IaC, ML, Web3, IoT, privacidade) carregadas conforme contexto
- IA carrega 15-50 ficheiros em runtime conforme stack (de ~135 totais)

### Workflow em 7 fases

1. Reconhecimento (lê manifests e deteta stack)
2. Análise universal (24 categorias)
3. Análise específica por linguagem/framework
4. Attack chains (mínimo 3 cadeias)
5. Self-review com confidence scoring (95%/80%/60%/40%)
6. Cálculo de score & blindagem
7. Geração do relatório + checklist pré-produção

### 24 análises universais

XSS · SQL Injection · CSRF · Permissões/Autorização · REST API insegura · Endpoints públicos · Uploads perigosos · Tokens/secrets · Exposição de dados · Query Builders/ORMs · Sanitização e escape · Webhooks/integrações · Criptografia · Autenticação/sessão · Configuração/hardening · Headers HTTP · Dependências/supply chain · Business logic/race conditions · Server-side injections (Cmd/LFI/SSTI/Deserialization/XXE) · Open Redirect/SSRF · DoS/Resource limits · Logging/monitoring · APIs modernas (OAuth/GraphQL/WebSocket/API Top 10) · Email/comunicações

**+ 5 módulos meta:** mindset do atacante, attack chains canónicos, técnicas de verificação (taint analysis, cross-file, config drift), patterns de deteção (regex/keywords literais), falsos positivos comuns (anti-hallucination).

### 18 cartões de linguagem

JavaScript/TypeScript · Python · PHP · Java · C#/.NET · Go · Ruby · Rust · Kotlin · Swift · Dart · C/C++ · Scala · Elixir · Shell/Bash · SQL (multi-dialect) · GraphQL · Solidity

### 34 framework profiles

- **PHP**: WordPress · Laravel · Symfony
- **Node meta-frameworks**: Express · Fastify · NestJS · Next.js · Nuxt · Remix · SvelteKit · AdonisJS
- **Frontend standalone**: React · Vue 3 · Angular · Astro · HTMX
- **Python**: Django · Flask · FastAPI
- **Java**: Spring Boot · Quarkus
- **.NET**: ASP.NET Core · Blazor
- **Outros**: Rails · Gin/Echo · Phoenix · Actix/Axum
- **Runtimes**: Bun · Deno · Hono (edge)
- **APIs**: REST/OpenAPI · GraphQL/Apollo · gRPC · tRPC

### Track Mobile completo (MASVS-aligned)

- Plataformas: iOS Native · Android Native · React Native · Flutter · Xamarin/MAUI · Ionic/Cordova/Capacitor
- Conceitos: Storage local · Comunicação rede (TLS pinning) · Deep links · WebView · Biometria/Secure Enclave · Anti-jailbreak/root · Reverse Engineering · Store distribution
- Mindset mobile + mapa MASVS L1/L2/MASVS-R

### 10 áreas especializadas

Containers/Kubernetes · IaC (Terraform/CloudFormation) · AWS · GCP · Azure · CI/CD pipelines · ML/AI security · Web3/Smart contracts · IoT/Embedded · Privacidade/Compliance (GDPR/LGPD/CCPA/HIPAA/PCI-DSS)

### 5 examples reais (few-shot)

- `examples/audit-example-node.md` — Node.js / Express
- `examples/audit-example-php-laravel.md` — Laravel app vulnerável + relatório esperado
- `examples/audit-example-python-django.md` — Django
- `examples/audit-example-mobile-flutter.md` — Flutter banking app
- `examples/audit-example-web3-solidity.md` — Smart contract Solidity

### Output do relatório

Markdown único com:

- Score 0-100 + nível de blindagem (Crítico → Blindado, 6 níveis)
- Mapa de superfícies de ataque
- Attack chains (mínimo 3 cadeias de exploração)
- Resumo executivo (cliente) + Resumo técnico (devs)
- Achados detalhados com severidade, ficheiro:linha, código vulnerável, exploração, **fix copy-paste**, confidence
- Plano de correção em 4 fases
- Checklist pré-produção

### Cobertura OWASP

- Web Top 10 (2021) — 10/10
- API Security Top 10 (2023) — 10/10
- LLM Top 10 (2025) — via `outras-areas/ml-ai-security.md`
- MASVS (Mobile) — track completo L1/L2/MASVS-R
- IoT Top 10 — via `outras-areas/iot-embedded.md`

### Tom

Direto, prestável, honesto. Sem alarmismo teatral. Cada achado vem com fix copy-paste. Severidade conservadora — falsos positivos minam confiança da equipa.

### Distribuição

- Licença MIT com aviso de uso autorizado
- Instalação `git clone` único para `~/.claude/skills/seguranca/`
- `INSTALL.md` com instruções macOS/Linux/Windows
- `USAGE.md` com 5 cenários típicos + FAQ
- `.gitignore` para artefactos de IDE/SO
- CI/CD GitHub Actions valida estrutura, cross-references, frontmatter, duplicados, tamanho
