---
topico: "Voz passiva em todos os tempos verbais"
peso: 7
pre_requisitos:
  - "01 a 10 (todos os tempos verbais: present simple, present continuous, past simple, past continuous, present perfect, past perfect, futuros e modais)"
tempo_estimado: "3h30 (1h30 leitura + 1h exercícios + 1h aplicação em texto real de trabalho)"
atualizado_em: 2026-08-01
---

# 11 — Voz passiva (passive voice) em todos os tempos verbais

## Por que isso importa

Documentação de API, release notes, changelog, RFC e post-mortem são escritos majoritariamente na voz passiva
(passive voice) porque neles o interessante é **o que acontece com o dado ou com o sistema**, não quem
executou a ação: `The token is validated before the request is forwarded`. No post-mortem blameless
(sem culpados), a passiva é a ferramenta que permite descrever o erro sem apontar a pessoa:
`a misconfigured flag was pushed to production`. E no code review em inglês, `this should be extracted into a
helper` soa profissional, enquanto o mesmo comentário no ativo pode soar como acusação. Quem não domina a
passiva escreve doc que parece tradução literal de português e post-mortem que parece processo disciplinar.

## Conceitos-chave

### 1. Fórmula geral: `be + past participle`

**Definição.** A estrutura passiva mais comum é o verbo `be` conjugado no tempo desejado + o particípio
passado do verbo principal (o Cambridge chama esse particípio de **`-ed` form**; o British Council chama de
**past participle**). Fonte: Cambridge, *Passive: forms* — "The most common passive structure is be + -ed
form"; British Council — "Passive forms are made up of the verb *be* with a past participle".

```
Active : Five million people watch the show every week.
Passive: The show is watched by five million people every week.   (Cambridge)

Dev    : The worker persists the record to S3.        (active)
         The record is persisted to S3.                (passive)
```

**Quando usar.** Quem/o quê sofre a ação é o assunto do parágrafo: doc de API, descrição de contrato,
changelog, post-mortem, RFC.

**Quando NÃO usar.** Quando o agente é a informação nova e importante da frase, ou quando a frase precisa de
um responsável (ver seção `Pegadinhas` e o item 5 abaixo).

### 2. O tempo verbal fica no `be`, nunca no verbo principal

**Definição.** O verbo principal congela no particípio; toda a marcação de tempo e aspecto vai para o `be`
(`is / was / is being / has been / had been / will be / will have been / must be`). Cambridge: "We use passive
forms of tenses in the same way as we use their active equivalents."

**Quando usar.** Sempre. É a regra mecânica que resolve a tabela inteira.

**Quando NÃO usar.** Não existe exceção na formação — o que existe são combinações raras/evitadas
(`has been being`, ver `Números e limites`).

### 3. Passiva sem agente (passive without an agent)

**Definição.** A passiva permite omitir o agente quando ele é desconhecido, óbvio ou irrelevante. Cambridge,
*Passives with and without an agent*: "Passive structures without an agent are very common. We use these
structures when an agent is not important, or is unknown or obvious."

```
All applications must be received before 31 July.                 (Cambridge)
The data was analysed and the results have just been published.   (Cambridge)

Dev: The payload is validated against the JSON Schema before it is enqueued.
```

**Quando usar.** Documentação técnica e científica. Cambridge, *Passive: uses*: "We often use passives without
agents in academic and technical contexts when the process or actions are more significant than who or what
did them."

**Quando NÃO usar.** Quando o leitor precisa saber quem faz a ação para conseguir agir (runbook, atribuição
de tarefa, follow-up de post-mortem). `The migration will be run tonight` não diz quem roda; num action item
escreva `@ana will run the migration tonight`.

### 4. `by + agente` (e `with + instrumento`)

**Definição.** Quando o agente importa, ele entra numa preposicional com `by`. Cambridge: "We use the
preposition *by* to introduce the doer or the agent of the action. We use this structure when the agent is
important" — `Mr Ward has been arrested by the FBI.` Quando o elemento é **instrumento**, o Cambridge usa
`with`: "The door was smashed open **with** a hammer."

```
Dev: The signature is verified by the API gateway, not by the service itself.
Dev: Stale rows were removed with a one-off SQL script.   (instrumento)
```

