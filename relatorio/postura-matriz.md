# Mapa de Postura de Segurança — Seguro / Menos Seguro / Inseguro

> Complementa o score numérico de [`score-blindagem.md`](score-blindagem.md). O score diz **quão mau** está; a matriz de postura diz **o que está bem, o que está mais ou menos e o que está mal** — área a área. Permite validar um projeto **completo dos 0 aos 100**, não só listar problemas.

## Princípio

O relatório clássico é *finding-centric*: só mostra o que está mal. Isso dá a falsa impressão de que tudo o resto não foi verificado. O **Mapa de Postura** obriga a classificar **todas** as áreas de segurança aplicáveis ao projeto, incluindo as que passaram. É a diferença entre *"encontrei 3 problemas"* e *"verifiquei 22 áreas: 15 seguras, 4 a melhorar, 3 inseguras"*.

## Estados de postura

| Estado | Tag | Critério | Liga a achados |
|---|---|---|---|
| 🟢 **Seguro** | `SEGURO` | Área verificada, controlos presentes e corretos, **zero achados**. | — |
| 🟡 **Menos seguro** | `MENOS_SEGURO` | Funciona mas tem achados **Médios/Baixos**, ou falta defesa-em-profundidade (controlo presente mas incompleto). | Médios, Baixos |
| 🔴 **Inseguro** | `INSEGURO` | Tem pelo menos um achado **Crítico ou Alto**. | Críticos, Altos |
| ⚪ **N.A.** | `N.A.` | Categoria não aplicável a este projeto (ex: uploads num projeto sem uploads). | — |
| ⚫ **Não verificado** | `NAO_VERIFICADO` | Fora do âmbito da auditoria, ou não foi possível verificar (ex: código compilado, dependência externa fechada). **Declarar sempre o motivo.** | — |

> Regra de derivação: o estado de cada área é o **pior** achado nela. Uma área com 1 Alto e 5 Baixos é `INSEGURO`, não `MENOS_SEGURO`.

## Áreas a classificar (mínimo)

Classificar **todas** as 24 categorias universais aplicáveis + as áreas específicas do stack detetado. Categorias marcadas **Sempre** no [`README das análises`](../analises/README.md) (hardening, logging, dependências) são sempre classificadas — nunca `N.A.`.

Para cada área não-`N.A.` é obrigatório indicar **evidência**: ficheiro:linha onde o controlo está correto (Seguro) ou onde falha (Menos seguro / Inseguro). Sem evidência, usar `NAO_VERIFICADO` — nunca afirmar "Seguro" sem ter olhado.

## Métrica de cobertura

Acompanha o score com uma linha de cobertura honesta:

```
Cobertura: 22 áreas aplicáveis · 15 🟢 · 4 🟡 · 3 🔴 · 2 ⚫ não verificadas
Postura global: <derivada da pior área crítica> (ver score para o número)
```

- **Áreas aplicáveis** = total menos `N.A.`.
- Se houver `NAO_VERIFICADO` em áreas **Sempre**, baixar a confiança do relatório e dizê-lo no Resumo Técnico — um projeto não pode ser declarado "Blindado" com hardening por verificar.

## Relação com o score

A matriz **não altera** a fórmula do score (continua penalty-based em `score-blindagem.md`). São complementares:

- **Score** = número 0-100 para decisão de deploy e comparação entre re-auditorias.
- **Postura** = mapa qualitativo para o cliente perceber *onde* está bem e *onde* não, e para o developer priorizar.

Coerência obrigatória: se o score é 90+ (**Blindado**), não pode haver nenhuma área 🔴 `INSEGURO`. Se houver, ou o score está mal calculado ou a classificação está mal — reconciliar antes de entregar.
