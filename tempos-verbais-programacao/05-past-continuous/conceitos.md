# Glossário — Past continuous

Termo em inglês → termo gramatical em português → definição curta → exemplo de programação.
Fontes de cada definição em `referencias.md`.

---

**Past continuous** → *passado contínuo (passado progressivo)*
Tempo verbal formado por `was/were` + forma `-ing`, usado para ação ou estado em progresso em
torno de um momento passado. Cambridge Dictionary registra o substantivo `past continuous` e dá
como exemplo `"I was cooking"`.
`The scheduler was picking up stale jobs all morning.`

**Past progressive** → *passado progressivo*
Nome alternativo (mais comum na tradição americana) para o mesmo tempo verbal. Nas fontes britânicas
(Cambridge, British Council) o rótulo usado é `past continuous`.
`The past progressive of "deploy" is "was/were deploying".`

**Continuous aspect** → *aspecto contínuo (ou progressivo)*
Aspecto verbal que apresenta o evento como inacabado, em andamento num certo ponto do tempo — em
oposição ao aspecto simples, que apresenta o evento como um todo fechado.
`"was running" mostra o processo em andamento; "ran" mostra o processo inteiro.`

**Auxiliary `be`** → *verbo auxiliar `be`*
Auxiliar que marca continuous e voz passiva; no past continuous aparece como `was`/`were`. Sem ele
a frase é agramatical.
`The pipeline was building the image.` (não *The pipeline building the image.*)

**`-ing` form** → *forma em `-ing` (gerúndio/particípio presente)*
Forma do verbo principal usada depois de `was/were`. Sofre alterações de grafia: perda de `-e`,
duplicação de consoante final e duplicação de `l`.
`commit → committing`, `merge → merging`, `control → controlling`, `monitor → monitoring`.

**Negative form** → *forma negativa*
`was not / wasn't` e `were not / weren't` + `-ing`. A negação recai no auxiliar, nunca em `did`.
`The consumer wasn't acknowledging messages.`

**Interrogative form (subject–auxiliary inversion)** → *forma interrogativa (inversão sujeito–auxiliar)*
Pergunta feita invertendo auxiliar e sujeito: `Was/Were + sujeito + -ing?`. Não se usa `did`.
`Were the replicas already lagging before the deploy?`

**Event in progress** → *evento em progresso*
Ação/estado que estava acontecendo, sem estar concluído, num ponto passado explícito ou implícito.
`At 02:14 the migration was still copying rows.`

**Background event** → *evento de fundo (secundário)*
O evento menos importante da frase, que serve de cenário; vai em past continuous.
`I was tailing the logs` (fundo) `when the pod got OOM-killed.`

**Main event** → *evento principal*
O evento mais importante/pontual, que vai em past simple e normalmente "interrompe" o de fundo.
`… when the pod got OOM-killed.` (principal)

**Interrupted action** → *ação interrompida*
Padrão em que uma ação em curso (past continuous) é cortada por um evento pontual (past simple),
geralmente ligados por `when`.
`We were draining the node when the load balancer removed it from the pool.`

**Simultaneous actions** → *ações simultâneas*
Duas ações que se sobrepõem no tempo, as duas em past continuous, ligadas por `while` (ou `as`).
`While the index was rebuilding, the API was returning 503s.`

**Time conjunction** → *conjunção de tempo*
Conjunção que liga duas orações no eixo temporal: `when`, `while`/`whilst`, `as`. Determina qual
oração fica em continuous e qual fica em simple.
`The alert fired while I was debugging.` / `When the alert fired, I paged the DBA.`

**Time adverbial** → *locução adverbial de tempo*
Expressão que localiza a ação no tempo sem ligar duas orações: `at 14:00`, `at the time`,
`throughout the incident`, `all morning`.
`The DB was running on the old instance type at the time.`

**Reason / context use** → *uso para dar contexto ou razão*
Uso do past continuous para explicar por que algo aconteceu (ou não), montando o cenário antes do
fato principal — base das seções "Contributing factors" de um post-mortem.
`I missed the war room; I was taking a customer call.`

**Repeated background event** → *evento de fundo repetido*
Repetição tratada como cenário temporário, muitas vezes com `always`, `constantly`, `forever`.
`Nodes were constantly flapping between Ready and NotReady.`

**Repeated main event** → *evento principal repetido*
Repetição contada/fechada: vai em past simple, não em continuous.
`We rolled the deployment back twice.` (não *were rolling … twice*)

**Definite time period** → *período de tempo definido*
Intervalo delimitado no passado, com ênfase na duração da ação.
`We were serving cached responses for three hours.`

**State verb (stative verb)** → *verbo de estado*
Verbo que descreve estado, não ação; normalmente usado na forma simples, não no continuous:
`know`, `own`, `belong`, `depend`, `mean`, `need`, `contain`, `consist`.
`The outage meant we missed the SLA.` (não *was meaning*)

**Action verb (dynamic verb)** → *verbo de ação (dinâmico)*
Verbo que descreve ação ou evento; aceita forma simples e continuous.
`The worker was consuming from the retry queue.`

**Dual-use verb (state and action)** → *verbo com sentido de estado e de ação*
Verbo cujo sentido muda entre a forma simples (estado) e a continuous (ação): `have`, `see`, `look`,
`be`, `come`.
`We had two replicas.` (estado: possuir) x `We were having a war room call.` (ação: realizar)

**Past continuous passive** → *passado contínuo na voz passiva*
`was/were being` + forma `-ed`/participle: ação em curso sofrida pelo sujeito.
`The flaky test was being skipped by the CI config.`

**Timeline (post-mortem)** → *linha do tempo (post-mortem)*
Seção de relato de incidente com marcos em past simple e estados de fundo em past continuous.
`13:58 — the deploy started. 14:00 — the cluster was still draining connections.`