**Quando usar.** O agente é contraste, novidade ou responsabilidade técnica (qual componente faz o quê).

**Quando NÃO usar.** Se você vai citar o agente e ele é o sujeito natural da frase, a ativa é mais curta e
mais clara: `The API gateway verifies the signature` > `The signature is verified by the API gateway`.
Nunca use `by` só para "completar" a frase — passiva com agente redundante (`The bug was fixed by us`) é ruído.

### 5. Quando NÃO usar a passiva

**Definição.** A passiva vira defeito quando (a) esconde responsabilidade que precisa estar explícita, ou
(b) deixa a frase ambígua sobre quem faz o quê.

| Situação | Passiva problemática | Melhor |
|---|---|---|
| Action item de post-mortem sem dono | `The alert routing will be reviewed.` | `@leo will review the alert routing by Friday.` |
| Doc de API onde importa quem chama | `The token must be refreshed.` (o cliente? o servidor?) | `The client must refresh the token every 30 minutes.` |
| Frase que apaga o erro de propósito | `Mistakes were made.` | `We shipped a config change without review.` |
| Ativa mais curta e igualmente neutra | `A retry is performed by the worker.` | `The worker retries the request.` |

**Quando usar (a alternativa ativa).** Runbooks, action items, instruções ao leitor (`Run the migration`,
`Call `/v2/orders` with an idempotency key`), e sempre que a passiva só estiver deixando a frase mais longa.

### 6. Get-passive (passiva com `get`) — registro informal

**Definição.** `get + past participle` funciona como passiva em fala e escrita informal. Cambridge, *Get
passive*: "We form the get passive with get + -ed form... We use the get passive especially in informal
speaking"; e "The get passive is commonly used in speaking of events that are negative or not desired"
(`Our car got stolen last night.`). Oxford Learner's Dictionaries registra a equivalência explicitamente:
"My car **got** (= was) stolen at the weekend."

```
Slack: The build got cancelled again. 🙃
Slack: My PR got merged before I could add the tests.
Doc  : The build was cancelled because the runner timed out.   (formal)
```

**Quando usar.** Slack, standup falado, comentário rápido de Slack/PR, eventos indesejados.

**Quando NÃO usar.** Post-mortem publicado, release notes, RFC, doc de API, e-mail para cliente — nesses use
`be + past participle`.

### 7. Nem todo verbo aceita passiva

**Definição.** Só verbos com objeto (transitive verbs) formam passiva. Cambridge: "We can't make passive forms
from verbs which do not have objects (intransitive verbs): *The parcel arrived in the post this morning.*
Not: *The parcel was arrived…*"; também não se usa passiva com verbos de estado (`Not: Lunch was being had.`)
nem com verbos de ligação (`be, become, seem`).

**Quando usar (a ativa obrigatoriamente).** `The request failed`, `The pod crashed`, `The job exists`,
`Latency increased`, `The service became unavailable` — nunca `was failed`, `was crashed`, `was existed`.

**Quando NÃO usar.** Cuidado: alguns verbos são transitivos **e** intransitivos, e aí a passiva existe com
sentido diferente: `The team increased the timeout` → `The timeout was increased` (ok), mas `Latency increased`
não vira passiva.

## Comparações que confundem

### Ativa x passiva na mesma frase técnica

| Ativa | Passiva | O que cada versão enfatiza |
|---|---|---|
| The gateway validates the token. | The token is validated (by the gateway). | Ativa: o gateway é o assunto. Passiva: o token e o *fato* da validação; o gateway pode ser omitido. |
| We removed three deprecated endpoints. | Three deprecated endpoints were removed. | Ativa: "nós", o time, agimos. Passiva: o changelog fala do produto, não do time — padrão de release notes. |
| Ana pushed a misconfigured flag to production. | A misconfigured flag was pushed to production. | Ativa: nomeia a pessoa. Passiva: descreve o evento — base do post-mortem blameless. |
| The scheduler retries failed jobs every 5 minutes. | Failed jobs are retried every 5 minutes. | Ativa: o componente. Passiva: a garantia de comportamento (o que o usuário da API precisa saber). |
| Someone has already fixed this in `main`. | This has already been fixed in `main`. | Ativa: exige um agente vago (`someone`). Passiva: elimina o agente vago — mais limpo. |
| You should extract this into a helper. | This should be extracted into a helper. | Ativa: aponta o autor do PR (pode soar duro). Passiva: foca no código — tom padrão de code review. |
| Redis caches the response for 60 seconds. | The response can be cached for up to 60 seconds. | Ativa: implementação atual. Passiva + modal: permissão/possibilidade genérica, sem prender a implementação. |

