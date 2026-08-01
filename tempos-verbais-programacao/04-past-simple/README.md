---
topico: "Past simple (passado simples)"
peso: "10%"
pre_requisitos:
  - "01 Fundamentos"
tempo_estimado: "3-4 horas"
atualizado_em: 2026-08-01
---

# Past simple (passado simples)

## Por que isso importa

O past simple é o tempo verbal do **"o que eu fiz ontem"**: é com ele que você abre sua fala no daily standup, escreve a linha do changelog de uma release já publicada e monta a timeline de um post-mortem ("At 14:32 UTC the deploy promoted build 4821"). Cambridge define o uso central como **definite time in the past** — tempo definido no passado —, e é exatamente isso que um standup e um RCA (root cause analysis) fazem: amarram cada ação a um momento fechado. Errar aqui custa caro em dois lugares visíveis: na entrevista técnica em inglês ("At my last company I built…") e no relatório de incidente, onde o time inteiro lê a sua sequência de eventos. E é o tempo onde falante de português mais escorrega: `I didn't fixed`, `did you went`, `I have deployed it yesterday`.

## Conceitos-chave

### 1. Past simple para tempo definido no passado (definite time in the past)

**Definição:** forma verbal que descreve ação, evento ou estado **concluído** num momento do passado, geralmente marcado explicitamente (`yesterday`, `two hours ago`, `last week`, `in 2023`, `at 14:32 UTC`).

- **Quando usar:** ação encerrada e localizada no tempo. `I deployed the fix yesterday.` / `The incident started at 14:32 UTC.` Cambridge: "We use the past simple to talk about definite time in the past (often we specify when something happened, e.g. yesterday, three weeks ago, last year, when I was young)".
- **Quando NÃO usar:** quando o período **ainda não fechou** ou você fala de "tempo até agora" (`this week`, `today` ainda em curso, `so far`, `yet`) — aí é present perfect. Cambridge é explícito: "We use the present perfect, not the past simple, to refer to time up to now: *I haven't paid my electricity bill yet.* Not: *I didn't pay my electricity bill yet.*"

### 2. Past simple sem marcador temporal explícito

**Definição:** past simple usado sem expressão de tempo, quando **os dois lados já sabem** de que momento se fala.

- **Quando usar:** contexto compartilhado. Numa thread sobre o incidente de sexta: `We rolled back and error rates dropped.` Cambridge: "Sometimes there is no time expression when the past simple is used. This happens especially when we know the time."
- **Quando NÃO usar:** quando o leitor pode não saber o momento — aí a fonte recomenda tornar o tempo explícito (o próprio Cambridge contrasta `She was in my class at primary school` com `…at primary school in the 70s`). Em post-mortem, sempre explicite: timestamp é parte do documento.

### 3. Regulares: base form + `-ed`

**Definição:** verbos que formam past simple e `-ed` form (particípio) adicionando `-ed`/`-d` à base form. Cambridge: "For regular verbs, we add -ed to the base form of the verb (work – worked) or -d if the verb already ends in e (move–moved)".

- **Quando usar:** default. Quase todo verbo de jargão técnico é regular: `deploy → deployed`, `merge → merged`, `refactor → refactored`, `mock → mocked`, `deprecate → deprecated`, `scale → scaled`, `log → logged`.
- **Quando NÃO usar:** quando o verbo está na tabela de irregulares (§ Números e limites). Não existe `builded`, `breaked`, `readed`, `setted`.

### 4. Irregulares

**Definição:** verbos com past simple próprio, não derivado de `-ed`. Cambridge: "Many verbs are irregular. Here are some common ones. Each one has to be learnt."

- **Quando usar:** sempre que o verbo for da lista — e a lista concentra justamente os verbos de rotina de dev: `build/built`, `break/broke`, `run/ran`, `write/wrote`, `send/sent`, `find/found`.
- **Quando NÃO usar:** a forma irregular **não** aparece depois de `did`/`didn't`. Cambridge: "we make questions and negatives with irregular verbs in the same ways as for regular verbs" → `Did you build it?`, não `Did you built it?`.

### 5. Negativa e interrogativa com `did` / `didn't`

**Definição:** negativa e pergunta se formam com o auxiliar `did` + **base form** do verbo principal; o verbo principal perde a marca de passado (a marca migra para o auxiliar).

