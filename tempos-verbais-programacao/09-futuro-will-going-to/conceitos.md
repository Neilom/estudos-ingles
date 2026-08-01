# Glossário — Futuro I (`will`, `be going to`, presente com valor futuro)

Formato: **termo em inglês** — termo gramatical em português — definição — exemplo de programação.

---

**future time reference** — referência a tempo futuro
Qualquer forma que aponte para um momento posterior ao da fala. Em inglês não é um tempo verbal (tense), e sim um conjunto de recursos. Fonte: Cambridge, *Future*.
> `We're cutting the release on Friday.`

**tense** — tempo verbal (forma marcada no verbo)
Forma do verbo que sinaliza tempo. O inglês marca apenas presente e passado no próprio verbo; não há forma de futuro. Fonte: Cambridge, *Tenses and time*.
> `deploy` (presente) / `deployed` (passado) — não existe `*deployill`.

**modal verb** — verbo modal
Verbo auxiliar que expressa modalidade (`will`, `shall`, `can`, `must`, `may`...), seguido da forma base, sem `to`, e que não aceita `do/does/did` nem outro modal ao lado.
> `The job will retry three times.`

**base form** — forma base (infinitivo sem `to`)
Forma do verbo sem terminação, usada depois de modal e depois de `going to`.
> `will **run**`, `is going to **fail**` — não `will to run`, não `will runs`.

**`will`** — modal de futuro
Modal usado para decisão tomada no momento da fala, previsão, promessa, oferta e pedido.
> `I'll bump the timeout to 30s.`

**`shall`** — modal `shall`
Modal restrito: para futuro só com `I`/`we`, mais formal que `will` e muito menos comum. Vivo sobretudo em perguntas de oferta/sugestão (`Shall I…?`) e em texto normativo.
> `Shall I split this into two PRs?`

**normative `shall`** — `shall` normativo / prescritivo
Uso muito formal em que `shall` expressa obrigação, não futuro. Em especificações IETF, RFC 2119 define `SHALL` como equivalente a `MUST` (requisito absoluto).
> `The client SHALL retry with exponential backoff.`

**contraction** — contração
Forma reduzida. `'ll` serve para `will` e `shall`; `won't` = `will not`; `shan't` = `shall not`. Fonte: Cambridge, *Will* / *Shall*.
> `It'll fail on cold start.` / `The build won't pass without the lockfile.`

**`'ll` as an independent form** — `'ll` como forma independente
Em alguns contextos `'ll` não é redução nem de `will` nem de `shall`: é a única opção natural, tipicamente para decisão pessoal. Fonte: Cambridge, *Will*.
> `A: Who's going to handle the rollback? B: I'll do it.`

**`gonna`** — grafia informal de `going to`
Representação escrita da pronúncia coloquial. Oxford classifica como *informal, non-standard*; não usar em texto de trabalho.
> Fala: "I'm gonna revert that." / Escrito no PR: `I'm going to revert that.`

**`be going to`** — futuro com `be going to`
`am/is/are + going to +` forma base. Marca plano já decidido antes da fala, ou previsão baseada em evidência presente.
> `We're going to drop Node 18 support in v4.`

**intention** — intenção / plano
Função em que o falante relata algo que já resolveu fazer. Típica de `be going to`.
> `I'm going to extract this into a service next sprint.`

**prediction** — previsão
Afirmação sobre o que o falante acredita que vai acontecer. Com `will` quando é afirmação de certeza/fato; com `be going to` quando há evidência presente.
> `will`: `The reindex will take about four hours.` / `be going to`: `Look at the heap graph — it's going to OOM.`

**evidence in the present** — evidência presente
Sinal observável agora que sustenta a previsão; é o gatilho para `be going to` em vez de `will`. Fonte: Cambridge, *Future: be going to*.
> `The queue depth is climbing — consumers are going to fall behind.`

**immediate decision** — decisão imediata (tomada na hora)
Decisão formada no próprio momento da fala; gatilho canônico de `will`/`'ll`. Fonte: Cambridge, *Will*.
> Comentário no review: "This can race." → `Fair point, I'll add a lock.`

**offer** — oferta
Colocar-se à disposição para fazer algo, normalmente com `I'll` ou `Shall I…?`.
> `I'll review your PR right after lunch.`

**promise** — promessa
Compromisso com o interlocutor, expresso com `will`.
> `I'll have the post-mortem written by Friday.`

**willingness** — disposição
Sentido de "estar disposto a", expresso por `will`. Fonte: British Council, *Talking about the future* ("to mean want to or be willing to").
> `Marcos will help with the data backfill.`

**request** — pedido
Pedido feito com `Will you…?`.
> `Will you take a second look at the migration script?`

**arrangement** — arranjo / combinado
Plano já acertado, com hora e lugar e, tipicamente, com outra pessoa. Gatilho do present continuous com valor futuro. Fonte: British Council, *Future forms*.
> `We're deploying on Thursday at 10:00 UTC.`

**present continuous for future** — presente contínuo com valor futuro
`be + -ing` apontando para o futuro, marcando arranjo já decidido. Não serve para previsão.
> `I'm presenting the RFC at the architecture sync on Monday.`

**present simple for future** — presente simples com valor futuro
Presente simples apontando para o futuro, para fato certo, cronograma ou timetable.
> `The sprint starts on Monday.` / `The token expires in 24 hours.`

**timetable / schedule** — cronograma / horário fixo
Agenda que existe independentemente do falante; contexto do present simple futuro. Fonte: Cambridge, *Future: present simple to talk about the future*.
> `Standup is at 9:30.` / `The nightly build runs at 02:00.`

**subordinate clause with `when` / `if`** — oração subordinada de tempo ou condição
Oração introduzida por `when`, `before`, `after`, `as soon as`, `until`, `if`, `whether`: leva present simple, não `will`, mesmo referindo-se ao futuro. Ver tópico 12.
> `I'll merge it as soon as CI **passes**.` — não `as soon as CI will pass`.

**`will be able to` / `will have to`** — perífrases modais no futuro
Substitutos obrigatórios de `will can` e `will must`, porque dois modais não podem se combinar. Fonte: Cambridge, *Will*.
> `Once the index is built, we'll be able to query by tenant.`

**`be about to`** — estar a ponto de
`be about to +` forma base: algo esperado para muito breve. Não se combina com expressão de tempo. Fonte: Cambridge, *Future: other expressions*.
> `Don't merge — the pipeline is about to finish.`

**`be due to`** — estar previsto para
`be due to +` forma base: algo agendado. Registro neutro/formal, comum em status report.
> `The cert is due to expire on the 30th.`

**`be to`** — construção `be to`
`be to +` forma base: decisão formal, obrigação ou instrução; comum em texto formal e manchete.
> `Each service is to expose a /healthz endpoint.`

**future in the past** — futuro do pretérito
Referência a algo que era futuro em relação a um ponto no passado, com `would` ou past continuous. Escopo de outro tópico; listado aqui porque aparece na lista da Cambridge.
> `The ticket said the job would retry automatically.`