### Tabela completa da passiva em todos os tempos (obrigatória)

Base: Cambridge, *Passive: forms* (tabela oficial) + British Council, *Active and passive voice*.
Verbo de exemplo: `deploy` / `cache` / `validate`.

| Tempo / forma | Fórmula | Exemplo dev (passiva) | Ativa equivalente |
|---|---|---|---|
| present simple | `am / are / is` + PP | The service **is deployed** from `main` on every merge. | CI deploys the service from `main`. |
| present continuous | `am / are / is being` + PP | The new version **is being deployed** right now. | We are deploying the new version right now. |
| past simple | `was / were` + PP | The hotfix **was deployed** at 14:02 UTC. | We deployed the hotfix at 14:02 UTC. |
| past continuous | `was / were being` + PP | The cache **was being warmed** when the alert fired. | The job was warming the cache when the alert fired. |
| present perfect | `have / has been` + PP | The migration **has been applied** to all shards. | We have applied the migration to all shards. |
| past perfect | `had been` + PP | The flag **had been enabled** in staging before the release. | Someone had enabled the flag in staging before the release. |
| future com `will` | `will be` + PP | The v1 endpoints **will be removed** in the next major release. | We will remove the v1 endpoints in the next major release. |
| future perfect | `will have been` + PP | By Friday all consumers **will have been migrated** to v2. | By Friday we will have migrated all consumers to v2. |
| modal simple | `can / must / should / may / might be` + PP | Every request **must be signed**. / Responses **can be cached** for 60s. | You must sign every request. / Clients can cache responses. |
| modal perfect | `could / must / may have been` + PP | The payload **must have been truncated** upstream. | Something upstream must have truncated the payload. |
| modal continuous (raro) | `could / may / must be being` + PP | The index **may be being rebuilt** right now. | Something may be rebuilding the index right now. |
| passive infinitive | `(to) be` + PP | We want failed jobs **to be retried** automatically. | We want the worker to retry failed jobs. |
| perfect continuous | `has / had been being` + PP | ❌ **evite** — ver `Números e limites` | The team has been migrating the cluster for a week. |

PP = past participle (`-ed` form): `deployed`, `cached`, `validated`, `written`, `broken`, `run`, `sent`.

### Passiva x adjetivo/estado (confusão frequente em doc)

| Frase | Leitura |
|---|---|
| The endpoint **is deprecated**. | Estado atual (é assim hoje) — é a forma padrão em doc de API. |
| The endpoint **was deprecated** in v2.3. | Evento passado (o ato de depreciar aconteceu na v2.3). |
| The endpoint **has been deprecated** since v2.3. | Evento com resultado que continua valendo agora. |

## Números e limites

1. **A passiva tem exatamente uma fórmula**: `be` (no tempo/aspecto desejado) + past participle. O verbo
   principal nunca muda de forma. — Cambridge, *Passive: forms*; British Council, *Active and passive voice*.
2. **11 formas passivas estão na tabela oficial do Cambridge**: present simple, present continuous, past
   simple, past continuous, present perfect simple, past perfect simple, modal simple, modal continuous,
   modal perfect simple (+ infinitivo passivo e get-passive em páginas próprias). O futuro com `will` e o
   future perfect caem nas linhas de **modal simple** (`will be` + PP) e **modal perfect simple**
   (`will have been` + PP). — Cambridge, *Passive: forms*.
3. **Perfect continuous passivo praticamente não existe**: "We don’t often use perfect continuous forms
   (have/has been being + -ed form) in a passive structure. We usually find a way to reword sentences like
   this." O próprio Cambridge marca `The house has been being renovated for almost a year` como
   *not common* e recomenda o ativo `They have been renovating the house for almost a year`.
   → Em dev: **não** escreva `The cluster has been being migrated for a week`; escreva
   `We have been migrating the cluster for a week` ou `The migration has been in progress for a week`.
   — Cambridge, *Passive: forms*.