- **Quando usar:** toda negativa e toda pergunta em past simple de verbo pleno. `I didn't finish the migration.` / `Did the tests pass?`
- **Quando NÃO usar:** com o verbo `be`. `be` não usa `did`: negativa é `wasn't`/`weren't`, pergunta é `Was the build red?` — nunca `Did the build be red?`. Também não use `did` junto com a forma de passado do verbo principal (`didn't fixed`, `did you went`).

### 6. `was` / `were`

**Definição:** past simple irregular de `be`. Cambridge: "Past: (I, she, he, it) **was**, (you, we, they) **were**".

- **Quando usar:** estados e descrições no passado, muito comum em post-mortem: `The root cause was a missing index.` / `Both replicas were out of sync.`
- **Quando NÃO usar:** não use `was/were` + base form para formar passado (`was deploy` não existe). `was/were + -ing` já é past continuous, outro tópico; e Cambridge alerta que past continuous **não** serve para evento concluído em hora específica: "*I called her office at 4 o'clock yesterday afternoon.* Not: *I was calling her office at 4 o'clock yesterday afternoon.*"

### 7. `used to` para hábito ou estado passado que não é mais verdade

**Definição:** semi-modal seguido de base form. Cambridge: "We use used to when we refer to things in the past which are no longer true. It can refer to repeated actions or to a state or situation".

- **Quando usar:** contraste passado/presente — pão-de-cada-dia em RFC, ADR e entrevista. `We used to deploy once a month.` (e hoje não) / `That service used to own the billing logic.`
- **Quando NÃO usar:** (a) para ação única e datada — aí é past simple puro (`We migrated in 2023`, não `We used to migrate in 2023`); (b) **nunca** com o verbo `be` antes: Cambridge marca como erro "*We are used to go…*", "*We use to go…*", "*We were used to go…*"; (c) não confunda com `be used to` = "estar acostumado a", que pede substantivo/pronome/`-ing`.

### 8. `would` para ação habitual no passado

**Definição:** modal usado para ações e eventos típicos e repetidos no passado. Cambridge: "We use would to refer to typical habitual actions and events in the past. This is usually a formal use and it often occurs in stories (narratives)."

- **Quando usar:** narrar rotina repetida, depois de já ter estabelecido o cenário. `Back then we used to release manually. Someone would tag the commit, someone else would run the script, and we would watch the logs for an hour.`
- **Quando NÃO usar:** para **estados**. Cambridge: "We can't use would in this way to talk about states. In these cases, we say used to instead of would: *I used to live in Melbourne when I was a kid.* Not: *I would live in Melbourne when I was a kid.*" Logo: `The API used to be synchronous`, não `The API would be synchronous`.

### 9. Past simple para narrar sequência de eventos (post-mortem / RCA)

**Definição:** uma cadeia de past simples lê-se na ordem em que está escrita. Cambridge: "When one past event happens after another, the first one mentioned in the past simple happened first and the second one happened next, and so on. If we change the order of the verbs, this changes the meaning."

- **Quando usar:** timeline de incidente, "steps to reproduce", reconstituição de bug. `The consumer lost the connection, retried three times, and then dropped the message.`
- **Quando NÃO usar:** quando você precisa marcar que um evento é **anterior** a outro evento passado já mencionado — aí entra past perfect (`had` + `-ed` form), outro tópico. Cambridge também orienta usar `before`/`earlier`/`previously` (não `ago`) para apontar um ponto antes de um momento passado específico.

## Comparações que confundem

