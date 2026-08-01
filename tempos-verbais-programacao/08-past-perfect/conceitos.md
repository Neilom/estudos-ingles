# Conceitos - past perfect simple e past perfect continuous

Glossário dos termos que aparecem neste tópico. Formato: termo em inglês | termo gramatical em português | definição | exemplo de programação.

---

**past perfect simple** | passado perfeito (simples), também *pluperfect* / mais-que-perfeito
Forma verbal com `had` + past participle que expressa uma ação completada antes de um determinado ponto do passado (Oxford Learner's Dictionaries, *pluperfect*).
`The bug had been introduced three releases earlier.`

**past perfect continuous** | passado perfeito contínuo (ou progressivo)
Forma com `had been` + -ing, para ação que começou antes de um ponto do passado e ainda estava em andamento até ali (Cambridge, *Past perfect continuous*).
`The job had been retrying for six hours before anyone noticed.`

**had** | verbo auxiliar do past perfect
Auxiliar invariável: mesma forma para todas as pessoas, sem concordância (Cambridge, *Past perfect simple*, tabela de formas).
`I had / she had / they had deployed the hotfix.`

**past participle** | particípio passado
Terceira forma do verbo, usada depois de `had`. Nos verbos regulares termina em `-ed`; nos irregulares varia (`grow → grown`, `break → broken`).
`The queue had grown to 2M messages.` / `The change had broken pagination.`

**perfect aspect** | aspecto perfeito
Aspecto que olha para trás a partir de um tempo específico e fala do que vem até ali: present perfect a partir do agora, past perfect a partir de um ponto do passado, `will have` a partir do futuro (British Council, *Perfect aspect*).
`By the deploy window we had finished the migration; by tomorrow we will have finished the backfill.`

**time up to then** | tempo até então
Rótulo que Cambridge usa para o sentido do past perfect: o intervalo que termina em um ponto do passado, em contraste com *time up to now* do present perfect (Cambridge, *Past perfect simple*).
`We had processed 4M events by the time the consumer died.` (até então) vs. `We have processed 4M events.` (até agora)

**reference point** | ponto de referência (no passado)
O evento ou momento passado a partir do qual o past perfect olha para trás. Sem esse segundo ponto, usa-se past simple.
`When the pager fired (ponto de referência), the primary had already failed over.`

**contraction `'d`** | contração de `had` ou de `would`
`'d` abrevia tanto `had` quanto `would` (Cambridge, *Contractions*). Desambigua-se pela forma seguinte: `'d` + past participle = `had`; `'d` + infinitivo = `would`.
`we'd deployed` = we had deployed / `we'd deploy` = we would deploy

**`hadn't`** | forma negativa contraída
Contração de `had not`, também invariável.
`We hadn't run the migration against production-sized data.`

**mid position** | posição intermediária (do advérbio)
Posição depois do primeiro auxiliar e antes do verbo principal, onde entram `already`, `just`, `never`, `ever` no past perfect (Cambridge, *Already*; *Word order: never*).
`The consumer had already crashed twice that night.`

**state verb / stative verb** | verbo de estado
Verbo que descreve estado, não atividade (`know`, `believe`, `understand`, `hear`, `taste`). Não usa a forma contínua; no past perfect fica no simple (Cambridge, *Past perfect simple or past perfect continuous?*; British Council, *Past perfect*).
`We'd known about the connection leak for weeks.` (não `been knowing`)

**by the time** | quando / no momento em que (locução conjuntiva)
Conecta uma ação anterior a uma segunda ação; a ação que ocorreu depois vem depois de `by the time` (Cambridge, *By*).
`By the time we rolled back, the queue had already grown to 2M messages.`

**backshift** | recuo temporal (no discurso indireto)
Deslocamento dos tempos verbais para trás quando o verbo de relato está no passado: past simple e present perfect viram past perfect simple; o past perfect não muda (Cambridge, *Reported speech*).
`"The alert fired at 02:10." → She said the alert had fired at 02:10.`

**reported speech / indirect speech** | discurso indireto
Relato do que alguém disse sem citação literal; principal contexto de uso do past perfect fora da narrativa (Cambridge, *Reported speech*). Aprofundamento no tópico 12.
`The reviewer said he had already tested the edge case.`

**third conditional (3rd conditional)** | terceira condicional / condicional irreal do passado
Estrutura `if` + past perfect, `would have` + past participle, para imaginar um passado diferente. O past perfect é obrigatório na cláusula `if` e não aparece na cláusula principal (Cambridge, *Past perfect simple*; *Conditionals*). Aprofundamento no tópico 12.
`If we had had a canary deploy, we would have caught the regression.`

**root cause analysis (RCA)** | análise de causa raiz
Documento onde o past perfect é obrigatório para separar a condição pré-existente do gatilho observado.
`The connection pool had been exhausted before the traffic spike; the spike only made it visible.`

**post-mortem** | post-mortem / relatório de incidente
Relato pós-incidente. A timeline mistura past simple (o que aconteceu) e past perfect (o que já era verdade antes).
`We restarted the pod at 03:12. By then the DLQ had already received 40k messages.`
