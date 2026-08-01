# Conceitos — Present perfect continuous

Glossário dos termos que aparecem neste tópico. Cada entrada: termo em inglês, nome gramatical em português, definição curta e um exemplo do dia a dia de desenvolvimento.

---

**Present perfect continuous** — *presente perfeito contínuo* (também chamado *present perfect progressive*)
Tempo verbal formado por `have/has + been + -ing` que liga uma atividade iniciada no passado ao momento presente, com ênfase na duração e no processo (Cambridge; British Council).
`We've been seeing 504s on the checkout API since 3pm.`

**Auxiliary `have/has`** — *verbo auxiliar `have/has`*
Auxiliar que marca o aspecto perfeito; concorda com o sujeito (`has` para `she/he/it`, `have` para os demais).
`The nightly job has been failing since Tuesday.` / `Our consumers have been lagging all morning.`

**`been`** — *particípio de `be` usado como parte fixa da estrutura*
Elemento invariável entre o auxiliar e o verbo em `-ing`. Nunca é substituído por `being` nesta estrutura.
`The retry loop has been running all night.`

**`-ing` form** — *forma em `-ing`* (nomenclatura de Cambridge English Grammar Today)
Forma do verbo principal usada depois de `been`. Regras de ortografia: `merge → merging`, `commit → committing`, `retry → retrying`.
`I've been merging the release branches one by one.`

**Contraction** — *contração*
Fusão de sujeito + auxiliar na escrita informal e na fala: `I've been`, `we've been`, `it's been`, `he's been`. Cuidado: `it's been` = `it has been`.
`It's been throwing NullPointerExceptions since the last deploy.`

**Negative form (`haven't been` / `hasn't been`)** — *forma negativa*
Negação feita no auxiliar; formas plenas `have not been` / `has not been`, curtas `haven't been` / `hasn't been`.
`We haven't been getting any alerts since the pager rules changed.`

**Interrogative form (`Have/Has … been …?`)** — *forma interrogativa*
Inversão sujeito–auxiliar. Negativa interrogativa: `Hasn't it been running?` / `Has it not been running?`
`Has the consumer been committing offsets at all?`

**Duration** — *duração*
Extensão de tempo de uma atividade — o que este tempo verbal enfatiza, em oposição ao resultado.
`I've been debugging this race condition for two hours.`

**`for` + period of time** — *`for` + período de tempo*
Preposição usada com a extensão da duração: `for two hours`, `for three days`, `for a week` (Cambridge, *For or since?*).
`The memory leak has been growing for three days.`

**`since` + point in time** — *`since` + ponto no tempo*
Preposição usada com o momento em que a atividade começou: `since 3pm`, `since Monday`, `since the deploy` (Cambridge; Oxford: usada com present perfect ou past perfect).
`Customers have been reporting upload timeouts since this morning.`

**`How long …?`** — *pergunta de duração*
Pergunta sobre a duração da atividade, formada com `How long` + present perfect continuous (Cambridge).
`How long has the queue been growing?`

**Focus on activity vs. focus on result** — *ênfase no processo x ênfase no resultado*
O continuous enfatiza a atividade em si; o present perfect simple enfatiza o resultado alcançado (British Council; Cambridge).
`I've been writing the postmortem.` (em andamento) × `I've written the postmortem.` (pronto)

**"How many" vs. "how long"** — *quantidade concluída x tempo decorrido*
Contagem de itens concluídos exige o present perfect simple; o continuous responde a "por quanto tempo" (British Council).
`I've fixed three flaky tests.` ✅ × `I've been fixing three flaky tests.` ❌

**Recent past activity with present evidence** — *atividade recente com evidência no presente*
Atividade terminada há pouco, sem tempo específico, cujo resultado é visível agora (Cambridge; British Council: "The grass looks wet. Has it been raining?").
`The disk is almost full — the debug logger has been writing at trace level.`

**One continuing event** — *evento único em continuidade*
Uma só atividade que começou no passado e segue acontecendo (Cambridge).
`I've been working on the auth RFC all week.`

**Repeated continuing events** — *eventos repetidos em continuidade*
Atividades repetidas que começaram num momento do passado e continuam se repetindo (Cambridge; British Council).
`The cron job has been failing every night since the schema change.`

**Temporary situation** — *situação temporária*
Uso do continuous para marcar que o arranjo atual é provisório (British Council).
`Our CI runner is down, so we've been running the suite locally.`

**Stative verb (state verb)** — *verbo de estado*
Verbo que descreve um estado, não uma ação; normalmente não vai para formas contínuas — usa-se o simple (British Council, *Stative verbs*; Cambridge, *Verbs: types*).
`I've known about this bug since Monday.` (não `I've been knowing`)

**Dynamic verb (action verb)** — *verbo de ação*
Verbo que descreve ação ou evento; aceita as formas contínuas.
`We've been deploying every afternoon this week.`

**Verbs of mental process** — *verbos de processo mental*
Subgrupo de stative vetado no continuous por Cambridge: `know, like, understand, believe`.
`The team hasn't understood the failure mode yet.` (não `hasn't been understanding`)

**Verbs of the senses** — *verbos de percepção*
Subgrupo de stative vetado no continuous por Cambridge: `hear, smell, taste`. Cambridge registra que na fala às vezes aparecem no continuous para eventos em curso ou temporários (`I've been hearing some strange noises`).
`Have you heard anything from the platform team?`

**Punctual verbs (`start`, `stop`, `finish`)** — *verbos de ação pontual*
Verbos que designam ações concluídas em um único instante; Cambridge diz que o present perfect continuous "normalmente não é usado" com eles.
`Has the deploy started?` (não `Has the deploy been starting?`)

**Dual-use verbs** — *verbos de duplo uso (estado x ação)*
Verbos que são stative em um sentido e dinâmicos em outro, aceitando o continuous somente no sentido dinâmico (British Council; Cambridge).
`We have two staging environments.` (estado) × `We've been having daily incident reviews.` (ação: realizar reuniões)

**Interchangeable cases** — *casos equivalentes*
Situações em que simple e continuous têm o mesmo sentido (Cambridge: "I've lived here for 20 years / I've been living here for 20 years").
`I've maintained this service for two years.` ≈ `I've been maintaining this service for two years.`