| Par | Use o primeiro quando… | Use o segundo quando… | Exemplo de dev |
| --- | --- | --- | --- |
| **past simple** x **present perfect** (obrigatório) | tempo **definido e fechado** no passado: `yesterday`, `two weeks ago`, `last year`, `in 1995` | **tempo até agora**, período ainda aberto: `today`, `this year`, `in the last six months`, `so far`, `yet`, `since` | ✅ `I deployed it yesterday.` / ✅ `I haven't deployed it yet.` — ❌ `I have deployed it yesterday.` |
| **past simple** x **past continuous** | evento **concluído** em hora específica ou hábito passado | evento de **fundo**, em andamento | ✅ `I called the API at 4 p.m. yesterday.` — ❌ `I was calling the API at 4 p.m. yesterday.` (evento principal) |
| **past simple** x **used to** | ação única e datada, ou quando não interessa contrastar com o presente | hábito/estado passado **que não é mais verdade**; Cambridge diz que os dois se aproximam no sentido habitual: "*I did a lot of travelling when I was younger.* (or *I used to do a lot of travelling…*)" | ✅ `We migrated to Postgres in 2023.` / ✅ `We used to run MySQL.` |
| **used to** x **would** | hábito **ou estado**; abre a narrativa | só **hábito/ação repetida**, registro mais formal, dentro de narrativa já iniciada | ✅ `The job used to be a cron.` — ❌ `The job would be a cron.` (estado) |
| **used to** x **be used to** | "antes era assim, hoje não" — segue base form | "estar acostumado a" — segue substantivo, pronome ou `-ing`; serve para passado, presente e futuro | ✅ `We used to deploy on Fridays.` / ✅ `I'm used to on-call rotations.` — ❌ `We are used to deploy on Fridays.` (se o sentido for "antes deployávamos") |
| **`ago`** x **`before` / `earlier` / `previously`** | contagem para trás **a partir de agora**, com past simple | ponto anterior a um **momento passado** já mencionado (frequentemente com past perfect) | ✅ `The alert fired two hours ago.` / ✅ `The same alert had fired four days before.` |
| **`ago`** x **`for`** | *quando* aconteceu | *quanto tempo* durou | ✅ `We shipped it three weeks ago.` / ✅ `The outage lasted for 19 minutes.` |
| **`did` + base form** x **passado do verbo principal** | negativa e pergunta | afirmativa | ✅ `Did you run the migration?` / ✅ `I ran the migration.` — ❌ `Did you ran the migration?` |

## Números e limites

### Regras de ortografia do `-ed` (4 regras + exceção)

| # | Regra | Exemplos | Exemplo de dev | Fonte |
| --- | --- | --- | --- | --- |
| 1 | Regra geral: base form **+ `-ed`** | `clean → cleaned`, `echo → echoed`, `email → emailed`, `sail → sailed` | `deploy → deployed`, `log → logged`* | Cambridge, *Spelling and verb forms* |
| 2 | Termina em **`-e`** → só **`+ d`** | `agree → agreed`, `dine → dined`, `love → loved`, `move → moved` | `merge → merged`, `cache → cached`, `parse → parsed` | Cambridge, *Spelling and verb forms* / *Past simple: form* |
| 3 | Termina em **consoante + `-y`** → `-y` vira `i` **+ `-ed`** | `apply → applied`, `cry → cried`, `reply → replied` | `retry → retried`, `copy → copied`, `verify → verified` | Cambridge, *Spelling and verb forms* |
| 4 | **Monossílabo** com **uma vogal + consoante** → **dobra a consoante final** antes de `-ed` | `stop → stopped`, `plan → planned` | `drop → dropped`, `map → mapped`, `commit → committed`** | Cambridge, *Past simple: form* |
| exc. | Vogal + `-y` em `pay`/`say`: `-y` vira `i` e adiciona só `-d` | `pay → paid`, `say → said` | `pay → paid` (billing) | Cambridge, *Spelling and verb forms* ("There are three common exceptions") |

\* `log → logged` cai na regra 4 (dobra por ser monossílabo vogal+consoante), não na 1.

\*\* `commit` tem mais de uma sílaba: Cambridge diz que aí "we double the consonant only when the word ends in a **stressed** syllable" (`prefer → preferred`, `transmit → transmitted`, `admit → admitting`) — e não dobra quando a tônica é a primeira sílaba (`visit → visiting`, `enter → entered`).

**Quando NÃO dobrar** (Cambridge, *Spelling: doubling consonants*):
- se a palavra termina em **duas consoantes escritas**: `export → exported`, `insist → insisted`, `lift → lifted` → dev: `mount → mounted`, `restart → restarted`, `commit`? não: termina em uma consoante — cai na regra da sílaba tônica acima;
- se há **duas vogais escritas juntas**: `rained`, `repeated` → dev: `deploy → deployed`, `stream → streamed`, `queue → queued`;
- e atenção BrE/AmE: Cambridge registra que palavras com mais de duas sílabas terminadas em `l` dobram mesmo sem tônica final (`labelling`, `travelling`, `programmed`) e que "in American English the single consonant spelling is usually more common: labeling, traveler".

