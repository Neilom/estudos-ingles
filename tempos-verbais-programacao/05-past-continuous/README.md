---
topico: "Past continuous (passado contínuo / progressivo)"
peso: "6%"
pre_requisitos:
  - "01 Fundamentos"
  - "04 Past simple"
tempo_estimado: "2h30"
atualizado_em: 2026-08-01
---

# Past continuous (passado contínuo / progressivo)

## Por que isso importa

Todo relato de incidente é uma linha do tempo: alguma coisa **estava acontecendo** quando outra
coisa **aconteceu**. Sem o past continuous você não consegue escrever a seção "Timeline" de um
post-mortem, nem explicar num RCA (root cause analysis) por que o sistema estava naquele estado
quando o alerta disparou. É também o tempo que você usa no daily para dizer o que estava em
andamento ontem e no code review para perguntar o que a pessoa estava tentando resolver. Em
inglês, quem só sabe past simple soa como um log de eventos soltos; quem domina o par past
simple + past continuous consegue narrar causa, contexto e interrupção.

## Conceitos-chave

### 1. Ação/estado em curso num ponto do passado (event in progress)

**Definição:** `was/were + -ing` descreve algo que estava em andamento (não concluído) em torno de
um momento passado — momento explícito ("at 14:00") ou implícito no contexto.
Cambridge: "We generally use the past continuous to talk about actions and states in progress
(happening) around a particular time in the past."

- **Quando usar:** para marcar o estado do sistema num instante da timeline.
  `At 4 pm last Tuesday, I was working in the office.` (exemplo do Cambridge)
  → `At 14:00 the cluster was still draining connections.`
- **Quando NÃO usar:** quando o foco é o evento **completo** naquele instante. Aí é past simple.
  `At 14:32 the deploy finished.` (não `was finishing`)

### 2. Ação de fundo interrompida por outra (background event + main event)

**Definição:** quando um evento é mais importante que o outro, o **de fundo** vai no past
continuous e o **principal** no past simple.
Cambridge: "we can use the past continuous for the background event (the less important event)
and the past simple for the main event" — `Lisa was cycling to school when she saw the accident.`

- **Quando usar:** o clássico "estava fazendo X quando Y aconteceu".
  `I was debugging the worker when the alert fired.`
- **Quando NÃO usar:** quando os dois eventos são pontuais e em sequência. Aí os dois vão em past
  simple: `The alert fired and I opened the dashboard.`

### 3. Contexto / razão de um evento (reasons and contexts)

**Definição:** o past continuous explica **por que** algo aconteceu ou não aconteceu, dando o
cenário. Cambridge: "We often use the past continuous to give a reason or context for an event" —
`I didn't make the meeting last week; I was travelling to Rome.`

- **Quando usar:** justificativa em post-mortem, RCA, PR description ou Slack.
  `We didn't catch the regression in CI; the flaky test was being skipped.`
- **Quando NÃO usar:** para a conclusão/veredito do post-mortem, que é fato consumado:
  `The root cause was an unbounded retry loop.` (past simple, verbo de estado)

### 4. Duas ações simultâneas no passado (with `while` / `as`)

