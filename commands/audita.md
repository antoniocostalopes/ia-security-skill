---
description: Auditoria de segurança completa via IA Security Skill
argument-hint: [path opcional]
---

Aplica a IA Security Skill ao $ARGUMENTS (ou ao projeto inteiro se não for indicado path).

Executa o workflow de auditoria (fases 0-7; **só relatório, não aplica fixes** — para corrigir usa `/blinda`):
0. Scoping (clarifica alvo/profundidade só se ambíguo)
1. Reconhecimento e detecção de stack
1.5. Tooling sweep opcional (Semgrep/CodeQL/gitleaks se disponíveis; senão 100% IA)
2. Análise universal (24 categorias)
3. Análise específica por linguagem/framework detetado
4. Attack chains (mínimo 3 cadeias)
5. Self-review, reconciliação tool↔IA e confidence scoring
6. Cálculo de score + mapa de postura (seguro/menos seguro/inseguro)
7. Geração do relatório (template fixo) + checklist pré-produção

Carrega o contexto seguindo as regras de loading hierárquico em `~/.claude/skills/seguranca/SKILL.md`.

Output: relatório Markdown único com score 0-100, mapa de postura, mapa de superfícies, attack chains, achados detalhados (com fonte IA/Semgrep/CodeQL) e fix copy-paste, plano de correção em 4 fases e checklist final.
