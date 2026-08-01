---
topico: "Fundamentos: formas verbais e aspecto"
peso: 10
pre_requisitos: []
tempo_estimado: "3h30 (2h de leitura + 1h30 de exercícios e revisão)"
atualizado_em: 2026-08-01
---

# Fundamentos: formas verbais e aspecto

## Por que isso importa

Todo tempo verbal do inglês é montado com **as mesmas cinco formas do verbo** mais **três auxiliares** (`be`, `do`, `have`). Não existe conjugação nova para decorar: existe combinação. Quem erra `I have wrote the migration` ou `the build is depending on cache` não errou "present perfect" nem "present continuous" — errou a forma do verbo e a escolha do auxiliar. Numa daily, num PR ou num post-mortem em inglês, esses dois erros são justamente os que mais chamam atenção, porque aparecem em cada frase. Dominar este tópico é o que faz os outros 90% do guia virarem simples substituição de peça.

## Conceitos-chave

### 1. As cinco formas do verbo (verb forms)

Cambridge lista **cinco formas** para os verbos principais (main verbs): base form (infinitivo), past form, past participle (ou `-ed form`), `-ing form` e a `-s form` de terceira pessoa do singular.

| Forma | Nome em português | Exemplo (`deploy`) | Exemplo (`write`) |
|---|---|---|---|
| base form / infinitive | forma base / infinitivo | deploy | write |
| `-s` form (3ª pessoa sing.) | 3ª pessoa do singular | deploys | writes |
| `-ing` form (present participle) | gerúndio / particípio presente | deploying | writing |
| past form (past simple) | pretérito simples | deployed | wrote |
| past participle (`-ed form`) | particípio passado | deployed | written |

- **Quando usar cada uma:** base form no infinitivo (com ou sem `to`), no present simple (exceto 3ª pessoa) e no imperativo; `-s` form só na 3ª pessoa do singular do present simple; `-ing` form depois de `be` (aspecto continuous) e como gerúndio; past form no past simple; past participle depois de `have` (aspecto perfect) e depois de `be` (voz passiva).
- **Quando NÃO usar:** nunca use past form depois de auxiliar. `I have wrote` está errado — depois de `have` vem o past participle (`written`). E nunca use `-s` form depois de auxiliar: `does he deploys` está errado.

> Nota terminológica: a página "Verbs: basic forms" do Cambridge fala em **três** formas *básicas* (base, past, `-ed`), porque `-s` e `-ing` são derivadas mecanicamente da base. A página "Verb forms" fala em **cinco formas**. Não é contradição: é o mesmo sistema contado de dois jeitos. Neste guia usamos as cinco.

### 2. Verbos regulares (regular verbs)

- **Definição:** somam `-ing` à base para a `-ing` form e `-ed` à base para past simple e past participle — e as duas últimas são **idênticas**.
- **Quando usar:** é a maioria dos verbos em inglês, incluindo praticamente todo o vocabulário técnico moderno (`deploy`, `merge`, `refactor`, `mock`, `commit`, `revert`, `rebase`, `lint`, `cache`, `queue`).
- **Quando NÃO usar:** não aplique `-ed` a verbo irregular. `I builded the image` não existe; é `built`.

### 3. Verbos irregulares (irregular verbs)

- **Definição:** seguem as mesmas regras dos regulares no present simple (base + `-s`), mas têm past simple e/ou past participle imprevisíveis.
- **Quando usar:** é lista fechada — tem que ser memorizada. Cambridge agrupa em quatro padrões: (a) as três formas iguais (`put/put/put`); (b) past simple e participle iguais, diferentes da base (`build/built/built`); (c) base em `-d`, past e participle em `-t` (`send/sent/sent`); (d) três formas diferentes (`write/wrote/written`).
- **Quando NÃO usar:** não invente irregularidade por analogia. `bring → brought` não autoriza `ping → *pought`; `ping` é regular (`pinged`).