**Definição:** duas ações que se sobrepõem no tempo, ambas em past continuous, ligadas por
`while` (ou `as`).
Cambridge sobre `as`: "We use *as* when one event happens while another is in progress ('during
the time that'). In this case the verb after is often in the continuous form" — `They arrived as
we were leaving.`

- **Quando usar:** dois subsistemas em estados sobrepostos durante o incidente.
  `While the primary was failing over, the cache layer was serving stale data.`
- **Quando NÃO usar:** quando uma das duas é pontual — a pontual vai para past simple.
  `While the primary was failing over, the health check flipped to red.`

### 5. Eventos de fundo repetidos (ongoing and repeated events)

**Definição:** past continuous para eventos **repetidos de fundo**, sugerindo situação temporária;
frequentemente com `always`, `constantly`, `forever` para o que é repetido, não planejado ou
indesejado. Cambridge: `My boss was constantly phoning me in my last job. I hated it.`

- **Quando usar:** ruído recorrente durante a janela do incidente.
  `The consumer was constantly reconnecting to the broker throughout the incident.`
- **Quando NÃO usar:** se os eventos repetidos são o **evento principal** (contados, fechados).
  Cambridge é explícito: "If they are repeated main events, we use the past simple" —
  `I phoned you four times last night.` Not: *I was phoning you four times last night.*
  → `I restarted the pod four times.` (não `was restarting ... four times`)

### 6. Período definido do passado (definite time)

**Definição:** past continuous para enfatizar que a ação se estendeu por um período delimitado.
Cambridge: `We were cooking all morning because we had 15 people coming for lunch.`

- **Quando usar:** duração da mitigação. `We were rate-limiting the endpoint for two hours.`
- **Quando NÃO usar:** para um resultado fechado no período. `We shipped three hotfixes that day.`

### 7. Verbos de estado (stative / state verbs)

**Definição:** verbos que descrevem estado, não ação, normalmente **não** vão para o continuous.
Cambridge (Verbs: types): "We usually use the simple form rather than the continuous form of state
verbs" — `I don't know the name of the street.` / `Who owns this house?`

- **Quando usar (simples):** `I knew the root cause.` / `The service belonged to the payments team.`
- **Quando NÃO usar no continuous:** *I was knowing*, *we were owning*, *it was depending on*.
- **Exceção documentada:** verbos que têm sentido de estado **e** de ação mudam de significado no
  continuous. Cambridge: `We have two dogs.` (own) x `We're having a meeting.` (hold a meeting).
  Em dev: `We were having a war room call.` (ação, ok) x `We had two replicas.` (estado, simples).

### 8. Forma: `was/were` + `-ing`, negativa e interrogativa

**Definição:** auxiliar `be` no passado + forma `-ing` do verbo principal.
Cambridge (Verbs: types): "Auxiliary *be* is used to indicate the continuous and the passive voice."

- **Quando usar a interrogativa:** inversão sujeito–auxiliar, sem `did`.
  `Were you already handling the retry case?`
- **Quando NÃO usar:** nunca com `do/did` de apoio. Não existe *Did you were working?*

## Comparações que confundem

| Par | Regra | Exemplo de dev |
|---|---|---|
| **past continuous x past simple** | Continuous = em progresso / de fundo / não concluído naquele ponto. Simple = evento inteiro, concluído, em tempo definido. Cambridge: "the past continuous suggests that the event(s) were in progress at a time in the past or that they were happening as background or temporary events" | `At 14:00 I was rolling back the release.` (em curso) x `At 14:00 I rolled back the release.` (ato concluído às 14:00) |
| **past continuous x past simple (importância)** | O evento **principal** vai em past simple; o de **fundo**, em past continuous | `I was reviewing the PR` (fundo) `when the build broke` (principal) |
| **when x while** | `while` = "during the time that" → pede ação em curso (continuous). `when` aceita os dois sentidos: pode significar `while`, mas também marca **um ponto no tempo** (aí vem past simple). Cambridge: `The phone rang while/when we were having dinner.` / `When the phone rang, she answered it immediately.` **Not:** *While the phone rang* | `The alert fired while/when I was debugging.` / `When the alert fired, I paged the DBA.` |
| **while x as** | Ambos ligam ações simultâneas; depois de `as` com esse sentido "the verb after is often in the continuous form" (Cambridge). `as` também pode significar "because" e "in the way that" — ambiguidade a evitar em texto técnico | `As we were draining the node, latency dropped.` (preferir `While` se houver risco de ler como "because") |
| **past continuous x `used to`** | `used to` = coisa do passado que **não é mais verdade** (hábito antigo). Cambridge: `We used to go on holiday to Yorkshire every year.` **Not:** *We were going on holiday…* | `We used to deploy every Friday.` (hábito antigo) x `We were deploying every Friday that quarter because of the freeze.` (fundo temporário) |
| **repetido de fundo x repetido principal** | Fundo repetido → continuous (com `always/constantly/forever`). Principal repetido/contado → past simple | `The pod was constantly restarting.` x `The pod restarted 14 times.` |

