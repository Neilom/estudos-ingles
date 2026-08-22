---
topico: Present simple (presente simples)
peso: 10%
pre_requisitos:
  - 01 Fundamentos (formas verbais e aspecto)
tempo_estimado: 2h30
atualizado_em: 2026-08-01
---

# Present simple (presente simples)

## Por que isso importa

Documentação técnica em inglês é escrita quase inteiramente no present simple: `the API returns 429`, `this function mutates the input array`, `the worker retries three times`. Descrever o comportamento de um sistema é descrever um **fato permanente** — e fato permanente, em inglês, é present simple, não continuous. É também o tempo do README (`the CLI reads credentials from the environment`), do comentário de código, da resposta de entrevista técnica (`I work mainly with Go`) e das perguntas de Slack (`does anyone else see 502s on staging?`). Errar aqui — esquecer o `-s` de terceira pessoa ou escrever `is returning` onde cabe `returns` — é o erro que mais rápido marca um texto como escrito por não nativo.

## Conceitos-chave

### 1. Fatos e verdades gerais (general truths and facts)

**Definição.** Usa-se o present simple para falar de fatos gerais que são sempre verdadeiros e permanentes, e também de fatos que consideramos verdadeiros e permanentes no momento presente ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).

- Cambridge: *Ten times ten **makes** one hundred.* / *I really **love** my job.*
- Dev: *A `Set` **does not** **allow** duplicate keys.* / *TLS 1.3 **removes** support for renegotiation.*

**Quando usar.** Regra do domínio, propriedade da linguagem, contrato de API, invariante do sistema.

**Quando NÃO usar.** Quando o fato é temporário ou está mudando agora: aí é present continuous (*the cluster **is** currently **running** on three nodes* — situação temporária) ou past simple para o que já acabou.

### 2. Comportamento de sistema em documentação (o uso mais importante para dev)

**Definição.** É um caso particular de "fato permanente": o comportamento descrito é o contrato do sistema, válido sempre que a condição ocorrer.

- *The API **returns** `429 Too Many Requests` when the rate limit **is exceeded**.*
- *This function **mutates** the input array.*
- *The response body **contains** a `next_cursor` field.*
- *`--dry-run` **does not** **write** anything to disk.*

Note que verbos como `contain`, `consist`, `last` são justamente verbos que normalmente **não** aparecem no continuous ([Cambridge, present simple or present continuous?](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-or-present-continuous)): *Each chapter **contains** authentic reading texts* — **Not:** *Each chapter is containing…*

**Quando usar.** Docs de API, docstring, comentário de código, RFC, ADR, mensagem de erro, changelog descrevendo o novo comportamento.

**Quando NÃO usar.** Para relatar o que está acontecendo agora num incidente em curso e que é anormal — aí o continuous marca a anomalia temporária: *the checkout service **is returning** 500s right now* (agora, temporário) vs. *the endpoint **returns** 500 when the payload is malformed* (contrato documentado).

### 3. Rotinas e eventos habituais (regular and habitual events)

**Definição.** Eventos regulares ou habituais, frequentemente com advérbios de frequência ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)).

- Cambridge: *We always **have** a holiday in the summer. We never **work** in August.*
- Dev: *I usually **review** PRs right after standup.* / *The nightly job **runs** at 02:00 UTC.*

**Quando usar.** Standup, descrição de processo do time, cron/agendamento, hábito pessoal em entrevista.

**Quando NÃO usar.** Para o que está em progresso hoje/nesta sprint: *I**'m working** on the retry logic this week* (present continuous, temporário).

### 4. Terceira pessoa do singular com `-s`

**Definição.** Usa-se a forma base do verbo (base form) e acrescenta-se `-s` para a terceira pessoa do singular ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work); [British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple)).

- *I **work** in London.* → *She **works** in London.* (British Council)
- Dev: *The client **retries**. The workers **retry**.* (`workers` é plural → sem `-s`)

**Quando usar.** Sempre que o sujeito for `he / she / it` ou um substantivo singular (`the API`, `this function`, `the pipeline`, `each request`).

**Quando NÃO usar.** Depois de `do/does` e de modais: o `-s` migra para o auxiliar e o verbo principal volta à forma base — *it **doesn't** **return** 429* (nunca *doesn't returns*), *it **can** **return** 429*.

