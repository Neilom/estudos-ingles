---
topico: "Present continuous (presente contínuo / progressivo)"
peso: "10%"
pre_requisitos:
  - "01-fundamentos"
  - "02-present-simple"
tempo_estimado: "2h30"
atualizado_em: 2026-08-01
---

# Present continuous — o tempo do standup

## Por que isso importa

Se você participa de uma daily em inglês, 80% do que você fala sobre você mesmo cai aqui: o que está em andamento agora, o que está travado, o que você vai pegar hoje. `I'm working on the auth refactor` e `I'm still waiting on the review` são as duas frases mais repetidas de um standup. No Slack, é o tempo do "estou olhando isso agora" (`I'm looking into it`) e do alarme de incidente (`latency is increasing`, `the queue is growing`). E é também como se anuncia combinado já fechado: `we're deploying tomorrow at 10`. Errar aqui não deixa você incompreensível — deixa você soando como quem descreve o sistema quando queria descrever a si mesmo, e vice-versa.

## Conceitos-chave

### 1. Forma: `am / is / are` + `-ing`

**Definição.** Auxiliar `be` conjugado no presente + a forma `-ing` do verbo principal (`-ing form`). Fonte: Cambridge, *Present continuous (I am working)* — "We use *am, are, is* + the *-ing* form of the verb."

**Quando usar.** Sempre que a frase estiver no present continuous. O auxiliar é obrigatório e é ele que carrega pessoa, número, negativa e pergunta.

**Quando NÃO usar.** Nunca solte o `-ing` sem auxiliar. `I working on it` não é inglês; é `I'm working on it`. Também não conjugue o verbo principal: nunca `he is workings`.

### 2. Ação em progresso no momento da fala

**Definição.** Evento que está acontecendo no instante em que você fala. Cambridge chama de *events at the time of speaking*: "events which are in progress at the moment of speaking".

**Quando usar.** Standup e Slack em tempo real: `I'm running the migration right now`, `The build is failing on main`, `I'm looking into it`.

**Quando NÃO usar.** Para fato permanente do sistema ou rotina. O serviço *runs* on port 8080 (característica fixa); ele *is running* quando você quer dizer que o processo está de pé neste momento. Confundir os dois muda o sentido técnico.

### 3. Situação temporária ao redor de agora (o "this sprint")

**Definição.** Estado ou trabalho verdadeiro no período atual, mesmo que você não esteja executando naquele segundo. Cambridge: *temporary states* — "temporary states which are true around the moment of speaking".

**Quando usar.** `This sprint I'm focusing on tech debt.` `I'm covering on-call this week.` `She's leading the migration at the moment.` Marcadores típicos: *at the moment*, *this week*, *this sprint*, *these days*, *currently*.

**Quando NÃO usar.** Se a situação é a sua função permanente. `I'm a backend developer` / `I work on the payments team` (present simple) — não `I'm working as a backend developer` a não ser que seja arranjo temporário mesmo.

### 4. Evento repetido, mas temporário

**Definição.** Ação que se repete no período atual e que você entende como passageira. Cambridge: *repeated temporary events* — "actions which are repeated or regular, but which we believe to be temporary".

**Quando usar.** `I'm reviewing a lot of PRs these days — Ana is out.` `We're deploying twice a day while we stabilize the release.`

**Quando NÃO usar.** Para a rotina estável do time: `We deploy every Tuesday` (present simple), porque essa é a regra da casa, não uma fase.

### 5. Mudança e tendência em progresso

**Definição.** Processo gradual de aumento, queda ou melhora. Cambridge: *change* — "to talk about a gradual change" (`the economic situation is improving`).

**Quando usar.** É o tempo dos gráficos e dos post-mortems: `Latency is increasing on the checkout endpoint.` `The queue is growing.` `Error rate is dropping since the rollback.` `Memory usage is climbing steadily.`

**Quando NÃO usar.** Para o valor estável, sem movimento: `p99 latency is 180 ms` / `the queue holds ~2k messages` (estado, não tendência).

### 6. `always`, `constantly`, `forever` + continuous (reclamação)

**Definição.** Com adverbios de frequência indefinida, o continuous descreve evento regular, não planejado e geralmente indesejado. Cambridge: *regular unplanned events* — "events which are regular but not planned, and often not wanted".

**Quando usar.** Carga emocional: `CI is always failing on Fridays.` `This flaky test is constantly breaking the pipeline.`

**Quando NÃO usar.** Para relato neutro de frequência. Um dado de monitoramento é present simple: `The job always fails when the payload is empty.` Usar continuous aqui soa como desabafo, não como descrição.