4. **`will be being` + PP (future continuous passivo) não aparece na tabela do Cambridge** (a linha de
   contínuo passivo com modal traz só `could / may / must be being`). Trate como forma a evitar e reescreva
   no ativo. ⚠️ verificar: não encontrei página do Cambridge/British Council que declare explicitamente
   "future continuous has no passive" — a conclusão aqui é a ausência da forma na tabela oficial, não uma
   proibição citada.
5. **Verbos intransitivos não têm passiva**: `Not: The parcel was arrived…`. Em dev, isso mata
   `was failed`, `was crashed`, `was happened`, `was existed`, `was appeared`, `was arrived`.
   — Cambridge, *Passive: forms*.
6. **Verbos de estado (state verbs) normalmente não vão para a passiva**: `They were having lunch.`
   `Not: Lunch was being had.` — Cambridge, *Passive: forms*.
7. **Verbos de ligação (`be`, `become`, `seem`) não formam passiva**: "We don’t form passive structures with
   verbs like be, become, seem where the complement of the verb refers back to the subject."
   — Cambridge, *Passive: forms*.
8. **Verbos com dois objetos geram duas passivas**: `Her mother gave each child a present.` →
   `A present was given to each child.` **ou** `Each child was given a present.` Em dev:
   `The team was granted read access` / `Read access was granted to the team`.
   — Cambridge, *Passive: forms*; British Council, *Active and passive voice*.
9. **Phrasal verbs aceitam passiva**: `They called off the meeting.` → `The meeting was called off.`
   Em dev: `The release was rolled back`, `The job was kicked off`, `The flag was turned off`.
   — British Council, *Active and passive voice*.
10. **Verbos seguidos de preposição também passivam**: `The holiday hasn’t been paid for yet.`
    Em dev: `This edge case hasn’t been accounted for.` — Cambridge, *Passive: forms*.
11. **Get-passive = registro informal**, e concentrado em eventos negativos/indesejados
    (`Our car got stolen last night.`; `They still got sacked.`). Oxford confirma a equivalência com `be`:
    "My car got (= was) stolen at the weekend." — Cambridge, *Get passive*; Oxford Learner's Dictionaries, *get*.
12. **Passiva impessoal com `it` / `there`** quando o agente não importa: `It was decided to charge £10 per
    ticket.`; `There were no comments given about the proposal and no decisions made.`
    — Cambridge, *Passives with and without an agent*.
13. **Verbos de relato (reporting verbs) na passiva criam distância**: `believe, think, say, consider, find`
    → `He is believed to be dangerous.`; `In some cultures blowing your nose in public is considered
    impolite.` Em dev: `The outage is believed to be caused by a bad deploy.`
    — Cambridge, *Passive: uses*.
14. **Passiva + `to`-infinitive é lista fechada e muito frequente**: `be supposed to, be expected to, be asked
    to, be told to, be scheduled to, be allowed to, be invited to, be ordered to`
    (`The meeting is scheduled to start at seven.`). — British Council, *Active and passive voice*.

## Frases prontas para o trabalho