### Pronúncia do `-ed`: 3 possibilidades

| Som | Contexto | Exemplos (Cambridge) | Fonte |
| --- | --- | --- | --- |
| /d/ | depois de vogal e de consoante **sonora** (exceto /d/) | `cried, tried, smiled, planned, lived` | Cambridge, *Past simple: pronunciation of -ed* |
| /t/ | depois de consoante **surda** (exceto /t/) | `picked, hopped, laughed, crossed, pushed, watched` | idem |
| /ɪd/ | depois de **/d/** e **/t/** | `decided, ended, landed, started, visited, waited` | idem |

Aplicado ao jargão: `deployed` /d/, `mocked` /t/, `deprecated` e `restarted` /ɪd/ (duas sílabas audíveis no fim).

### Tabela de irregulares mais usados por dev

⚠️ verificar: **não há**, nas fontes consultadas, dado de corpus sobre frequência de verbos irregulares especificamente em texto de software. A seleção abaixo é prática (verbos do dia a dia de engenharia); as **formas**, sim, vêm de fonte oficial.

| base form | past simple | `-ed` form (past participle) | Uso típico | Fonte |
| --- | --- | --- | --- | --- |
| be | **was** (I/she/he/it) / **were** (you/we/they) | been | `The root cause was…` | Cambridge, *Table of irregular verbs* |
| begin | **began** | begun | `The degradation began at 14:35 UTC.` | idem |
| break | **broke** | broken | `My change broke the build.` | idem |
| build | **built** | built | `CI built the image in 90 s.` | idem |
| choose | **chose** | chosen | `We chose SQS over Kafka.` | idem |
| cut | **cut** | cut | `We cut a hotfix release.` | idem |
| deal | **dealt** | dealt | `I dealt with the flaky tests.` | Cambridge Dictionary, verbete *deal* |
| do | **did** | done | `Who did the last review?` | Cambridge, *Table of irregular verbs* |
| find | **found** | found | `I found the leak in the resizer.` | idem |
| get | **got** | got (AmE também **gotten**) | `I got paged at 3 a.m.` | Cambridge, *Table of irregular verbs*; forma `gotten` no verbete *get* ("past participle got or US usually gotten") |
| go | **went** | gone | `Error rates went up to 41%.` | Cambridge, *Table of irregular verbs* |
| have | **had** | had | `We had no alert for that path.` | idem |
| keep | **kept** | kept | `The consumer kept retrying.` | idem |
| know | **knew** | known | `Nobody knew the flag was on.` | idem |
| lose | **lost** | lost | `We lost 12 messages.` | idem |
| make | **made** | made | `I made the field nullable.` | idem |
| mean | **meant** | meant | `That meant a full reindex.` | idem |
| put | **put** | put | `I put the config in SSM.` | idem |
| read /riːd/ | **read /red/** | read /red/ | `I read the logs.` (escrita igual, som diferente) | idem (Cambridge marca a pronúncia) |
| run | **ran** | run | `I ran the migration on staging.` | idem |
| see | **saw** | seen | `We saw 500s on three pods.` | idem |
| send | **sent** | sent | `The webhook sent a duplicate.` | idem |
| set | **set** | set | `I set the TTL to 60 s.` | idem |
| shut | **shut** | shut | `We shut the endpoint down.` | idem |
| split | **split** | split | `I split the PR in two.` | Cambridge Dictionary, verbete *split* ("past tense and past participle split"); confirmado em Oxford Learner's Dictionaries, *split* |
| take | **took** | taken | `The rollback took 4 minutes.` | Cambridge, *Table of irregular verbs* |
| throw | **threw** | thrown | `The client threw a timeout.` | idem |
| write | **wrote** | written | `I wrote the regression test.` | idem |

Note o padrão que engana: em `cut, put, set, shut, split, read`, a forma **escrita** não muda — só o contexto (e, em `read`, a pronúncia) revela que é passado.

### Marcadores temporais que forçam past simple

Lista fechada, extraída das fontes (não é lista exaustiva do idioma — é o conjunto que as fontes citam explicitamente como "definite time in the past"):

| Marcador | Exemplo de dev | Fonte |
| --- | --- | --- |
| `yesterday` | `Yesterday I finished the retry logic.` | Cambridge, *Past simple: uses* e *Past simple or present perfect?* |
| `last week` / `last year` / `last night` | `We shipped 2.4.0 last week.` | Cambridge, *Past simple: uses* ("last year") |
| `… ago` (`two hours ago`, `three weeks ago`) | `The alert fired two hours ago.` | Cambridge, *Past simple: uses*; *Ago*: "We normally use ago with the past simple. We don't use it with the present perfect" |
| `in` + ano (`in 2023`, `in 1995`) | `We migrated to Postgres in 2023.` | Cambridge, *Past simple or present perfect?* ("in 1995"; "We met in January 1975") |
| `at` + hora (`at 14:32 UTC`, `at 4 o'clock yesterday`) | `At 14:32 UTC the pipeline promoted build 4821.` | Cambridge, *Past: typical errors* ("I called her office at 4 o'clock yesterday afternoon") — `UTC` é só o rótulo de fuso, não altera a gramática |
| `when` + oração no passado | `When I joined the team, CI took 40 minutes.` | Cambridge, *Past simple: uses* ("when I was young") |

E o espelho: `today`, `this week`, `this year`, `in the last six months`, `so far`, `yet`, `since` apontam para **tempo até agora** e pedem present perfect (Cambridge, *Past simple or present perfect?*).

### Formas de `did` / `didn't`: as 6 do quadro do Cambridge

| Forma | Estrutura | Exemplo de dev |
| --- | --- | --- |
| afirmativa (+) | sujeito + past simple | `I fixed the flaky test.` |
| negativa (−) forma plena | sujeito + `did not` + **base form** | `I did not fix the flaky test.` |
| negativa (−) forma contraída | sujeito + `didn't` + **base form** | `I didn't fix the flaky test.` |
| interrogativa (? +) | `Did` + sujeito + **base form** | `Did you fix the flaky test?` |
| interrogativa negativa (? −) plena | `Did` + sujeito + `not` + base form | `Did you not fix the flaky test?` |
| interrogativa negativa (? −) contraída | `Didn't` + sujeito + base form | `Didn't you fix the flaky test?` |

Fonte: Cambridge, *Past simple: form* (quadro `+ / − full / − short / ? + / ? – full / ? – short`).

Formas de `used to` (Cambridge, *Used to*):
- afirmativa: **`used to`** + base form — invariável ("In statements, the form used to does not change");
- negativa mais comum: **`didn't use to`** — Cambridge registra que `didn't used to` também é comum mas "many people consider the form with the final -d to be incorrect, and you should not use it in exams";
- negativa muito formal: `used not to`;
- pergunta: **`Did you use to…?`** (mesma ressalva sobre o `-d` final).

## Frases prontas para o trabalho

| # | Contexto | Inglês | Português |
| --- | --- | --- | --- |
| 1 | Daily standup — o que fiz | **Yesterday I finished** the retry logic for the webhook consumer. | Ontem eu terminei a lógica de retry do consumidor de webhook. |
| 2 | Daily standup — o que fiz | **Yesterday I picked up** SAL-1423 and **split** it into two smaller PRs. | Ontem eu peguei a SAL-1423 e a dividi em dois PRs menores. |
| 3 | Daily standup — negativa | **I didn't finish** the migration script — **I ran into** a lock timeout on the `users` table. | Não terminei o script de migração — bati num lock timeout na tabela `users`. |
| 4 | Daily standup — blocker | **I got blocked** because staging **was** down for about two hours. | Fiquei travado porque o staging ficou fora do ar por umas duas horas. |
| 5 | Daily standup — pair programming | **I paired** with Ana on the caching layer and we **shipped** it to staging. | Fiz par com a Ana na camada de cache e subimos para o staging. |
| 6 | Changelog / release notes | In 2.4.0 we **replaced** Moment.js with date-fns and the bundle **shrank** by 38 kB. | Na 2.4.0 substituímos o Moment.js pelo date-fns e o bundle encolheu 38 kB. |
| 7 | Changelog / release notes | This release **dropped** support for Node 18 and **removed** the deprecated `/v1/orders` endpoint. | Esta release removeu o suporte ao Node 18 e retirou o endpoint depreciado `/v1/orders`. |
| 8 | Timeline de incidente | **At 14:32 UTC**, the deploy pipeline **promoted** build 4821 to production. | Às 14:32 UTC, a pipeline de deploy promoveu a build 4821 para produção. |
| 9 | Timeline de incidente | **At 14:35 UTC**, error rates **went** from 0.2% to 41% and the SLO alert **fired**. | Às 14:35 UTC, a taxa de erro subiu de 0,2% para 41% e o alerta de SLO disparou. |
| 10 | Timeline de incidente | The on-call engineer **got** the page two minutes later and **started** the investigation. | O engenheiro de plantão recebeu o alerta dois minutos depois e começou a investigação. |
| 11 | Timeline de incidente | We **rolled back** to build 4820 at 14:51 UTC and error rates **dropped** to baseline. | Fizemos rollback para a build 4820 às 14:51 UTC e a taxa de erro voltou ao normal. |
| 12 | Post-mortem — causa raiz | The root cause **was** a missing index on `orders.tenant_id`. | A causa raiz foi um índice ausente em `orders.tenant_id`. |
| 13 | Post-mortem — detecção | We **didn't detect** the problem earlier because the alert threshold **was set** to five minutes. | Não detectamos o problema mais cedo porque o limiar do alerta estava em cinco minutos. |
| 14 | Post-mortem — sequência | The consumer **lost** the connection, **retried** three times, and then **dropped** the message. | O consumidor perdeu a conexão, tentou três vezes e então descartou a mensagem. |
| 15 | Code review — comentário | **I left** three comments on the PR; the last one **was** about the missing null check. | Deixei três comentários no PR; o último era sobre a checagem de null que falta. |
| 16 | Code review — pergunta | **Why did you choose** a queue instead of a cron job here? | Por que você escolheu uma fila em vez de um cron job aqui? |
| 17 | Slack — cobrança gentil | **Did you run** the migration on staging before you **merged**? | Você rodou a migração no staging antes de fazer o merge? |
| 18 | Descrição de PR | **I split** the change in two commits: the first one **renamed** the module, the second one **added** the new handler. | Dividi a mudança em dois commits: o primeiro renomeou o módulo, o segundo adicionou o novo handler. |
| 19 | Entrevista técnica | At my last company **I built** a service that **handled** about 3,000 requests per second. | Na minha última empresa eu construí um serviço que atendia cerca de 3.000 requisições por segundo. |
| 20 | Entrevista / RFC — contraste | We **used to deploy** once a month; now we deploy several times a day. | Antes a gente fazia deploy uma vez por mês; hoje fazemos várias vezes ao dia. |
| 21 | RFC / ADR — narrativa de rotina antiga | Back then, releases **were** manual: someone **would tag** the commit, someone else **would run** the script, and we **would watch** the logs for an hour. | Naquela época as releases eram manuais: alguém taggeava o commit, outra pessoa rodava o script e a gente ficava olhando os logs por uma hora. |

⚠️ verificar: a convenção de changelog que escreve entradas sem sujeito (`Fixed:`, `Added:`, `Removed:`) **não** é descrita em nenhuma das fontes gramaticais consultadas (Cambridge, British Council), e a análise dessa forma (past simple sem sujeito vs. particípio) não pode ser confirmada nelas. Trate como convenção de escrita técnica. Em frase completa — como nos exemplos 6 e 7 — o past simple está seguro.

## Pegadinhas

| ❌ Errado | ✅ Certo | Por quê |
| --- | --- | --- |
| `I didn't fixed the bug.` | `I didn't fix the bug.` | Depois de `did`/`didn't` vem **base form**. A marca de passado já está no auxiliar. |
| `The deploy didn't worked.` | `The deploy didn't work.` | Mesma regra — e é o erro nº 1 de brasileiro em standup. |
| `Did you went to the retro?` | `Did you go to the retro?` | `Did` + base form, mesmo com irregular. |
| `Did the tests passed?` | `Did the tests pass?` | Idem, com regular. |
| `Did you built the image?` | `Did you build the image?` | Idem, com irregular. |
| `I have deployed it yesterday.` | `I deployed it yesterday.` | `yesterday` é tempo definido no passado → past simple. Cambridge: "*We met in January 1975.* Not: *We have met in January 1975.*" |
| `I have received the alert two hours ago.` | `I received the alert two hours ago.` | Cambridge, *Ago*: "We normally use ago with the past simple. We don't use it with the present perfect". |
| `I didn't pay the invoice yet.` | `I haven't paid the invoice yet.` | `yet` = tempo até agora → present perfect (Cambridge, *Past: typical errors*). |
| `I was calling the API at 4 p.m. yesterday.` (evento principal, concluído) | `I called the API at 4 p.m. yesterday.` | Cambridge, *Past: typical errors*: past continuous não serve para evento concluído em hora específica. |
| `We was in the same squad.` | `We were in the same squad.` | `was` = I/she/he/it; `were` = you/we/they. |
| `Did the build be red?` | `Was the build red?` | `be` não usa `did` para pergunta nem negativa. |
| `The build was breaked.` | `The build broke.` (ou `The build was broken.`) | `break` é irregular: `broke` / `broken`. |
| `I builded the image.` | `I built the image.` | `build → built`. |
| `I readed the logs.` | `I read the logs.` (som /red/) | `read` não muda na escrita; só a pronúncia vira /red/. |
| `I setted the flag to true.` | `I set the flag to true.` | `set → set → set`. Mesmo caso: `cut`, `put`, `shut`, `split`. |
| `I copyed the config.` | `I copied the config.` | Consoante + `-y` → `-ied` (regra 3). Idem `retried`, `verified`. |
| `The job was stoped.` / `The job stoped.` | `The job stopped.` | Monossílabo vogal+consoante dobra a consoante (regra 4). |
| `We deployd the fix.` | `We deployed the fix.` | `deploy` tem **vogal + y** → só `-ed`, sem trocar por `i` e sem cortar letra. |
| `We are used to deploy on Fridays.` (querendo dizer "antes a gente deployava") | `We used to deploy on Fridays.` | Cambridge marca `are used to go` / `were used to go` como erro para esse sentido. `be used to` = "estar acostumado a" + substantivo/`-ing`. |
| `We use to deploy on Fridays.` | `We used to deploy on Fridays.` | A forma é invariável `used to`; sem o `-d` não existe nesse sentido. |
| `The API would be synchronous.` (querendo dizer "antes era") | `The API used to be synchronous.` | `would` não descreve **estado** passado (Cambridge, *Would*). |
| `Didn't used to she own that service?` | `Didn't she use to own that service?` | Ordem `Didn't` + sujeito + `use to`; e Cambridge recomenda evitar o `-d` final em prova. |

## Checklist de domínio

- [ ] Digo de cabeça, em uma frase, quando é past simple e quando é present perfect (tempo **definido e fechado** vs. **tempo até agora**).
- [ ] Recito as 4 regras de ortografia do `-ed` (+ `pay/paid`, `say/said`) e aplico em `deployed`, `merged`, `retried`, `dropped`, `committed`.
- [ ] Sei quando **não** dobrar a consoante (duas consoantes escritas, duas vogais juntas, tônica na primeira sílaba).
- [ ] Produzo sem hesitar o past simple de: build, break, run, write, send, find, read, set, put, get, make, take, go, do, have, be, begin, choose, cut, deal, keep, know, lose, mean, see, shut, split, throw.
- [ ] Lembro que `cut, put, set, shut, split, read` não mudam na escrita — e que `read` muda de som para /red/.
- [ ] Monto negativa e pergunta com `did`/`didn't` + **base form**, sem duplicar a marca de passado.
- [ ] Faço negativa e pergunta de `be` **sem** `did` (`wasn't`, `weren't`, `Was…?`, `Were…?`).
- [ ] Escolho `was` ou `were` pela pessoa, na hora.
- [ ] Uso `used to` para hábito **ou** estado que não é mais verdade, e sei que `would` só cobre hábito/ação repetida.
- [ ] Diferencio `used to` de `be used to` sem pensar.
- [ ] Sei que `ago` pede past simple e que `before`/`earlier`/`previously` é que apontam para antes de um momento passado.
- [ ] Abro meu standup com uma frase em past simple, incluindo o que **não** consegui fazer (`I didn't…`).
- [ ] Escrevo uma timeline de incidente com 4 eventos em ordem, cada um com timestamp.