### 7. Arranjos e planos já combinados (valor futuro)

**Definição.** Present continuous aponta para o futuro quando a decisão já foi tomada e há combinado/agenda. Cambridge, *Future: present continuous to talk about the future*: "It shows that we have already decided something and usually that we have already made a plan or arrangements."

**Quando usar.** `We're deploying tomorrow at 10.` `I'm pairing with Ana this afternoon.` `We're cutting the release branch on Thursday.` `I'm interviewing a candidate at 3.`

**Quando NÃO usar.** Para previsão. Cambridge é explícito: "We don't use the present continuous when we predict something. Instead, we use *going to* or *will*." Logo: `The queue is going to overflow if we don't scale` — não `The queue is overflowing tomorrow` (a menos que já esteja transbordando agora). Aprofundamento de futuro fica no tópico 09.

### 8. Verbos de estado (*stative verbs*) ficam fora do continuous

**Definição.** Verbos que descrevem estado, não ação, normalmente aparecem no present simple. Oxford (*Grammar Point: want / like / love / hate / think*): "These verbs belong to a group known as stative verbs because they describe a state rather than an action... Stative verbs are not usually used in the progressive tenses."

**Quando usar o simple.** Opinião, conhecimento e concordância em review: `I understand the trade-off.` `I know why it's failing.` `This module contains the retry logic.`