### 5. Negativa e interrogativa com `do` / `does`

**Definição.** `do`/`does` são o auxiliar que forma negativa e pergunta no present simple: `does` para `she/he/it`, `do` para os demais ([British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple)).

- *John **doesn't live** in Manchester.* / ***Does** Jack **play** football?* (British Council)
- Dev: *The flag **doesn't affect** the read path.* / ***Does** the endpoint **accept** gzip?*

**Quando usar.** Toda negativa e toda pergunta com verbo comum.

**Quando NÃO usar.** (a) Com `be`: *the build **isn't** green*, ***Is** the build green?* — sem `do`. (b) Com modais: *it **can't** fail*. (c) Em perguntas em que `who`/`what` é o próprio sujeito: *Who **owns** the payments service?* — British Council: *Who **lives** in London?*, sem `do/does`.

### 6. Advérbios de frequência (adverbs of frequency)

**Definição.** Advérbios que dizem com que frequência algo acontece; a posição normal é a **mid position** (entre sujeito e verbo principal) ([Cambridge, adverbs: position](https://dictionary.cambridge.org/us/grammar/british-grammar/adverbs-and-adverb-phrases-position)).

- Cambridge: *I **usually** get up late on weekends.* / *We don't see them **very often**.*
- Dev: *The worker **always** logs the correlation id.* / *This test **rarely** fails locally.*

**Quando usar.** Para calibrar afirmação em docs e code review sem exagerar (`this endpoint sometimes times out` é mais honesto que `this endpoint times out`).

**Quando NÃO usar.** Em posição inicial com `always`, `ever`, `never`: Cambridge marca *Never I could swim fast* como errado. Também não jogue o advérbio depois do verbo+objeto — Cambridge registra que advérbios de frequência normalmente **não** vão depois da locução verbal ([typical errors](https://dictionary.cambridge.org/grammar/british-grammar/adverbs-and-adverb-phrases-typical-errors)).

### 7. Imperativo (imperative clauses) e instruções

**Definição.** Cláusulas imperativas usam a forma base do verbo, normalmente sem sujeito, para dizer a alguém para fazer algo — inclusive **instruções** ([Cambridge, imperative clauses](https://dictionary.cambridge.org/grammar/british-grammar/imperative-clauses-be-quiet)). Cambridge observa que, ao dar instruções, o imperativo **não** soa direto demais ([commands and instructions](https://dictionary.cambridge.org/grammar/british-grammar/commands-and-instructions)).

- Cambridge: ***Stop** talking and **open** your books.* / ***Don't be** late.*
- Dev (README): ***Clone** the repo, **run** `make setup` and **copy** `.env.example` to `.env`. **Don't commit** your `.env`.*

**Quando usar.** README, docs de setup, runbook, passo a passo de troubleshooting, mensagem de erro acionável.

**Quando NÃO usar.** Ao pedir algo a uma pessoa em Slack ou code review: o imperativo puro soa muito direto. Cambridge recomenda amortecer com `please` / `just` / `if you wouldn't mind`, ou usar pergunta: *Could you rebase this on `main`?* em vez de *Rebase this*.

### 8. Sequência de passos (stories, commentaries, demonstrations)

**Definição.** O present simple descreve uma série de ações, uma depois da outra — típico de resumos, narrativas e comentários esportivos ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)); e em demonstrações/instruções também se usa o present simple ([commands and instructions](https://dictionary.cambridge.org/grammar/british-grammar/commands-and-instructions)).

- Cambridge (comentário): *Habsi **takes** the free kick, Caicedo **shoots** and **volleys**. O'Brien **blocks**.*
- Dev: ***First** the client **sends** a request to the gateway, **then** the worker **picks up** the job from the queue **and** **writes** the result to S3.*

**Quando usar.** Explicar um fluxo/arquitetura, descrever o caminho de uma requisição, resumir o passo a passo de um bug em post-mortem, narrar durante pair programming.

**Quando NÃO usar.** Para narrar o que aconteceu num incidente já encerrado: post-mortem descreve os fatos passados em past simple (*the deploy **removed** the index*), e reserva o present simple para o comportamento atual do sistema (*the query **falls back** to a full scan*).

### 9. Horários e planos fixos (timetables)

**Definição.** Present simple para eventos que fazem parte de um plano ou de uma agenda futura ([Cambridge](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)); British Council: algo **fixo** no futuro.

- Cambridge: *The lesson **starts** at 9.30 tomorrow.*
- Dev: *The freeze **starts** on Friday at noon.* / *The release **goes out** Thursday.*

**Quando usar.** Janela de deploy, code freeze, horário de reunião, data de sunset de API.

**Quando NÃO usar.** Para intenção, previsão ou decisão sua — aí é `will` / `going to` / present continuous (tópicos 09 e 03).

## Comparações que confundem

| Par | Present simple | O outro | Como decidir |
|---|---|---|---|
| **present simple × present continuous** | Fato permanente / contrato / rotina: *She **lives** with her parents.* (Cambridge) · *The API **returns** 429 when the limit is exceeded.* | Temporário ou em progresso agora: *She**'s living** with her parents.* (Cambridge) · *The API **is returning** 429 for every request right now.* | Pergunte: "isso é o jeito que o sistema **é**, ou o que está acontecendo **hoje**?" Cambridge: simple = permanente/geral; continuous = temporário, esperamos que mude. |
| **present simple × continuous com verbos de estado** | *The response **contains** a cursor.* / *I **know** the root cause.* / *I **agree**.* | ❌ *is containing*, ❌ *am knowing*, ❌ *am agreeing* | `know, suppose, think, understand, like, hate, smell, taste, consist, contain, last, promise, swear` normalmente não vão para o continuous (Cambridge). |
| **`do/does` auxiliar × `do` verbo principal** | Auxiliar: *It **doesn't** **run** on Windows.* | Verbo pleno: *It **does** the retry internally.* / Os dois juntos: *It **doesn't** **do** any validation.* | Se há outro verbo depois, `do/does` é só auxiliar e o outro fica na forma base. |
| **pergunta com `do/does` × pergunta em que `who` é sujeito** | *Where **does** the config **live**?* | *Who **owns** this service?* (sem `does`) | Se `who/what` é o próprio sujeito, não use `do/does` (British Council). |
| **imperativo × present simple na 2ª pessoa** | Instrução em docs: ***Run** `make setup`.* | Descrição do procedimento: *You **run** `make setup` first, then you **start** the server.* | Imperativo = passo numerado do README; present simple com `you` = narrar/demonstrar o fluxo (Cambridge). |
| **present simple futuro (timetable) × `will`** | *The freeze **starts** on Friday.* | *The freeze **will start** on Friday.* | Cambridge diz que os dois cabem em frases de agenda, sem mudança de sentido; present simple soa mais "já está no calendário". |
| **present simple × present perfect** | Estado atual: *This flag **is** deprecated.* | Ligação com o passado: *We **have deprecated** this flag.* | Ver tópico 06. |

## Números e limites

### Ortografia do `-s` de terceira pessoa

Fonte de todas as linhas abaixo, salvo indicação: [Cambridge — Present simple (I work), seção "Present simple: spelling"](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work).

| Regra | Exemplos Cambridge | Exemplos dev |
|---|---|---|
| Maioria dos verbos: `+ -s` | come → come**s**, order → order**s**, record → record**s**, move → move**s** | return**s**, log**s**, emit**s**, parse**s**, cache**s** (de `cache`), commit**s** |
| Termina em `-ch, -ss, -sh, -x, -zz`: `+ -es` | watch → watch**es**, miss → miss**es**, wash → wash**es**, mix → mix**es**, buzz → buzz**es** | fetch**es**, dispatch**es**, patch**es**, match**es**, pass**es**, process**es**, push**es**, hash**es**, crash**es**, fix**es** |
| Consoante + `-y`: `y` → `i` + `-es` | hurry → hurr**ies**, study → stud**ies**, reply → repl**ies** | retr**ies**, tr**ies**, quer**ies**, appl**ies**, verif**ies**, cop**ies**, prox**ies**, notif**ies** |
| Vogal + `-y`: só `+ -s` | pay → pay**s**, enjoy → enjoy**s** | deploy**s**, destroy**s** |
| Irregulares | have → **has**, go → **goes**, do → **does**, be → **is** | *the client **has** a timeout*, *the job **goes** to the DLQ*, *it **does** nothing*, *the build **is** green* |
| Termina em `-s` ou `-z`: dobra e `+ -es` (verbos pouco comuns) | quiz → qui**zzes** | (raro em dev) |

- ⚠️ verificar: a página do Cambridge **não** enuncia uma regra geral "verbo terminado em `-o` recebe `-es`" — ela trata `go` e `do` como **irregulares**. O comportamento `-o → -es` está atestado em verbete de dicionário: `echo`, verbo, *present tense* **echoes** ([Cambridge Dictionary, "echo"](https://dictionary.cambridge.org/dictionary/english/echo)). Na prática, escreva `goes`, `does`, `echoes`, `undoes` — mas saiba que a base é o verbete, não a regra de ortografia da gramática.

### Advérbios de frequência e posição

Advérbios de frequência atestados nas fontes: **always, usually, often, sometimes, never, ever, rarely, hardly ever, seldom, scarcely, occasionally**.

- `always, often, usually, sometimes, never` são citados nominalmente como advérbios de frequência usados com o present simple ([Cambridge, present simple](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work)); `sometimes, always, never` idem no [British Council](https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/present-simple).
- `hardly ever, rarely, scarcely, seldom` são advérbios de frequência com sentido negativo, usados **sem** `not`; `rarely, scarcely, seldom` são mais comuns na escrita do que na fala ([Cambridge](https://dictionary.cambridge.org/us/grammar/british-grammar/hardly-ever-rarely-scarcely-seldom)).
- `occasionally` aparece como exemplo de advérbio de frequência em posição média ([Cambridge, adverbs: position](https://dictionary.cambridge.org/us/grammar/british-grammar/adverbs-and-adverb-phrases-position)).
- ⚠️ verificar: as fontes consultadas **não** publicam uma lista exaustiva e fechada nem uma escala de porcentagens (`always = 100%`, `usually = 80%` etc.). Essa escala é convenção de livro didático, não regra de fonte oficial — não a cite como número.

Posição, conforme [Cambridge, adverbs and adverb phrases: position](https://dictionary.cambridge.org/us/grammar/british-grammar/adverbs-and-adverb-phrases-position):

| Situação | Regra | Exemplo dev |
|---|---|---|
| Verbo simples | mid position: entre sujeito e verbo principal | *The worker **always** logs the trace id.* |
| Com auxiliar ou modal | depois do primeiro auxiliar / do modal | *The job has **occasionally** timed out.* · *It can **never** run twice.* · *It **doesn't** **always** retry.* |
| Verbo principal `be` | depois do `be` | *The pipeline **is** **usually** green by noon.* |
| Perguntas | mid position = entre sujeito e verbo principal | *Do you **ever** run the suite locally?* |
| Posição inicial | possível para `sometimes`, `often`; **`always`, `ever`, `never` normalmente não** vão em posição inicial | *Sometimes the cache returns stale data.* · **Not:** *Never I could swim fast.* (Cambridge) |
| Posição final | possível para alguns (`very often`, `a lot`) | *We don't see this error **very often**.* |
| `rarely / seldom / hardly ever / scarcely` em estilo formal | posição inicial **com inversão**; se não há auxiliar nem modal, usa-se `do/does/did` | *Rarely **are** things as bad as you think.* (Cambridge) → dev: *Rarely **does** a retry fix a schema error.* |

### Formas de `do` / `does` / `don't` / `doesn't`

Quadro conforme [Cambridge, present simple: form](https://dictionary.cambridge.org/grammar/british-grammar/present-simple-i-work):

| Forma | `I, you, we, they` | `she, he, it` |
|---|---|---|
| Afirmativa | work | work**s** |
| Negativa (plena) | **do not** work | **does not** work |
| Negativa (contraída) | **don't** work | **doesn't** work |
| Pergunta afirmativa | **Do** … work? | **Does** … work? |
| Pergunta negativa (plena) | **Do** … **not** work? | **Does** … **not** work? |
| Pergunta negativa (contraída) | **Don't** … work? | **Doesn't** … work? |

Consequência prática: depois de `do/does/don't/doesn't` o verbo principal fica **sempre** na forma base — `doesn't return`, nunca `doesn't returns`.

## Frases prontas para o trabalho

| # | Contexto | Inglês | Português |
|---|---|---|---|
| 1 | docs | *The API **returns** `429 Too Many Requests` when the rate limit is exceeded.* | A API retorna `429 Too Many Requests` quando o limite de requisições é excedido. |
| 2 | comentário de código | *This function **mutates** the input array, so **pass** a copy if you need the original.* | Esta função altera o array de entrada, então passe uma cópia se você precisar do original. |
| 3 | docs | *The response body **contains** a `next_cursor` field when there **are** more pages.* | O corpo da resposta contém um campo `next_cursor` quando há mais páginas. |
| 4 | docs | *`--dry-run` **does not** **write** anything to disk.* | `--dry-run` não escreve nada em disco. |
| 5 | docs / arquitetura | *First the client **sends** the request to the gateway, then the worker **picks up** the job from the queue and **writes** the result to S3.* | Primeiro o cliente envia a requisição para o gateway, depois o worker pega o job da fila e escreve o resultado no S3. |
| 6 | README / setup | ***Clone** the repo, **run** `make setup`, and **copy** `.env.example` to `.env`. **Don't commit** your `.env`.* | Clone o repositório, rode `make setup` e copie `.env.example` para `.env`. Não commite seu `.env`. |
| 7 | code review | *This method **does** two things at once — I **suggest** splitting it.* | Este método faz duas coisas ao mesmo tempo — sugiro separá-lo. |
| 8 | code review | *The test **doesn't** **cover** the timeout path.* | O teste não cobre o caminho de timeout. |
| 9 | code review | *Nit: this value **never** **changes**, so it **belongs** in a constant.* | Detalhe: esse valor nunca muda, então ele deveria ser uma constante. |
| 10 | PR (descrição) | *This PR **adds** an exponential backoff and **removes** the manual cache invalidation.* | Este PR adiciona um backoff exponencial e remove a invalidação manual de cache. |
| 11 | changelog | *The CLI now **reads** credentials from the environment instead of `~/.config`.* | A CLI agora lê as credenciais do ambiente em vez de `~/.config`. |
| 12 | bug report (comportamento reproduzível) | *Checkout **returns** 500 for every request to `/v1/orders`; the read path **is** unaffected.* | O checkout retorna 500 para toda requisição em `/v1/orders`; o caminho de leitura não é afetado. |
| 13 | post-mortem | *Under load, the connection pool **saturates** and every new request **waits** for a free connection.* | Sob carga, o pool de conexões satura e cada nova requisição espera por uma conexão livre. |
| 14 | standup | *I **usually** **review** PRs right after standup, so **ping** me if yours **is** urgent.* | Eu geralmente reviso PRs logo depois da daily, então me chame se o seu for urgente. |
| 15 | standup | *It **depends** on the schema change, so I **don't** **start** until that PR **is** merged.* | Depende da mudança de schema, então eu não começo até aquele PR ser mergeado. |
| 16 | Slack | ***Does** anyone else **see** 502s on staging?* | Mais alguém está vendo 502 no staging? |
| 17 | Slack | ***Do** you **know** who **owns** the payments service?* | Você sabe quem é o dono do serviço de pagamentos? |
| 18 | entrevista técnica | *I **work** mainly with TypeScript and Go, and I **often** **pair** with the platform team.* | Trabalho principalmente com TypeScript e Go, e faço pair com o time de plataforma com frequência. |
| 19 | agenda / Slack | *The code freeze **starts** on Friday at noon and the release **goes out** on Tuesday.* | O code freeze começa sexta ao meio-dia e a release sai na terça. |
| 20 | pair programming | *So what **happens** here is: the middleware **validates** the token, and then it **attaches** the user to the request.* | Então o que acontece aqui é: o middleware valida o token e depois anexa o usuário à requisição. |

## Pegadinhas

| # | ❌ Errado | ✅ Certo | Por quê |
|---|---|---|---|
| 1 | *The API ~~return~~ 429.* | *The API **returns** 429.* | Sujeito singular de terceira pessoa exige `-s`. Erro nº 1 de falante de português. |
| 2 | *He ~~don't~~ have access.* | *He **doesn't** have access.* | `does not / doesn't` para `she/he/it` (British Council). |
| 3 | *It ~~doesn't returns~~ null.* | *It **doesn't** **return** null.* | Depois de `do/does` o verbo principal volta à forma base. |
| 4 | *~~Does the cron job runs~~ every hour?* | ***Does** the cron job **run** every hour?* | Mesma regra na interrogativa. |
| 5 | *~~I works~~ on the billing team.* | *I **work** on the billing team.* | `-s` só na terceira pessoa do singular. |
| 6 | *The array ~~is containing~~ three items.* | *The array **contains** three items.* | `contain` é verbo de estado: Cambridge marca *Each chapter is containing…* como errado. |
| 7 | *~~I am agree~~ with you.* | *I **agree** with you.* | `agree` é speech act verb, usado no present simple (Cambridge). Não existe `am agree`. |
| 8 | *~~I'm knowing~~ the root cause now.* | *I **know** the root cause now.* | `know` normalmente não vai para o continuous. |
| 9 | *This endpoint ~~is returning~~ a paginated list.* (em docs) | *This endpoint **returns** a paginated list.* | Contrato documentado é fato permanente. O continuous aqui sugere "está fazendo isso agora, e vai mudar". |
| 10 | *~~Always the worker retries~~ failed jobs.* | *The worker **always** **retries** failed jobs.* | Advérbio de frequência em mid position; `always/ever/never` normalmente não abrem a frase (Cambridge). |
| 11 | *It ~~always doesn't~~ retry on 5xx.* | *It **doesn't always** retry on 5xx.* | Advérbio vem **depois** do primeiro auxiliar. |
| 12 | *~~Who does own~~ this service?* | *Who **owns** this service?* | Quando `who` é o sujeito, não se usa `do/does` (British Council). |
| 13 | *It ~~depend~~ on the cache TTL.* | *It **depends** on the cache TTL.* | `it` = terceira pessoa do singular. |
| 14 | *The workers ~~retries~~ three times.* | *The workers **retry** three times.* | Hipercorreção: sujeito plural não leva `-s`. |
| 15 | *It ~~don't~~ works on Windows.* | *It **doesn't** **work** on Windows.* | Dois erros de uma vez: auxiliar errado + `-s` no verbo principal. |
| 16 | *README: ~~Please to run~~ the migration.* | ***Run** the migration.* / ***Please run** the migration.* | Imperativo usa a forma base, sem `to` (Cambridge, imperative clauses). |
| 17 | *Slack, para uma pessoa: **Rebase this branch.*** | *Could you rebase this branch, please?* | Não é erro de gramática, é de registro: Cambridge alerta que o imperativo é muito direto para pedidos. |
| 18 | *The retry ~~happen~~ after 200 ms.* | *The retry **happens** after 200 ms.* | `-s` também depois de sujeitos "técnicos" longos (*the retry with jitter **happens**…*). |

## Checklist de domínio

- [ ] Sei conjugar qualquer verbo no present simple nas três formas: afirmativa, negativa (`don't`/`doesn't`) e interrogativa (`Do`/`Does`).
- [ ] Escrevo sem hesitar `fetches`, `passes`, `pushes`, `fixes`, `retries`, `queries`, `deploys`, `has`, `goes`, `does`.
- [ ] Sei explicar por que `doesn't returns` está errado.
- [ ] Sei quando **não** usar `do/does` numa pergunta (`be`, modais, `who` como sujeito).
- [ ] Descrevo o comportamento de um sistema em docs usando present simple, e reservo o continuous para o que é anormal e temporário.
- [ ] Sei listar os verbos de estado mais comuns que não vão para o continuous (`know, think, understand, like, hate, contain, consist, last, promise, swear`).
- [ ] Coloco `always / usually / often / sometimes / never / rarely` na posição correta com verbo simples, com auxiliar, com `be` e em pergunta.
- [ ] Sei que `always`, `ever` e `never` normalmente não abrem a frase.
- [ ] Escrevo um passo a passo de README no imperativo, e sei amortecer o imperativo em Slack/code review.
- [ ] Narro um fluxo de sistema em present simple com `first… then… and then…`.
- [ ] Uso present simple para agenda fixa (`the freeze starts on Friday`) sem confundir com `will`.
