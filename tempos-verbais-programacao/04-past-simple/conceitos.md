# Glossário — Past simple

Termos que aparecem neste tópico. Formato: **termo em inglês** — *termo gramatical em português* — definição — exemplo de programação.

---

**Past simple** — *passado simples* — Forma verbal que expressa ação, evento ou estado concluído em um momento definido do passado. Cambridge chama esse uso central de "definite time in the past".
> `I deployed the hotfix at 15:04 UTC.`

**Base form** — *forma base / infinitivo sem "to"* — A forma do verbo sem nenhuma terminação (`work`, `build`, `deploy`). É a forma que aparece depois de `did`/`didn't` e depois de `used to`.
> `Did you deploy the hotfix?` (não `Did you deployed`)

**Regular verb** — *verbo regular* — Verbo cujo past simple e `-ed` form se formam adicionando `-ed` (ou só `-d`, se já termina em `-e`) à base form.
> `merge → merged`, `refactor → refactored`

**Irregular verb** — *verbo irregular* — Verbo com past simple próprio, não derivado de `-ed`; cada um precisa ser memorizado. Nas negativas e perguntas com `did`, o irregular volta à base form.
> `write → wrote`; `I wrote the test` / `I didn't write the test`

**`-ed` form / past participle** — *particípio passado* — Terceira forma do verbo, usada em perfect tenses e na voz passiva. Nos regulares é idêntica ao past simple; nos irregulares, às vezes não (`break → broke → broken`).
> `The build was broken by my commit.` (particípio) vs. `My commit broke the build.` (past simple)

**Consonant doubling** — *duplicação de consoante* — Regra de ortografia: em verbo monossílabo com uma vogal seguida de consoante, dobra-se a consoante final antes de `-ed`; em polissílabo, só quando a última sílaba é tônica.
> `drop → dropped`, `commit → committed`, mas `visit → visited`

**Auxiliary `did`** — *auxiliar "did"* — Forma passada do auxiliar `do`, usada para construir perguntas e negativas de verbos plenos no past simple. Ele carrega a marca de passado; o verbo principal fica na base form.
> `Did the pipeline promote the build?`

**`didn't`** — *contração de "did not"* — Forma contraída da negativa, padrão na fala e em texto informal (Slack, standup, comentário de PR).
> `I didn't finish the migration script.`

**Negative** — *negativa* — Construção com `did not`/`didn't` + base form. Nunca `didn't` + passado.
> `We didn't detect the regression in staging.`

**Interrogative / question form** — *interrogativa* — `Did` + sujeito + base form. Com `be`, não se usa `did`: inverte-se `was`/`were` com o sujeito.
> `Did you run the migration?` / `Was the alert noisy?`

**`was` / `were`** — *passado do verbo "be"* — `was` para I/she/he/it; `were` para you/we/they. Muito usado em post-mortem para descrever estado.
> `The root cause was a missing index; both replicas were out of sync.`

**Time expression / time marker** — *marcador temporal* — Expressão que ancora a ação no tempo. Marcadores de tempo definido no passado (`yesterday`, `last week`, `in 2023`, `two hours ago`, `at 14:32 UTC`) pedem past simple.
> `Yesterday I reviewed three PRs.`

**`ago`** — *"há" (contagem para trás a partir de agora)* — Advérbio que segue a expressão de tempo e se combina normalmente com past simple, não com present perfect.
> `The consumer crashed twenty minutes ago.`

**`used to`** — *"costumava" / semi-modal de hábito e estado passado* — Estrutura invariável seguida de base form, para o que era verdade no passado e não é mais (ação repetida **ou** estado). Negativa usual: `didn't use to`.
> `We used to keep all the business rules in the monolith.`

**`be used to`** — *"estar acostumado a"* — Diferente de `used to`: significa "estar familiarizado com" e é seguido de substantivo, pronome ou `-ing`; serve para passado, presente e futuro.
> `I'm used to reviewing PRs in a language I didn't write.`

**`would` (habitual past)** — *"would" de hábito passado* — Modal + base form para ações e eventos típicos e repetidos no passado; uso mais formal, comum em narrativa. Não serve para estados.
> `Every Friday someone would tag the release and we would watch the logs.`

**Narrative sequence / order of events** — *sequência narrativa / ordem dos eventos* — Cadeia de past simples lida na ordem escrita: o primeiro mencionado aconteceu primeiro. Base da timeline de incidente e do "steps to reproduce".
> `The pod restarted, lost its lease, and stopped consuming.`

**Post-mortem / RCA (root cause analysis)** — *análise de causa raiz* — Documento que reconstrói um incidente. Gênero onde o past simple domina: timeline, impacto, causa raiz e o que não foi detectado.
> `We didn't detect the drift because the check only ran on deploys.`

**Present perfect** — *pretérito perfeito composto ("have" + particípio)* — Tempo do "tempo até agora": período ainda aberto (`today`, `this week`, `so far`, `yet`, `since`). Contraste direto com past simple.
> `I haven't merged it yet.` (ainda aberto) vs. `I merged it yesterday.` (fechado)

**Past continuous** — *passado contínuo ("was/were" + -ing)* — Descreve evento de fundo em andamento no passado. Não substitui past simple para evento concluído em hora específica nem para hábito passado.
> `I was reading the logs when the second alert fired.`