**Quando NÃO forçar continuous.** `I'm knowing` é erro (Cambridge: "Not: *He's knowing a bit about cars*"). Lista fechada em [Números e limites](#números-e-limites).

### 9. `be being` — comportamento agora, não característica

**Definição.** O próprio `be` entra no continuous para falar de comportamento momentâneo. Cambridge: "We use *be* in the present continuous to talk about current actions or behaviour rather than about a quality or characteristic."

**Quando usar.** `The API is being slow today.` (hoje está lenta) — comportamento agora.

**Quando NÃO usar.** Para característica: `The API is slow` (é lenta, sempre foi). `He's being difficult in this review` (está difícil agora) ≠ `He's difficult` (é uma pessoa difícil).

## Comparações que confundem

| Par | Present simple | Present continuous | Fonte |
|---|---|---|---|
| **Permanente x temporário** (obrigatório) | `She works on the platform team.` (função fixa) | `She's working on the platform team this quarter.` (arranjo passageiro) | Cambridge, *Present simple or present continuous?* |
| **Fato geral x acontecendo agora** | `The worker retries failed jobs.` (comportamento do código) | `The worker is retrying the failed jobs.` (está fazendo isso neste momento) | Cambridge, *Present simple or present continuous?* |
| **Característica x ação de agora** | `The API is slow.` (é lenta) | `The API is being slow today.` (está lenta hoje) | Cambridge, *Present simple or present continuous?* |
| **Rotina do time x fase atual** | `We deploy every Tuesday.` | `We're deploying twice a day this week.` | Cambridge, *repeated temporary events* |
| **Valor estável x tendência** | `p99 is 180 ms.` | `p99 is increasing.` | Cambridge, *change* |
| **Arranjo combinado x previsão** | — | `We're deploying tomorrow at 10.` (combinado) | Cambridge, *Future: present continuous…* |
| | `It's going to break under that load.` (previsão → `going to`/`will`, não continuous) | ❌ `It's breaking tomorrow.` | Cambridge, *Warning* na mesma página |
| **Verbo de estado x verbo de ação** | `I know the cause.` / `I understand.` | `I'm debugging it.` | Cambridge, *Verbs not often used in the present continuous* |
| **Agora x desde quando** (fora do escopo aqui) | `I'm waiting on the review.` (agora) | `I've been waiting on the review since Monday.` (present perfect continuous, para o que começou no passado e continua) → tópico do perfect | Cambridge, *Present perfect simple or present perfect continuous?* |

## Números e limites

### Formas de `be` e contrações

Cambridge (*Present continuous: form*) registra que "We use the short form more often than the full form, especially when speaking".

| | Forma plena | Forma curta |
|---|---|---|
| **+** `I` | `I am working` | `I'm working` |
| **+** `you / we / they` | `you are working` | `you're working` |
| **+** `he / she / it` | `she is working` | `she's working` |
| **−** `I` | `I am not working` | `I'm not working` |
| **−** `you / we / they` | `you are not working` | `you're not` **ou** `you aren't working` |
| **−** `he / she / it` | `she is not working` | `she's not` **ou** `she isn't working` |
| **?** | `Am I / Are you / Is she working?` | (sem contração no início) |
| **? −** | `Am I not working?` / `Is she not working?` | `Aren't I working?` / `Isn't she working?` |

Duas coisas fixas dessa tabela (Cambridge): (a) na 1ª pessoa a negativa curta é só `I'm not` — não existe `amn't` nessa tabela; (b) a pergunta se faz **invertendo** auxiliar e sujeito, e a curta negativa de `Am I not…?` é `Aren't I…?`.

### Regras de ortografia do `-ing`

Todas as regras e os exemplos-âncora abaixo vêm de Cambridge, *Present continuous: -ing form spelling*, complementadas por Cambridge, *Spelling: Common verb ending mistakes*, e por formas atestadas nos verbetes do Oxford Learner's Dictionaries.

| Regra | Exemplos da fonte | Aplicação em vocabulário de dev |
|---|---|---|
| **1.** Padrão: só acrescenta `-ing` | `eat → eating`, `order → ordering`, `fix → fixing`, `play → playing`, `do → doing`, `go → going`, `be → being` (Cambridge) | `deploy → deploying` (Oxford), `test → testing`, `build → building`, `review → reviewing` |
| **2.** Verbo termina em `-e` mudo: tira o `-e` e acrescenta `-ing` | `move → moving`, `face → facing`, `come → coming` (Cambridge); `have → having`, `give → giving`, `arrive → arriving`, `close → closing` (Cambridge, *Common verb ending mistakes*) | `merge → merging`, `release → releasing`, `migrate → migrating` (todos atestados no Oxford), `write → writing`, `make → making` |
| **3.** Vogal + **uma** consoante final **e última sílaba tônica**: dobra a consoante | `commit → committing`, `prefer → preferring`, `rub → rubbing` (Cambridge); `plan → planning`, `stop → stopping`, `occur → occurring`, `admit → admitting`, `permit → permitting` (Cambridge, *Common verb ending mistakes*) | `run → running`, `set → setting` (ambos atestados no Oxford); `debug → debugging`, `log → logging`, `ship → shipping` (formas atestadas nos verbetes do Cambridge Dictionary) |
| **4.** Mesma terminação, mas última sílaba **átona**: **não** dobra | `cover → covering`, `remember → remembering` (Cambridge); `develop → developing`, `happen → happening`, `open → opening` (Cambridge, *Common verb ending mistakes*) | `monitor → monitoring` (Oxford), `trigger → triggering` (Oxford), `refactor → refactoring` ⚠️ verificar — não encontrei verbete oficial para *refactor*; a forma segue a regra 4 por analogia com *monitor/refer→referring* (tônica não final) |
| **5.** Verbo termina em vogal + `l`: dobra o `l` | `travel → travelling`, `control → controlling` (Cambridge). Cambridge anota: "American English spelling is *traveling*"; Oxford registra `cancelling` (BrE) e `canceling` (US English) | `cancel → cancelling` / `canceling`, `roll back → rolling back` |
| **6.** Verbo termina em `-y`: o `y` **fica** | `cry → crying` (Cambridge), `study → studying`, `try → trying` (Cambridge, *Common verb ending mistakes*) | `deploy → deploying`, `retry → retrying`, `apply → applying`, `query → querying` |
| **7.** Verbo termina em `-ie`: vira `-ying` | Não há regra enunciada na página de Cambridge consultada, mas os verbetes do Oxford registram `lie → lying` e `die → dying` | `die → dying` (`the connection is dying`), `tie → tying` ⚠️ verificar — forma de *tie* não confirmada em verbete consultado |

### Lista fechada de verbos de estado (*stative verbs*)

Cambridge, *Present simple or present continuous?*, seção *Verbs not often used in the present continuous* — "Some verbs are normally used in the present simple and not in the present continuous":

| Grupo (rótulo de Cambridge) | Verbos |
|---|---|
| Mental process verbs | `know`, `suppose`, `think`, `understand` |
| Verbs expressing feelings | `admire`, `adore`, `detest`, `hate`, `like`, `respect` |
| Verbs describing the senses | `smell`, `taste` |
| Verbs describing permanent qualities | `consist`, `contain`, `last` |
| Speech act verbs | `promise`, `swear` |

Exemplos de erro da própria fonte: "Not: *He's knowing a bit about cars*", "Not: *Those batteries aren't lasting very long*", "Not: *Each chapter is containing…*", "Not: *I'm swearing I gave you back the keys*".

Reforço do Oxford Learner's Dictionaries (etiquetas no próprio verbete): `know` — "not used in the progressive tenses"; `believe` — "not used in the progressive tenses"; `mean` (sentidos *have as meaning* e *intend*) — "not used in the progressive tenses"; `want` e `understand` — "not usually used in the progressive tenses". Cambridge, *Present perfect simple or present perfect continuous?*, acrescenta ao grupo mental `like` e `believe` e ao grupo dos sentidos `hear`.

Duas ressalvas registradas nas fontes, não invente além delas:
1. **Uso informal existe.** Oxford: "it is becoming more common for some stative verbs to be used with progressive tenses... sometimes used in informal language to describe a state at a particular moment", com exemplos `Why are you wanting a new phone…?`, `I'm loving the weather today!`, e a nota de que `prefer`, `remember`, `taste` e `understand` também aparecem assim. Em documento de trabalho (RFC, post-mortem, descrição de PR), fique no simple.
2. **`have` é caso à parte.** Cambridge, *Have*: o continuous de `have` é normal para atividade em andamento (`She's having a bath right now`), plano futuro (`I'm having lunch with Miriam on Wednesday`) e evento contínuo/repetido (`He's having trouble with his car`). O que não vai para o continuous é `have` de posse.

## Frases prontas para o trabalho

| # | Contexto | Inglês | Português |
|---|---|---|---|
| 1 | Standup | **I'm working on** the auth refactor. | Estou trabalhando no refactor de autenticação. |
| 2 | Standup | **I'm still waiting on** the review — no rush, but it's blocking the deploy. | Ainda estou esperando o review — sem pressa, mas está travando o deploy. |
| 3 | Standup | **I'm finishing** the tests today, so the PR **should be** ready by EOD. | Estou terminando os testes hoje, então o PR deve estar pronto até o fim do dia. |
| 4 | Standup (blocker) | **I'm blocked**: **I'm waiting for** the staging credentials from infra. | Estou travado: estou esperando as credenciais de staging do time de infra. |
| 5 | Standup (período) | **This sprint I'm focusing on** tech debt, so I'm not picking up new features. | Nesta sprint estou focando em dívida técnica, então não estou pegando features novas. |
| 6 | Standup (negativa) | **I'm not touching** the payment module this week — Ana owns it right now. | Não estou mexendo no módulo de pagamentos esta semana — a Ana está cuidando dele agora. |
| 7 | Standup (arranjo) | **I'm pairing with** Ana this afternoon on the retry logic. | Vou fazer pair com a Ana hoje à tarde na lógica de retry. |
| 8 | Standup (arranjo) | **We're deploying** tomorrow at 10, so please **don't merge** anything after 9. | Vamos fazer deploy amanhã às 10, então por favor não faça merge de nada depois das 9. |
| 9 | Slack (resposta rápida) | **I'm looking into it** now — I'll post an update in ten minutes. | Estou olhando isso agora — mando uma atualização em dez minutos. |
| 10 | Slack (pergunta) | **Are you still working on** this branch, or can I rebase on top of it? | Você ainda está trabalhando nessa branch, ou eu posso rebasear em cima dela? |
| 11 | Slack (alerta) | Heads up: **latency is increasing** on the checkout endpoint. | Aviso: a latência está aumentando no endpoint de checkout. |
| 12 | Slack (incidente) | **The queue is growing** and consumers aren't keeping up — **we're rolling back**. | A fila está crescendo e os consumidores não estão dando conta — vamos fazer rollback. |
| 13 | Slack (status) | **I'm running** the migration on staging right now; production **is untouched**. | Estou rodando a migration em staging agora; produção está intacta. |
| 14 | Code review | **I'm leaving** a couple of comments on the PR — nothing blocking. | Estou deixando alguns comentários no PR — nada que bloqueie. |
| 15 | Pair programming | Hold on, **I'm sharing** my screen. | Espera, estou compartilhando minha tela. |
| 16 | Slack (reclamação, `always`) | CI **is always failing** on Fridays. | O CI está sempre quebrando nas sextas. |
| 17 | Entrevista técnica | Right now **I'm leading** the migration from REST to gRPC on two services. | Neste momento estou liderando a migração de REST para gRPC em dois serviços. |
| 18 | Post-mortem | Error rate **is dropping** steadily since the rollback at 14:20. | A taxa de erro está caindo de forma constante desde o rollback às 14:20. |

## Pegadinhas

| Erro típico de falante de português | ❌ ERRADO | ✅ CERTO | Por quê |
|---|---|---|---|
| Verbo de estado no continuous | `I'm knowing why it fails.` | `I know why it fails.` | `know` é mental process verb; Cambridge: "Not: *He's knowing a bit about cars*". |
| Concordar em review | `I'm agreeing with your suggestion.` | `I agree with your suggestion.` | Em review, a forma esperada é o present simple (opinião no momento da fala). ⚠️ verificar — `agree` **não** aparece na lista fechada de Cambridge nem tem etiqueta "not used in the progressive tenses" no verbete do Oxford consultado; trate como recomendação de registro, não como regra confirmada. |
| Compreensão | `Now I'm understanding the bug.` | `Now I understand the bug.` | Oxford marca `understand` como "not usually used in the progressive tenses". |
| Necessidade/desejo | `I'm wanting a second reviewer.` | `I want a second reviewer.` / `I'd like a second reviewer.` | Oxford marca `want` como "not usually used in the progressive tenses". |
| Conteúdo de módulo | `This file is containing the retry logic.` | `This file contains the retry logic.` | `contain` = permanent quality; Cambridge: "Not: *Each chapter is containing…*". |
| Comportamento fixo do sistema descrito como ação | `The service is running on port 8080.` (querendo dizer: é assim que ele é configurado) | `The service runs on port 8080.` | Fato permanente é present simple. `is running` só se você quer dizer "o processo está de pé agora". |
| Rotina do time no continuous | `We're deploying every Tuesday.` | `We deploy every Tuesday.` | Rotina estável é present simple; continuous implica fase temporária. |
| `-ing` sem auxiliar (calque do "estou fazendo") | `I working on the fix.` | `I'm working on the fix.` | Cambridge: a forma é `am/are/is` + `-ing`; o auxiliar não é opcional. |
| Pergunta sem inversão | `You are still reviewing my PR?` (em texto/registro neutro) | `Are you still reviewing my PR?` | Pergunta se faz invertendo auxiliar e sujeito (tabela de formas de Cambridge). |
| Previsão com continuous | `The disk is filling up tomorrow.` | `The disk is going to fill up tomorrow.` | Cambridge: "We don't use the present continuous when we predict something. Instead, we use *going to* or *will*." |
| "desde" com continuous | `I'm waiting for the review since Monday.` | `I've been waiting for the review since Monday.` | Para o que começou no passado e continua até agora, o inglês usa o present perfect continuous (Cambridge, *Present perfect simple or present perfect continuous?*). Detalhe no tópico do perfect. |
| Ortografia: dobra indevida / faltante | `I'm commiting the fix.` / `I'm makeing a note.` | `I'm committing the fix.` / `I'm making a note.` | Regras 3 e 2 de `-ing` (Cambridge). |
| Ortografia: `-y` virando `-i` | `I'm deploing to staging.` / `It's retriing three times.` | `I'm deploying to staging.` / `It's retrying three times.` | O `y` permanece antes de `-ing` (Cambridge: `cry → crying`, `try → trying`). |
| Característica vs. comportamento | `The API is being slow.` (querendo dizer: essa API é lenta) | `The API is slow.` | Cambridge: `be` no continuous = comportamento atual, não qualidade. |

## Checklist de domínio

- [ ] Sei montar as três formas (afirmativa, negativa, interrogativa) para `I`, `you/we/they` e `he/she/it` sem pensar.
- [ ] Sei que a negativa curta de 1ª pessoa é `I'm not` e que a interrogativa negativa curta de `Am I not…?` é `Aren't I…?`.
- [ ] Aplico as 6 regras de `-ing` de cabeça: padrão, `-e` mudo, dobra com sílaba tônica final, não-dobra com sílaba átona, vogal + `l`, `-y` que permanece.
- [ ] Digo `committing`, `making`, `deploying`, `running`, `merging`, `monitoring`, `logging` sem hesitar.
- [ ] Explico em uma frase a diferença entre `The worker retries failed jobs` e `The worker is retrying the failed jobs`.
- [ ] Dou meu update de standup em 30 segundos usando: em andamento agora, foco do período, blocker e arranjo já combinado.
- [ ] Descrevo uma tendência de métrica no continuous (`is increasing`, `is dropping`, `is growing`) e um valor estável no simple.
- [ ] Recito a lista fechada de stative verbs de Cambridge por grupo e sei o que cada grupo significa.
- [ ] Sei quando `be` entra no continuous (`is being slow`) e quando não (`is slow`).
- [ ] Sei que arranjo combinado usa present continuous, mas previsão usa `going to`/`will`.
- [ ] Corrijo na hora: `I'm knowing`, `I working on it`, `I'm waiting since Monday`, `We're deploying every Tuesday`.