#### Os ~30 irregulares que mais aparecem em software

Todas as formas abaixo conferidas na "Table of irregular verbs" (Cambridge English Grammar Today), com `-ing` e `-s` derivadas pelas regras de ortografia da mesma obra.

| base | `-s` (3ª pessoa) | `-ing` | past simple | past participle | uso típico em dev |
|---|---|---|---|---|---|
| be | is / am / are | being | was / were | been | `the pipeline is green` |
| begin | begins | beginning | began | begun | `the rollout has begun` |
| break | breaks | breaking | broke | broken | `this breaks the public API` |
| build | builds | building | built | built | `the image was built on CI` |
| choose | chooses | choosing | chose | chosen | `we chose Postgres over Mongo` |
| come | comes | coming | came | come | `the fix comes from upstream` |
| cut | cuts | cutting | cut | cut | `we cut a release branch` |
| deal | deals | dealing | dealt | dealt | `we dealt with the retries` |
| do | does | doing | did | done | `the migration is done` |
| find | finds | finding | found | found | `I found the root cause` |
| get | gets | getting | got | got (AmE `gotten`) | `we got a 500 on /orders` |
| go | goes | going | went | gone | `the node has gone offline` |
| have | has | having | had | had | `we have two replicas` |
| keep | keeps | keeping | kept | kept | `the worker keeps crashing` |
| know | knows | knowing | knew | known | `a known issue` |
| lose | loses | losing | lost | lost | `we lost three messages` |
| make | makes | making | made | made | `I made the field nullable` |
| mean | means | meaning | meant | meant | `this means a breaking change` |
| put | puts | putting | put | put | `I put it behind a flag` |
| read | reads | reading | read (/red/) | read (/red/) | `the config is read at boot` |
| rise | rises | rising | rose | risen | `latency has risen` |
| run | runs | running | ran | run | `the job runs every hour` |
| see | sees | seeing | saw | seen | `I saw the same trace` |
| send | sends | sending | sent | sent | `the webhook was sent twice` |
| set | sets | setting | set | set | `I set the TTL to 60s` |
| shut | shuts | shutting | shut | shut | `graceful shutdown shuts the pool` |
| split | splits | splitting | split | split | `we split the PR in two` |
| take | takes | taking | took | taken | `the query took 4s` |
| throw | throws | throwing | threw | thrown | `it throws a TypeError` |
| write | writes | writing | wrote | written | `the log was written to stdout` |

Três detalhes que valem ouro:

- **`read`** tem as três formas escritas iguais e pronúncias diferentes: base `/riːd/`, past e participle `/red/`. Em `the file was read`, você **fala** "red".
- **`get`**: past participle é `got` no inglês britânico; no inglês norte-americano falado, `gotten` "é quase sempre usado" (Oxford Learner's Dictionaries).
- **`rise`** é intransitivo (`latency rose`) e não confunde com `raise` (transitivo: `raise an exception`, `raise a PR`). Cambridge lista `raise/rise` explicitamente entre os pares que se confundem.

### 4. Os três auxiliares (auxiliary verbs): `be`, `do`, `have`

Cambridge: "There are three auxiliary verbs in English: `be`, `do` and `have`. Auxiliary verbs come before main verbs."

| Auxiliar | O que constrói | Forma que exige depois | Exemplo dev |
|---|---|---|---|
| `be` | aspecto **continuous** | `-ing` form | `CI **is running** the test suite` |
| `be` | voz **passiva** (passive) | past participle | `the hotfix **was merged** at 3 a.m.` |
| `do` | interrogativa, negativa e ênfase | base form | `**Does** the retry **use** backoff?` / `it **doesn't fail** locally` / `it **does work** in staging` |
| `have` | aspecto **perfect** | past participle | `I **have opened** a follow-up ticket` |

- **Quando NÃO usar `do`:** quando já existe outro auxiliar ou modal na frase. `Is the job running?` — não é `*Does the job be running?`. Mas quando `do` e `have` são **verbos principais**, o auxiliar `do` volta a ser obrigatório: `I **don't have** a repro`, `What **does** the service **do**?`.
- **Quando NÃO usar `be` + `-ing`:** com stative verbs (item 6).

### 5. Aspecto (aspect) e a matriz tempo × aspecto

- **Definição:** **tempo** (tense) situa o evento no eixo passado/presente; **aspecto** diz *como* você está olhando aquele evento — como um bloco fechado (simple), em andamento (continuous/progressive), como resultado que se conecta a outro ponto (perfect), ou como duração em andamento até um ponto (perfect continuous).
- **Fato estrutural que muda tudo:** Cambridge é explícito — "There is no future tense form of verbs in English." Futuro em inglês não é tempo verbal, é função expressa por `will`, `be going to`, present continuous etc. Por isso a linha "future" da matriz abaixo é uma conveniência didática, não uma flexão do verbo.

| | **simple** | **continuous** (`be` + `-ing`) | **perfect** (`have` + PP) | **perfect continuous** (`have` + `been` + `-ing`) |
|---|---|---|---|---|
| **present** | `it deploys` | `it is deploying` | `it has deployed` | `it has been deploying` |
| **past** | `it deployed` | `it was deploying` | `it had deployed` | `it had been deploying` |
| **future** (com `will`) | `it will deploy` | `it will be deploying` | `it will have deployed` | `it will have been deploying` |

A ordem dos elementos nunca muda: **`have` → `been` → `-ing`**. `has been running`, `had been running`, `will have been running`. Não existe `*has running been`.

- **Quando usar simple:** fato, rotina, evento fechado. `The cron job **runs** at 02:00 UTC.`
- **Quando usar continuous:** evento em progresso, estado temporário, mudança gradual, arranjo futuro já combinado. `Latency **is climbing**.` / `We **are shipping** it on Friday.`
- **Quando usar perfect:** resultado relevante agora (ou num ponto de referência), sem tempo específico. `I **have pushed** the fix.`
- **Quando usar perfect continuous:** duração de uma atividade até um ponto de referência. `The pod **has been restarting** for twenty minutes.`
- **Quando NÃO usar continuous:** com stative verbs, e quando você quer justamente o efeito de "fato permanente" (`Brazil **uses** BRL`, não `is using`).

### 6. Stative verbs (verbos de estado)

- **Definição:** verbos que descrevem um estado, não uma ação; normalmente aparecem na forma simple e **não** em continuous.
- Cambridge, na página "Present simple or present continuous?", nomeia grupos e verbos: `know, suppose, think, understand` (processos mentais); `admire, adore, detest, hate, like, respect` (sentimentos); `smell, taste` (sentidos); **`consist, contain, last`** (qualidades permanentes); `promise, swear` (atos de fala). Exemplo negativo dado pela própria fonte: `Each chapter **contains** …` — *Not: Each chapter is containing …*
- British Council organiza a mesma ideia em quatro grupos: pensamentos e opiniões (`agree, believe, doubt, guess, imagine, know, mean, recognise, remember, suspect, think, understand`), sentimentos (`dislike, hate, like, love, prefer, want, wish`), sentidos e percepções (`appear, be, feel, hear, look, see, seem, smell, taste`) e posse e medida (`belong, have, measure, own, possess, weigh`).
- **Quando NÃO usar `-ing`:** justamente com esses. `I **know** the root cause` — não `*I am knowing`. `This flag **belongs** to the billing module` — não `*is belonging`.
- **⚠️ verificar:** `depend` e `need` aparecem no enunciado deste tópico como stative, e na prática são tratados assim (`this **depends** on the cache warm-up`, `we **need** a rollback plan`), mas **não** os encontrei nas listas nomeadas do Cambridge English Grammar Today nem na página de stative verbs do British Council que consegui consultar. Trate como uso consolidado, não como regra citável.
- **Registro informal:** Cambridge registra que "in very informal speaking you will sometimes hear state verbs used as action verbs when they refer to actions over short periods" (`I'm not liking this book`) e avisa que "these uses are not usually found in traditional grammar books". Em Slack entre colegas, `I'm not loving this approach` passa. Em RFC, documentação ou entrevista, não use.

### 7. Verbos que mudam de sentido: `see`, `have`, `think` (e `be`, `look`, `come`)

Cambridge trata isso em "Verbs: types", contrastando o sentido de estado (forma simple) com o sentido de ação (simple ou continuous):

| Verbo | Estado → simple | Ação → aceita continuous |
|---|---|---|
| `see` | entender / perceber: `Do you **see** what I mean?` | encontrar-se com alguém: `Jane **is seeing** her boss today.` |
| `have` | possuir: `We **have** two dogs.` | realizar / consumir: `We**'re having** a meeting to discuss it.` |
| `be` | qualidade permanente: `She **is** very friendly.` | comportamento temporário: `She **is being** very unfriendly.` |
| `look` | parecer: `Your dress **looks** nice.` | olhar: `What **are** you **looking** at?` |
| `come` | origem: `I **come** from France.` | deslocar-se: `She **is coming** from France on Wednesday.` |
| `think` | opinião: `I **think** it's a race condition.` | processo mental em curso: `I**'m thinking** about the retry policy.` |

> `think` como opinião está na lista de verbos raramente usados em continuous (Cambridge, "Present simple or present continuous?"). O par opinião/processo (`I think` vs. `I'm thinking about`) é o contraste padrão em sala de aula e é coerente com a lógica estado/ação que o Cambridge aplica a `be`, `have`, `see`, `look` e `come` — mas **⚠️ verificar**: `think` não aparece na tabela estado/ação da página "Verbs: types", então prefira citar `see`/`have`/`be` quando precisar de exemplo com fonte.

## Comparações que confundem

| Par | Diferença | Errado / Certo |
|---|---|---|
| past simple vs. past participle | `wrote` é tempo próprio; `written` só existe colado em auxiliar (`have`/`be`) | ❌ `I have wrote the docs.` / ✅ `I have written the docs.` |
| `-ed form` de regular vs. irregular | no regular, past e participle coincidem; no irregular, muitas vezes não | ❌ `The image was build on CI.` / ✅ `The image was built on CI.` |
| `be` + `-ing` (continuous) vs. `be` + PP (passiva) | mesmo auxiliar, forma diferente, sentido oposto | `The runner **is deploying** it` (ele deploya) vs. `It **is deployed** by the runner` (ele é deployado) |
| `have` + PP (perfect) vs. `have` como verbo principal | auxiliar constrói aspecto; verbo principal significa "possuir/realizar" e exige `do` na negativa | `I **have fixed** it.` vs. `I **don't have** a repro.` |
| `do` auxiliar vs. `do` verbo principal | um constrói pergunta/negativa; o outro tem significado | `What **does** the service **do**?` (os dois na mesma frase) |
| simple vs. continuous | bloco/fato vs. em progresso/temporário | `The job **runs** hourly` (rotina) vs. `The job **is running** now` (agora) |
| perfect vs. perfect continuous | resultado vs. duração | `The pod **has restarted** twice` (quantas vezes) vs. `The pod **has been restarting** for 20 min` (por quanto tempo) |
| present simple vs. present continuous para permanência | Cambridge: permanente vs. temporário | `She **lives** with her parents` vs. `She**'s living** with her parents` (esperamos que mude) |
| `rise` vs. `raise` | `rise/rose/risen` sem objeto; `raise/raised/raised` com objeto | ❌ `The p99 raised.` / ✅ `The p99 **rose**.` / ✅ `We **raised** the timeout.` |
| `lose` vs. `loose` | `lose` é verbo; `loose` é adjetivo (Cambridge avisa) | ❌ `We loose messages.` / ✅ `We **lose** messages.` |

## Números e limites

| Item | Número / regra | Fonte |
|---|---|---|
| Formas dos verbos principais | **5**: base, past, past participle (`-ed form`), `-ing`, `-s` de 3ª pessoa | Cambridge, "Verb forms" |
| Formas *básicas* (contagem alternativa da mesma obra) | **3**: base form, past form, `-ed form` | Cambridge, "Verbs: basic forms" |
| Auxiliares em inglês | **3**, lista fechada: `be`, `do`, `have` | Cambridge, "Verbs: types" |
| Modais principais | **9**: `can, could, may, might, must, shall, should, will, would` | Cambridge, "Verbs: types" |
| Semi-modais | **4**: `dare, need, ought to, used to` | Cambridge, "Verbs: types" |
| Tempo futuro | **não existe** forma verbal de futuro em inglês | Cambridge, "Tenses and time": "There is no future tense form of verbs in English." |
| Formas de `be` no present simple | **3**: `am` / `is` / `are`; no past simple, **2**: `was` / `were`; `-ed form`: `been` | Cambridge, "Table of irregular verbs" |
| Ortografia — base em `-e` muda | tira o `-e` antes de `-ing` (`move → moving`); acrescenta só `-d` no past e no `-ed form` (`move → moved`) | Cambridge, "Verbs: basic forms" |
| Ortografia — consoante + `-y` | `y → ied` no past e no `-ed form` (`study → studied`); `-y` **não** muda antes de `-ing` (`studying`) | Cambridge, "Verbs: basic forms" |
| Ortografia — dobra de consoante | dobra se a base termina em vogal + consoante única **e** a última sílaba é tônica (`com**mit** → committing/committed`; `pre**fer** → preferring`). Não dobra se a última sílaba é átona (`de**ve**lop → developed`, `**vi**sit → visited`) | Cambridge, "Verbs: basic forms" |
| Ortografia — vogal + `l` | dobra **independentemente** da tonicidade em inglês britânico (`travel → travelling`, `control → controlling`); AmE escreve `traveling` | Cambridge, "Verbs: basic forms" e "Present continuous" |
| Ortografia — `-es` na 3ª pessoa | depois de `-ch, -ss, -sh, -x, -zz`: `watches, misses, washes, mixes, buzzes` | Cambridge, "Present simple (I work)" |
| Ortografia — `-y` na 3ª pessoa | consoante + `y` → `-ies` (`hurry → hurries`); vogal + `y` → só `-s` (`pay → pays`) | Cambridge, "Present simple (I work)" |
| 3ª pessoa irregular | **4** verbos: `have → has`, `go → goes`, `do → does`, `be → is` | Cambridge, "Present simple (I work)" |
| Ordem das palavras — auxiliar | auxiliar **antes** do verbo principal, sempre | Cambridge, "Verbs: types" |
| Ordem das palavras — perfect continuous | `have`/`has`/`had` → `been` → `-ing form`, nessa ordem | Cambridge, "Present perfect continuous" e "Past perfect continuous" |
| Ordem das palavras — future perfect | `will`/`shall` → `have` → `-ed form` | Cambridge, "Future perfect simple" |
| Padrões de irregularidade | **4** grupos (formas iguais / past = participle / `-d`→`-t` / três formas distintas) | Cambridge, "Verbs: basic forms" |

## Frases prontas para o trabalho

1. **[standup]** `I finished the retry logic yesterday and I've already opened the PR.`
   → *Terminei a lógica de retry ontem e já abri o PR.* (past simple para o evento fechado + present perfect para o resultado que importa agora)

2. **[standup]** `CI is running the integration suite right now, so I'm blocked until it goes green.`
   → *O CI está rodando a suíte de integração agora, então estou bloqueado até ficar verde.*

3. **[standup]** `The staging pod has been restarting for about twenty minutes.`
   → *O pod de staging está reiniciando há uns vinte minutos.* (duração até agora → perfect continuous)

4. **[PR]** `This PR splits the payment handler into two modules and does not change any public behaviour.`
   → *Este PR divide o handler de pagamento em dois módulos e não altera nenhum comportamento público.*

5. **[PR]** `I've written unit tests for the happy path; the error cases are still missing.`
   → *Escrevi testes unitários para o caminho feliz; os casos de erro ainda faltam.* (`written`, não `wrote`, depois de `have`)

6. **[PR]** `The Docker image is built on CI and pushed to ECR by the release workflow.`
   → *A imagem Docker é construída no CI e enviada para o ECR pelo workflow de release.* (`be` + past participle = passiva)

7. **[code review]** `Does this branch handle a null customer_id, or do we assume it's always set?`
   → *Esse trecho trata um customer_id nulo ou a gente assume que ele sempre vem preenchido?* (auxiliar `do` na interrogativa; verbo principal na base form)

8. **[code review]** `I don't think we need a new table here — this belongs in the existing events schema.`
   → *Não acho que a gente precise de uma tabela nova aqui — isso pertence ao schema events existente.* (`belong` é stative: nunca `is belonging`)

9. **[code review]** `Small thing: this variable name means something different in the billing module.`
   → *Detalhe: esse nome de variável significa outra coisa no módulo de billing.* (`mean` é stative)

10. **[incidente]** `Error rate rose from 0.2% to 14% at 03:12 UTC; the p99 had already doubled before the deploy.`
    → *A taxa de erro subiu de 0,2% para 14% às 03:12 UTC; o p99 já havia dobrado antes do deploy.* (`rose`, não `raised`; past perfect para o anterior ao anterior)

11. **[incidente]** `We lost roughly 3,000 messages because the consumer had been failing silently since Friday.`
    → *Perdemos cerca de 3.000 mensagens porque o consumer estava falhando silenciosamente desde sexta.*

12. **[incidente / post-mortem]** `The root cause is known: the connection pool was never shut down on SIGTERM.`
    → *A causa raiz é conhecida: o pool de conexões nunca era encerrado no SIGTERM.* (`known` e `shut` como past participles)

13. **[docs]** `The scheduler runs every hour and writes its results to the job_runs table.`
    → *O scheduler roda a cada hora e escreve seus resultados na tabela job_runs.* (present simple = fato permanente do sistema)

14. **[docs]** `This endpoint throws a 409 when the resource already exists.`
    → *Este endpoint lança um 409 quando o recurso já existe.*

15. **[docs / RFC]** `Rate limiting depends on Redis; if Redis is unavailable, requests are allowed through.`
    → *O rate limiting depende do Redis; se o Redis estiver indisponível, as requisições passam.*

16. **[Slack]** `Heads-up: I'm deploying to prod in ten minutes. Ping me if that's a problem.`
    → *Aviso: vou fazer deploy em produção em dez minutos. Me chama se for problema.* (present continuous para arranjo já combinado)

17. **[Slack]** `I've been looking at this trace for an hour and I still don't see the leak.`
    → *Estou olhando esse trace há uma hora e ainda não vejo o leak.* (`see` no sentido de "perceber" → simple, nunca `am not seeing`)

18. **[entrevista técnica]** `At my last job I dealt mostly with event-driven services; I've also built a couple of GraphQL gateways.`
    → *No meu último trabalho eu lidava principalmente com serviços orientados a eventos; também construí alguns gateways GraphQL.*

## Pegadinhas

Erros típicos de quem fala português, com o par ERRADO / CERTO.

| # | ❌ Errado | ✅ Certo | Por quê |
|---|---|---|---|
| 1 | `I have wrote the migration.` | `I have **written** the migration.` | depois de `have` vai past participle, não past simple |
| 2 | `The image was build on CI.` | `The image was **built** on CI.` | `build` é irregular; `build` é base form, não participle |
| 3 | `He don't have a repro.` | `He **doesn't** have a repro.` | 3ª pessoa do singular leva `-s` no auxiliar `do` |
| 4 | `Does he deploys on Fridays?` | `Does he **deploy** on Fridays?` | depois de `do`/`does` vem base form; o `-s` já está no auxiliar |
| 5 | `I am knowing the root cause.` | `I **know** the root cause.` | `know` é stative — não entra em continuous |
| 6 | `Each chapter is containing three examples.` | `Each chapter **contains** three examples.` | `contain` é stative (exemplo do próprio Cambridge) |
| 7 | `The latency raised after the deploy.` | `The latency **rose** after the deploy.` | `rise` (sem objeto) vs. `raise` (com objeto) |
| 8 | `We loose messages under load.` | `We **lose** messages under load.` | `lose` é verbo; `loose` é adjetivo |
| 9 | `I don't know what happend in the meeting.` | `I don't know what **happened** in the meeting.` | o `e` do `-ed` é obrigatório; Cambridge cita esse erro nominalmente |
| 10 | `We are studing the memory profile.` | `We are **studying** the memory profile.` | `-y` **não** muda antes de `-ing` |
| 11 | `The consumer is stoping on timeout.` | `The consumer is **stopping** on timeout.` | vogal + consoante única com sílaba tônica → dobra |
| 12 | `The service is developping a memory leak.` | `The service is **developing** a memory leak.` | última sílaba átona → **não** dobra |
| 13 | `The queue has been drain for an hour.` | `The queue has been **draining** for an hour.` | `have + been + -ing`; `been` nunca é seguido de base form no perfect continuous |
| 14 | `Since Monday I fixed three bugs.` | `Since Monday I **have fixed** three bugs.` | período que chega até agora → present perfect, não past simple |
| 15 | `Yesterday I have deployed the hotfix.` | `Yesterday I **deployed** the hotfix.` | tempo passado específico → past simple, não present perfect |
| 16 | `Is the job runs every hour?` | `**Does** the job **run** every hour?` | não se mistura `be` com present simple; use `do` |
| 17 | `I'm agree with your review.` | `I **agree** with your review.` | `agree` é verbo, não adjetivo — não pede `be` |
| 18 | `The test is depend on network access.` | `The test **depends** on network access.` | `depends` é o verbo principal no present simple; não precisa de `be` |

## Checklist de domínio

Você domina este tópico quando responde tudo isso sem consultar nada:

- [ ] Nomeio as **5 formas** do verbo e digo qual auxiliar exige cada uma.
- [ ] Digo de cabeça as 5 formas de `write`, `build`, `run`, `get`, `read`, `rise`, `throw`, `split`.
- [ ] Explico por que `I have wrote` está errado usando o nome da forma.
- [ ] Listo os **3 auxiliares** e o que cada um constrói (continuous, passiva, perfect, interrogativa/negativa/ênfase).
- [ ] Explico a diferença entre `be` + `-ing` e `be` + past participle na mesma frase.
- [ ] Reproduzo a matriz **tempo × aspecto** com 12 células, usando um verbo qualquer.
- [ ] Digo, sem hesitar, que **não existe tempo futuro** em inglês e como o futuro é expresso.
- [ ] Aplico as 4 regras de ortografia (`-e` muda, consoante + `-y`, dobra de consoante com sílaba tônica, vogal + `l`) a um verbo novo.
- [ ] Digo quais são as 4 formas irregulares de 3ª pessoa (`has, goes, does, is`).
- [ ] Cito 6 stative verbs e justifico por que não aceitam `-ing`.
- [ ] Dou o par estado/ação de `see`, `have` e `be` com uma frase cada.
- [ ] Escolho entre `rose` e `raised`, e entre `lose` e `loose`, na primeira tentativa.
- [ ] Escrevo uma frase de standup em cada um dos 4 aspectos do presente.