## Números e limites

### Formas de `was/were` (Cambridge, "Past continuous: form")

| Pessoa | Afirmativa | Negativa (plena) | Negativa (curta) | Interrogativa | Interrog. negativa |
|---|---|---|---|---|---|
| I, she, he, it | `was working` | `was not working` | `wasn't working` | `Was I/she/he/it working?` | `Was … not working?` / `Wasn't … working?` |
| you, we, they | `were working` | `were not working` | `weren't working` | `Were you/we/they working?` | `Were … not working?` / `Weren't … working?` |

- **2 formas** do auxiliar no passado: `was` e `were`.
  Fonte: Cambridge, *Past continuous (I was working)* — "We use **was/were** + the -ing form of the verb."
- **Sem `did`** em negativa e pergunta: a negação e a inversão acontecem no próprio auxiliar `be`.
  Fonte: mesma tabela de formas do Cambridge (linhas `–`, `? +`, `? –`).

### Regras de ortografia do `-ing`

Fonte: Cambridge, *Present continuous (I am working)*, seção "-ing form spelling" (as regras de
formação do `-ing` são as mesmas para present e past continuous; o próprio verbete do past
continuous remete a elas: "There are a number of spelling rules for when we make the -ing form").

| Caso | Regra | Exemplos do Cambridge | Em código |
|---|---|---|---|
| Padrão | base + `-ing` | `eat → eating`, `order → ordering`, `fix → fixing`, `play → playing`, `go → going`, `do → doing`, `cry → crying` | `deploy → deploying`, `fix → fixing`, `queue → queueing` ⚠️ verificar (`queuing` também é registrado; grafia não confirmada na página consultada) |
| Termina em `-e` | tira o `-e`, acrescenta `-ing` | `move → moving`, `face → facing`, `come → coming` | `merge → merging`, `write → writing`, `throttle → throttling` |
| Vogal + **uma** consoante, **última sílaba tônica** | dobra a consoante | `commit → committing`, `prefer → preferring`, `rub → rubbing` — **mas** `cover → covering`, `remember → remembering` (tônica não é a última) | `commit → committing`, `run → running`, `set → setting`, `plan → planning`, **mas** `offer → offering`, `monitor → monitoring` |
| Vogal + `l` | dobra o `l` | `travel → travelling`, `control → controlling` (grafia americana: `traveling`) | `control → controlling`, `cancel → cancelling` (AmE `canceling`) ⚠️ verificar (`cancel` não aparece na página consultada; segue a mesma regra de `travel`) |