| # | Contexto | Inglês | Português |
|---|---|---|---|
| 1 | Doc de API — present simple | The `Authorization` header **is validated** before the request **is forwarded** to the upstream service. | O header `Authorization` é validado antes de a requisição ser encaminhada ao serviço upstream. |
| 2 | Doc de API — modal (permissão) | Successful responses **can be cached** for up to 60 seconds; error responses **must not be cached**. | Respostas de sucesso podem ser cacheadas por até 60 segundos; respostas de erro não devem ser cacheadas. |
| 3 | Doc de API — modal (obrigação) | Every write request **must be sent** with an idempotency key. | Toda requisição de escrita deve ser enviada com uma chave de idempotência. |
| 4 | Doc de API — passiva sem agente | The record **is persisted** to S3 and a `record.created` event **is published** to the topic. | O registro é persistido no S3 e um evento `record.created` é publicado no tópico. |
| 5 | Release notes | Three deprecated endpoints **were removed** and the legacy SDK **is no longer supported**. | Três endpoints depreciados foram removidos e o SDK legado não é mais suportado. |
| 6 | Release notes / changelog | `GET /v1/orders` **has been deprecated** and **will be removed** in the next major release. | `GET /v1/orders` foi depreciado e será removido no próximo release major. |
| 7 | Changelog — future perfect | By the end of the quarter, all consumers **will have been migrated** to the v2 schema. | Até o fim do trimestre, todos os consumidores terão sido migrados para o schema v2. |
| 8 | Post-mortem blameless — past simple | At 14:02 UTC a misconfigured feature flag **was pushed** to production. | Às 14:02 UTC uma feature flag mal configurada foi enviada para produção. |
| 9 | Post-mortem blameless — negativa | The alert **was not routed** to the on-call channel, so the incident **was detected** by a customer report. | O alerta não foi roteado para o canal do on-call, então o incidente foi detectado por um relato de cliente. |
| 10 | Post-mortem — past perfect | The rollback took 20 minutes because the runbook **had not been updated** after the last migration. | O rollback levou 20 minutos porque o runbook não tinha sido atualizado depois da última migração. |
| 11 | Post-mortem — past continuous | The read replica **was being rebuilt** when the traffic spike hit. | A réplica de leitura estava sendo reconstruída quando o pico de tráfego chegou. |
| 12 | Post-mortem — reporting verb passivo | The regression **is believed to be caused** by a race condition in the retry logic. | Acredita-se que a regressão seja causada por uma condição de corrida na lógica de retry. |
| 13 | Post-mortem — action item (com dono, ativo de propósito) | Follow-up: the alert routing **will be reviewed** — owner: @leo, due Friday. | Follow-up: o roteamento de alertas será revisado — responsável: @leo, prazo sexta. |
| 14 | Code review | This block **should be extracted** into a helper so it **can be unit-tested** in isolation. | Esse bloco deveria ser extraído para um helper para poder ser testado unitariamente em isolamento. |
| 15 | Code review | Nit: the error **is swallowed** here — it **should be logged** with the request ID. | Detalhe: o erro está sendo engolido aqui — deveria ser logado com o request ID. |
| 16 | Descrição de PR | The flaky test **was rewritten** to use fake timers; no production code **has been changed**. | O teste instável foi reescrito para usar fake timers; nenhum código de produção foi alterado. |
| 17 | Standup / daily | The migration **is being applied** shard by shard; two of six **have been done** so far. | A migração está sendo aplicada shard por shard; duas de seis foram feitas até agora. |
| 18 | Slack informal (get-passive) | Heads up: the build **got cancelled** again — the runner **is being restarted**. | Aviso: o build foi cancelado de novo — o runner está sendo reiniciado. |
| 19 | RFC | Two alternatives **were considered** and **are documented** in the appendix. | Duas alternativas foram consideradas e estão documentadas no apêndice. |
| 20 | Entrevista técnica | In that project, deploys **were triggered** automatically on merge, and secrets **were injected** at runtime. | Nesse projeto, os deploys eram disparados automaticamente no merge, e os segredos eram injetados em tempo de execução. |

## Pegadinhas

