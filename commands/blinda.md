---
description: Auditoria de segurança completa + remediação assistida (aplica fixes com confirmação)
argument-hint: [path opcional]
---

Aplica a IA Security Skill ao $ARGUMENTS (ou ao projeto inteiro) em **modo blindagem**: audita **e corrige**.

Executa o workflow completo das 8 fases descrito em `~/.claude/skills/seguranca/SKILL.md`:

1-6. Reconhecimento, análise universal e específica, attack chains, self-review com confidence, score + **mapa de postura** (seguro/menos seguro/inseguro por área).
7. Geração do relatório (template fixo, incluindo secção 1B Mapa de Postura).
8. **Remediação assistida** — para cada achado, todas as severidades, por ordem de risco:
   - Mostra o fix como diff (`ficheiro:linha`, bloco atual `-` / bloco corrigido `+`).
   - Pergunta `Aplicar? (s/n)` e **espera a resposta**.
   - Aplica com Edit só após "sim" explícito; se "não", marca como recusado e segue.
   - Verifica o ficheiro após aplicar (sintaxe, regressão óbvia).
   - Regista cada fix na secção 7B do relatório.

**Regras desta sessão:**
- **Working tree direto** — edita os ficheiros no sítio. Não cria branch nem faz commit; o developer faz `git diff` / commit ao seu critério. Nunca corre `git` destrutivo.
- **Confirmação individual obrigatória** — nada é aplicado em lote. Cada diff é visto antes de tocar no ficheiro. Só passa a aplicar sem perguntar se o developer disser explicitamente "aplica tudo".
- **Todas as severidades** são candidatas a fix (Crítico → Baixo).
- **Fix cirúrgico** — resolve a vulnerabilidade, não refatoriza à volta nem toca em código fora do âmbito do achado.
- **Fixes que mudam comportamento** (ex: adicionar auth a endpoint antes público) levam aviso explícito antes de aplicar.
- Fixes que exigem ação fora do código (config de servidor, env var, rotação de chave) são marcados como "parcial — requer ação manual".

**No fim:** recalcula score e postura sem os achados corrigidos, atualiza as secções 1, 1B e 7B do relatório, e mostra o antes/depois (score e contagem 🟢/🟡/🔴).

Para auditar **sem** aplicar correções, usa `/audita`.