Erros de grafia que o Cambridge lista explicitamente em *Spelling: Common verb ending mistakes*:
`coming` (não *comming*/*comeing*), `committing`, `developing` (não *developping*).

### Conjunções e marcadores que estruturam a frase

Lista fechada dos itens pedidos, com a classificação real de cada um:

1. **`when`** — conjunção de tempo ("at the time that"). Pode equivaler a `while`, mas também marca
   um **ponto** no tempo. Fonte: Cambridge, *When* ("We use *when* as a conjunction meaning 'at the
   time that'") e Cambridge, *While and whilst* ("*when* can also refer to a point in time").
2. **`while`** (e `whilst`, mais formal) — conjunção: "during the time that something else happens".
   Fonte: Cambridge, *While and whilst*.
3. **`as`** — conjunção de tempo quando "one event happens while another is in progress"; o verbo
   depois de `as` "is often in the continuous form". Cuidado: `as` também significa "because" e
   "in the way that". Fonte: Cambridge, *As*.
4. **`at the time`** — **não** é conjunção: é uma locução adverbial (phrase) que significa "at the
   particular point when something was thought of or done", nível A2. Fonte: Cambridge Dictionary,
   entrada *at the time*. Ela **localiza** a ação em curso (`The DB was running on the old instance
   type at the time`), mas não liga duas orações — para ligar, use `when`/`while`/`as`.
   ⚠️ verificar: não encontrei fonte oficial que classifique `at the time` como conjunção.

⚠️ verificar: não há, nas fontes consultadas, número oficial de "quantas conjunções de tempo
existem" nem estatística de frequência de uso do past continuous. Não invente percentuais.

## Frases prontas para o trabalho

| # | Contexto | Frase | Tradução |
|---|---|---|---|
| 1 | Post-mortem — timeline / cenário de fundo | **At 14:00 the cluster was still draining connections, so new requests kept piling up.** | Às 14:00 o cluster ainda estava drenando conexões, então novas requisições continuavam se acumulando. |
| 2 | Post-mortem — ação interrompida | **I was debugging the worker when the alert fired.** | Eu estava debugando o worker quando o alerta disparou. |
| 3 | Incidente no Slack | **We were rolling out v2.4.1 to 10% of traffic when error rates spiked.** | Estávamos liberando a v2.4.1 para 10% do tráfego quando as taxas de erro dispararam. |
| 4 | RCA — contexto do estado | **The database was running on the old instance type at the time of the outage.** | O banco estava rodando no tipo de instância antigo no momento da indisponibilidade. |
| 5 | Post-mortem — duas ações simultâneas | **While the primary was failing over, the cache layer was serving stale data.** | Enquanto o primário estava fazendo failover, a camada de cache estava servindo dados desatualizados. |
| 6 | Post-mortem — razão de não ter detectado | **We didn't catch the regression in CI; the flaky test was being skipped.** | Não pegamos a regressão no CI; o teste instável estava sendo ignorado. |
| 7 | Post-mortem — negativa | **The job wasn't writing to the dead-letter queue, so failed messages disappeared.** | O job não estava gravando na dead-letter queue, então mensagens com falha desapareciam. |
| 8 | Incidente — quem estava fazendo o quê | **The on-call engineer was already investigating a separate incident when the pager escalated.** | O engenheiro de plantão já estava investigando um incidente separado quando o pager escalou. |
| 9 | Post-mortem — ruído repetido de fundo | **The consumer was constantly reconnecting to the broker throughout the incident.** | O consumidor estava constantemente reconectando ao broker durante todo o incidente. |
| 10 | Post-mortem — duração da mitigação | **We were rate-limiting the endpoint for almost two hours before the fix landed.** | Ficamos limitando a taxa do endpoint por quase duas horas antes de o fix entrar. |
| 11 | Code review — pergunta | **Were you already handling the retry case, or should I open a follow-up issue?** | Você já estava tratando o caso de retry, ou eu abro uma issue de follow-up? |
| 12 | Pair programming — pergunta | **What were you looking at when the stack trace appeared?** | O que você estava olhando quando o stack trace apareceu? |
| 13 | Descrição de PR / changelog | **Before this fix, the client was retrying indefinitely on 429 responses.** | Antes deste fix, o cliente estava tentando novamente indefinidamente em respostas 429. |
| 14 | Daily / standup | **Yesterday I was pairing with Ana on the payment refactor, so the migration is still open.** | Ontem eu estava pareando com a Ana no refactor de pagamento, então a migração ainda está aberta. |
| 15 | Slack — justificar demora | **Sorry for the late reply — I was reviewing the migration script.** | Desculpa a demora — eu estava revisando o script de migração. |
| 16 | Entrevista técnica em inglês | **At my last job I was working mostly on the checkout service.** | No meu último trabalho eu estava trabalhando principalmente no serviço de checkout. |

## Pegadinhas

Erros típicos de quem fala português (o português usa "estava + gerúndio" em contextos onde o
inglês exige past simple, e vice-versa).

| # | ERRADO | CERTO | Por quê |
|---|---|---|---|
| 1 | *While the alert was firing, I was debugging the worker.* | **The alert fired while I was debugging the worker.** | O evento pontual não entra no continuous depois de `while`. Cambridge marca `Not: While the phone rang…` — a lógica inversa também vale: o que "acontece num ponto" fica em past simple. |
| 2 | *When the deploy was finishing, at 14:32, we saw recovery.* | **When the deploy finished at 14:32, we saw recovery.** | `when` + ponto no tempo → past simple. Ação pontual e concluída não vai em continuous. |
| 3 | *At 14:32 the rollback was completing.* | **At 14:32 the rollback completed.** | Foco no evento inteiro/concluído num tempo definido = past simple (Cambridge: "The events were completed at that time"). |
| 4 | *I was restarting the pod four times.* | **I restarted the pod four times.** | Repetição contada é evento **principal**. Cambridge: `Not: I was phoning you four times last night.` |
| 5 | *We were deploying every Friday back then (and we don't anymore).* | **We used to deploy every Friday.** | Para hábito passado que não é mais verdade, o Cambridge proíbe o continuous: `Not: We were going on holiday…` |
| 6 | *I was knowing the root cause already.* | **I already knew the root cause.** | `know` é state verb: "We usually use the simple form rather than the continuous form of state verbs" (Cambridge). Mesma coisa com `own`, `belong`, `depend`, `mean`, `need`. |
| 7 | *The service was depending on the legacy token.* | **The service depended on the legacy token.** | Idem: verbo de estado. |
| 8 | *I debugging the worker when the alert fired.* | **I was debugging the worker when the alert fired.** | O auxiliar `was/were` é obrigatório; o português dispensa auxiliar ("eu debugava"), o inglês não. |
| 9 | *The workers was retrying.* / *The retry was happening in the workers were failing.* | **The workers were retrying.** | Concordância: `were` para you/we/they e sujeitos plurais; `was` para I/she/he/it. |
| 10 | *Did you were working on the migration?* | **Were you working on the migration?** | Pergunta no continuous se faz invertendo `was/were`, nunca com `did`. |
| 11 | *I was commiting / comitting the fix.* | **I was committing the fix.** | `commit` = vogal + consoante única com última sílaba tônica → dobra: `committing`. Cambridge lista `commit → committing` e o erro *comited*. |
| 12 | *We were comeing back to the old config.* | **We were coming back to the old config.** | Verbo em `-e` perde o `-e`: `come → coming` (Cambridge: "Don't write 'comming' or 'comeing', write coming"). |
| 13 | *The flag was controling the rollout.* | **The flag was controlling the rollout.** | Vogal + `l` dobra o `l`: `control → controlling` (Cambridge). |
| 14 | *Both services were failing and the alert was firing and I was rolling back.* (tudo no continuous) | **Both services were failing when the alert fired, so I rolled back.** | Se tudo vai para o continuous, o leitor perde qual é o evento principal. Regra do Cambridge: fundo no continuous, principal no simple. |
| 15 | *The incident was starting at 13:58 and was ending at 15:10.* | **The incident started at 13:58 and ended at 15:10.** | Início e fim são pontos; em timeline de post-mortem os marcos vão em past simple, e só o **estado entre** eles vai em continuous. |

## Checklist de domínio

- [ ] Sei montar afirmativa, negativa (plena e curta) e interrogativa com `was/were` + `-ing`, sem usar `did`.
- [ ] Sei quando usar `was` e quando usar `were` por pessoa/sujeito.
- [ ] Aplico as 4 regras de ortografia do `-ing` (padrão, `-e`, vogal+consoante tônica, vogal+`l`) e acerto `committing`, `coming`, `controlling`, `monitoring`, `running`.
- [ ] Consigo dizer, de cabeça, qual verbo vai em past continuous e qual vai em past simple numa frase com `when`.
- [ ] Sei por que `while` normalmente pede continuous e por que *While the alert fired* está errado.
- [ ] Escrevo uma linha de timeline de post-mortem com estado de fundo ("At 14:00 X was still …-ing").
- [ ] Escrevo duas ações simultâneas com `while` (as duas em past continuous).
- [ ] Sei dar contexto/razão em RCA com past continuous e fechar o veredito em past simple.
- [ ] Reconheço evento repetido **de fundo** (continuous, com `always/constantly/forever`) x repetido **contado** (past simple).
- [ ] Não uso past continuous onde o certo é `used to`.
- [ ] Listo pelo menos 5 state verbs que não entram no continuous e sei corrigi-los.
- [ ] Sei que `at the time` localiza, mas não liga orações — para ligar uso `when`/`while`/`as`.