| Erro típico de falante de português | ❌ ERRADO | ✅ CERTO | Por quê |
|---|---|---|---|
| Esquecer o `be` | The record persisted to S3 on every write. (querendo dizer "é persistido") | The record **is persisted** to S3 on every write. | Sem `be`, `persisted` lê como past simple ativo ("o registro persistiu"). Cambridge: `be + -ed form`. |
| Past simple em vez de past participle | The migration was **ran** last night. / The token was **wrote** to the header. | The migration was **run** last night. / The token was **written** to the header. | A passiva usa a 3ª forma (`-ed form`), não a forma do passado: `run/ran/run`, `write/wrote/written`. |
| Base form em vez de particípio | The endpoint will be **remove** in v3. | The endpoint will be **removed** in v3. | Depois de `be` vem sempre o particípio. |
| Partícula apassivadora do português traduzida literal | **It deploys** twice a day. (para "faz-se deploy duas vezes por dia") | **Deploys are made** twice a day. / **We deploy** twice a day. | O "se" apassivador do PT não tem equivalente com `it`; use passiva com `be` ou uma ativa com sujeito real. |
| "Se" apassivador em doc | **It validates** the token here. (querendo "valida-se o token aqui") | The token **is validated** here. | Em doc, o sujeito é o objeto da ação, não um `it` fantasma. |
| Passiva com verbo intransitivo | The deploy **was failed**. / The pod **was crashed**. | The deploy **failed**. / The pod **crashed**. | `fail` e `crash` (nesse sentido) não têm objeto → sem passiva. Cambridge: `Not: The parcel was arrived…` |
| Passiva com `happen` | The incident **was happened** at 3 a.m. | The incident **happened** at 3 a.m. | `happen` é intransitivo. |
| Concordância do `be` no plural | The tests **was** run in CI. / The deprecated endpoints **was** removed. | The tests **were** run in CI. / The deprecated endpoints **were** removed. | O `be` concorda com o sujeito da passiva. |
| Perfect continuous passivo | The cluster **has been being migrated** for a week. | **We have been migrating** the cluster for a week. / The migration **has been in progress** for a week. | Cambridge: `have/has been being + -ed` "not common, we usually avoid this form". |
| Future continuous passivo | The index **will be being rebuilt** at midnight. | The index **will be rebuilt** at midnight. / We **will be rebuilding** the index at midnight. | Forma ausente da tabela oficial (ver `Números e limites`, item 4). |
| Passiva com verbo de estado | A retro **was being had** after the incident. | A retro **was held** after the incident. | Cambridge: `Not: Lunch was being had.` |
| `by` para instrumento/ferramenta genérica | The rows were deleted **by** a hammer-style SQL script. | The rows were deleted **with** a one-off SQL script. | Cambridge usa `with` para instrumento: `The door was smashed open with a hammer.` ⚠️ verificar: para componentes de software (`by the gateway` x `with a cron job`) as fontes consultadas não dão regra específica — `by` é seguro quando o componente é tratado como agente. |
| Agente redundante | The bug **was fixed by us** in the last sprint. | **We fixed** the bug in the last sprint. | Se o agente é `we` e importa, o ativo é mais curto e mais claro. |
| Get-passive em texto formal | Per the post-mortem, the deploy **got reverted** at 15:10. | Per the post-mortem, the deploy **was reverted** at 15:10. | Cambridge: get-passive é "especially in informal speaking". |
| Passiva que apaga o dono do action item | The alert routing **will be reviewed**. (num follow-up, sem dono) | **@leo will review** the alert routing by Friday. | Action item precisa de responsável; a passiva aqui esconde a informação essencial. |
| Traduzir "foi + verbo" sempre como passiva | The service **was gone down**. | The service **went down**. | Em PT "foi" às vezes é só passado; `go down` é intransitivo. |

## Checklist de domínio

- [ ] Sei enunciar a fórmula geral da passiva (`be` + past participle) e dizer onde fica a marcação de tempo.
- [ ] Escrevo de cabeça a passiva de `deploy` nos 10 tempos/formas: `is deployed`, `is being deployed`,
      `was deployed`, `was being deployed`, `has been deployed`, `had been deployed`, `will be deployed`,
      `will have been deployed`, `must be deployed`, `may have been deployed`.
- [ ] Sei dar o particípio correto de verbos irregulares de uso diário em dev: `run/run`, `write/written`,
      `send/sent`, `break/broken`, `overwrite/overwritten`, `build/built`, `read/read`.
- [ ] Explico por que doc de API e release notes usam passiva (agente irrelevante/desconhecido/óbvio) citando
      a ideia do Cambridge sobre contextos técnicos.
- [ ] Escrevo uma frase de post-mortem blameless na passiva sem nomear a pessoa.
- [ ] Reconheço três casos em que a passiva é pior que a ativa (action item sem dono, ambiguidade de quem
      chama, ativa mais curta) e reescrevo cada um.
- [ ] Sei quando incluir `by + agente` e quando omitir.
- [ ] Uso o get-passive só em registro informal e sei convertê-lo para `be + PP` em texto publicado.
- [ ] Não escrevo `has been being` nem `will be being`; sei a reescrita ativa de cada um.
- [ ] Identifico verbos que não aceitam passiva (`fail`, `crash`, `happen`, `arrive`, `exist`, `become`).
- [ ] Faço as duas passivas de um verbo com dois objetos (`The team was granted access` /
      `Access was granted to the team`).
- [ ] Passivo phrasal verbs sem hesitar: `was rolled back`, `was called off`, `was turned off`, `was kicked off`.
