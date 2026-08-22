---
topico: Present perfect continuous (presente perfeito contínuo)
peso: 6%
pre_requisitos:
  - 01 Fundamentos
  - 06 Present perfect simple
tempo_estimado: 3h30
atualizado_em: 2026-08-01
---

# Present perfect continuous (presente perfeito contínuo)

## Por que isso importa

Este é **o tempo verbal de reportar problema em curso**. Quando você abre o canal de incidente às 15h20 e precisa dizer que os timeouts começaram às 15h e ainda não pararam, a frase certa é `We've been seeing timeouts since 3pm` — não `We see`, não `We saw`, não `We are seeing since 3pm`.
Ele também é o tempo do **status de investigação**: `I've been debugging this for two hours` comunica esforço em andamento sem prometer resultado, algo que o present perfect simple (`I've fixed it`) prometeria.
E é o tempo da **evidência recente**: `the logs are full because the retry loop has been running all night` explica o estado atual pela atividade que o produziu.
Sem ele, seu daily e seus incident updates soam como se nada estivesse acontecendo agora — ou como se tudo já estivesse resolvido.

## Conceitos-chave

### 1. Formação: `have/has + been + -ing`

**Definição.** O present perfect continuous é formado com `have/has` + `been` + a forma em `-ing` do verbo (Cambridge, *Present perfect continuous*; British Council, *Present perfect*).

- **Quando usar:** sempre que o tempo verbal escolhido for este. Não existe variação — `been` é obrigatório e invariável.
- **Quando NÃO usar:** nunca troque `been` por `being` (`has been running`, nunca `has being running`), e nunca omita o `-ing` (`I've been working`, nunca `I've been work`).

### 2. Uma atividade que começou no passado e continua agora

**Definição.** Uma única atividade que começou em um ponto do passado e ainda está acontecendo (Cambridge: *One continuing event* — "I've been reading your book — it's great", ou seja, ainda estou lendo).

- **Quando usar:** o problema/trabalho não terminou. `The job has been failing since the schema change.` `I've been working on the RFC all week.`
- **Quando NÃO usar:** quando a atividade terminou e o que importa é o resultado entregue — aí é present perfect simple (`I've finished the migration`).

### 3. Atividade recém-terminada com resultado visível agora

**Definição.** Atividade acabada no passado recente, sem indicação de tempo específico, em que o foco está na atividade e o resultado é visível no presente (Cambridge: *Recent past activities* — "I've just been cleaning the car", o carro está molhado e limpo; British Council: "The grass looks wet. Has it been raining?").

- **Quando usar:** para explicar um estado atual pela atividade que o causou. `The logs are full — the retry loop has been running all night.` `Sorry, I'm out of breath: I've been running the load test manually.`
- **Quando NÃO usar:** se você quer nomear o resultado e não o processo (`The logs are full because retries wrote 4 GB` → present perfect simple: `retries have written 4 GB`).

### 4. Eventos repetidos que continuam

**Definição.** Atividades repetidas que começaram em um momento do passado e seguem se repetindo até agora (Cambridge: *Repeated continuing events* — "I've been going to Spain on holiday every year since 1987"; British Council: "They've been playing tennis every Sunday for years").

- **Quando usar:** falha recorrente ou rotina temporária. `The nightly job has been failing every night since Tuesday.`
- **Quando NÃO usar:** para hábito permanente e atemporal — aí é present simple (`The job runs every night at 2am`).

### 5. Ênfase na duração: `how long`, `for`, `since`

**Definição.** Usamos frequentemente `how long`, `for` e `since` com o present perfect continuous para perguntar e responder sobre a **duração** de uma atividade (Cambridge: *How long …?*; British Council).

- **Quando usar:** `How long has the queue been growing?` / `It's been growing for about forty minutes.`
- **Quando NÃO usar:** para duração de **estado** (não de atividade), o natural é o present perfect simple: `How long have you known about this bug?` (British Council: `for/since/how long` + present perfect **simple** para *ongoing states*).

### 6. Situação temporária

**Definição.** O present perfect continuous pode enfatizar que a situação é temporária (British Council: *Present perfect simple and continuous*).

- **Quando usar:** arranjo provisório durante um incidente ou migração. `Our CI runner is down, so we've been running the suite locally.`
- **Quando NÃO usar:** para o arranjo definitivo/oficial — present simple (`We run the suite on CI`).

### 7. Ênfase no processo, não no resultado

**Definição.** O present perfect simple foca o **resultado** da atividade; o present perfect continuous foca a **atividade em si** (British Council; Cambridge: *Present perfect simple or present perfect continuous?*).

- **Quando usar o continuous:** `I've been writing the migration guide.` (estou escrevendo; pode não estar pronto)
- **Quando NÃO usar:** quando há **quantidade concluída**. O continuous diz *how long*; o simple diz *how many* (British Council). `I've fixed three bugs today.` ✅ / `I've been fixing three bugs today.` ❌

### 8. Verbos que não entram no continuous

**Definição.** O present perfect continuous não é usado normalmente com verbos de estado (*stative verbs*) — mentais (`know, like, understand, believe`) nem de sentido (`hear, smell, taste`) — nem com verbos de ação pontual, concluída num único instante (`start, stop, finish`) (Cambridge; British Council: *Stative verbs*, *Continuous aspect*).

- **Quando usar a alternativa:** present perfect simple. `I've known about this since Monday.` `Has the build started?`
- **Quando NÃO usar o continuous de jeito nenhum:** `I've been knowing` ❌, `Has the build been starting?` ❌.
- **Exceção registrada:** na fala, verbos de sentido às vezes aparecem no continuous para eventos em curso ou temporários — Cambridge cita `I've been hearing some strange noises coming from outside` (rótulo *Spoken English*).

## Comparações que confundem

| Par | Present perfect continuous | O outro tempo | Regra de decisão |
|---|---|---|---|
| **PPC × present perfect simple** (processo × resultado) | `I've been writing the postmortem.` (ainda escrevendo) | `I've written the postmortem.` (pronto) | Atividade em andamento/foco no processo → continuous. Evento concluído/foco no resultado → simple. (Cambridge; British Council) |
| **PPC × present perfect simple** (*how long* × *how many*) | `I've been fixing flaky tests all week.` | `I've fixed three flaky tests.` | Quantidade concluída obriga o **simple**. (British Council: simple "says how many", continuous "says how long") |
| **PPC × present perfect simple** (verbo de estado) | ❌ `I've been knowing this API for years.` | ✅ `I've known this API for years.` | Stative verb → simple, sempre. (British Council: "I've always ~been liking~ liked John") |
| **PPC × present perfect simple** (verbo pontual) | ❌ `Has the deploy been starting?` | ✅ `Has the deploy started?` | `start/stop/finish` são pontuais → simple. (Cambridge: "Not: *Has the concert been starting already?*") |
| **PPC × present perfect simple** (casos equivalentes) | `I've been living in this codebase for two years.` | `I've lived in this codebase for two years.` | Às vezes as duas formas servem e o sentido é o mesmo. (Cambridge: "I've lived here for 20 years / I've been living here for 20 years") |
| **PPC × present continuous** (com duração) | `We've been seeing timeouts for two hours.` | ❌ `We are seeing timeouts for two hours.` | Se há `for`/`since`/`how long` ligando o passado até agora, use o **perfect** continuous. O present continuous não abarca a duração desde o passado. |
| **PPC × present continuous** (só agora) | `We've been seeing timeouts since 3pm.` (desde 15h até agora) | `We're seeing timeouts right now.` (neste momento) | Momento da fala, sem ancoragem no passado → present continuous. (Cambridge: present continuous = *events at the time of speaking*) |
| **PPC × present simple** (armadilha de PT-BR) | `I've been debugging this for two hours.` | ❌ `I debug this for two hours.` / ❌ `I'm debugging this for two hours.` | Português usa presente ("faz duas horas que estou debugando"); inglês exige o perfect continuous. |

## Números e limites

**Formas de `have/has been`** — Cambridge, *Present perfect continuous: form*:

| | afirmativa | negativa (plena) | negativa (curta) | interrogativa |
|---|---|---|---|---|
| `I, you, we, they` | `have been working` | `have not been working` | `haven't been working` | `Have … been working?` |
| `she, he, it` | `has been working` | `has not been working` | `hasn't been working` | `Has … been working?` |

- Contrações de sujeito + auxiliar aparecem nos exemplos da própria fonte: `I've been reading`, `He's been living`, `It's been snowing`, `She's been playing`. Atenção: `it's been` = `it has been`, não `it is been`.
- Interrogativa negativa: `Hasn't she been working?` / `Haven't they been working?` (formas curtas) e `Has she not been working?` / `Have they not been working?` (formas plenas) — Cambridge, mesma tabela.

**Ortografia do `-ing`** — Cambridge, *Present continuous: -ing form spelling* e *Verbs: basic forms*:

1. Regra geral: base + `-ing` — `deploy → deploying`, `fix → fixing`, `play → playing`, `do → doing`, `go → going`, `be → being`.
2. Verbo terminado em `-e`: cai o `-e` — `move → moving`, `merge → merging`, `come → coming`, `face → facing`.
3. Verbo terminado em vogal + uma consoante **com a última sílaba tônica**: dobra a consoante — `com**mit** → committing`, `pre**fer** → preferring`, `rub → rubbing`. Se a última sílaba **não** é tônica, não dobra — `**co**ver → covering`, `re**mem**ber → remembering`, `**vi**sit → visiting`, `de**ve**lop → developing`.
4. Verbo terminado em vogal + `-l`: dobra o `l` independentemente da tonicidade — `travel → travelling`, `control → controlling`. **Ortografia americana:** `traveling` (Cambridge registra a variante).
5. Consoante + `-y` não muda no `-ing`: `cry → crying`, `study → studying`, `retry → retrying` (Cambridge: "The `-y` ending does not change in the `-ing` form").

**`for` × `since`** — Cambridge, *For or since?* e *Present perfect simple: Time + for and since*; Oxford Learner's Dictionaries, *since* (preposition):

- `for` + **período de tempo**: `for two hours`, `for three days`, `for ages`, `for a week`.
- `since` + **ponto no tempo** no passado: `since 3pm`, `since Monday`, `since the deploy`, `since 2024`.
- Oxford marca `since` como "used with the present perfect or past perfect tense" e adverte: "Use `for`, not `since`, with a period of time".
- ❌ `since two hours` — Cambridge: "Not: *She's been on the phone since hours*".

**Verbos de estado excluídos do continuous** — British Council, *Stative verbs* (categorias e itens); Cambridge, *Present perfect simple or present perfect continuous?* (subconjunto explicitamente vetado); Oxford Learner's Dictionaries, *know* ("not used in the progressive tenses"):

- Pensamento/opinião: `agree, believe, doubt, guess, imagine, know, mean, recognise, remember, suspect, think, understand`
- Sentimento/emoção: `dislike, hate, like, love, prefer, want, wish`
- Sentidos/percepção: `appear, be, feel, hear, look, see, seem, smell, taste`
- Posse/medida: `belong, have, measure, own, possess, weigh`
- Ação pontual (categoria diferente, mesmo efeito prático): `start, stop, finish` — Cambridge: "not normally used with verbs that refer to actions that are completed at a single point in time".
- ⚠️ verificar: as fontes consultadas apresentam esses itens como **exemplos por categoria**, e não como lista fechada e exaustiva. Vários deles têm um segundo uso dinâmico que **aceita** o continuous (`have a meeting`, `see = meet`, `think = process thoughts`, `taste = act of tasting`) — British Council, *Stative verbs: verbs that are sometimes stative*; Cambridge, *Verbs: types*.

**Registro (dialeto)** — Cambridge, *Present perfect simple: American English*: em inglês americano o past simple é frequentemente usado em lugar do present perfect **simple**, especialmente com `already` e `yet`. ⚠️ verificar: a fonte faz essa observação para o present perfect **simple**; não encontrei declaração equivalente para o present perfect continuous.

## Frases prontas para o trabalho

1. **Abertura de incidente (Slack #incidents)** — `We've been seeing intermittent 504s on the checkout API since 3pm.`
   *Estamos vendo 504s intermitentes na API de checkout desde as 15h.*
2. **Status de investigação (daily/standup)** — `I've been debugging this race condition for two hours and I still can't reproduce it locally.`
   *Estou debugando essa race condition faz duas horas e ainda não consigo reproduzir localmente.*
3. **Resultado visível de atividade recente (post-mortem)** — `The logs are full because the retry loop has been running all night.`
   *Os logs estão cheios porque o loop de retry ficou rodando a noite toda.*
4. **Update de incidente** — `We've been monitoring the error rate since the rollback and it's back to baseline.`
   *Estamos monitorando a taxa de erro desde o rollback e ela voltou ao normal.*
5. **Pergunta de duração (canal de incidente)** — `How long has the queue been growing?`
   *Faz quanto tempo que a fila está crescendo?*
6. **Degradação gradual (revisão de observabilidade)** — `p99 latency has been creeping up for the last three days.`
   *A latência p99 vem subindo aos poucos nos últimos três dias.*
7. **Falha recorrente (relato repetido)** — `The nightly ETL job has been failing every night since the schema change.`
   *O job de ETL noturno está falhando toda noite desde a mudança de schema.*
8. **Ambiente instável (Slack)** — `Staging has been failing intermittently since we bumped the Node version.`
   *O staging está falhando de forma intermitente desde que subimos a versão do Node.*
9. **Alertas ausentes (incidente)** — `We haven't been getting any alerts, so the pager rules are probably misconfigured.`
   *Não estamos recebendo alerta nenhum, então as regras de plantão provavelmente estão mal configuradas.*
10. **Pair programming / debugging junto** — `Have you been watching the memory graphs? Heap usage has been climbing since the deploy.`
    *Você está acompanhando os gráficos de memória? O uso de heap vem subindo desde o deploy.*
11. **Cobrança de review (Slack)** — `I've been waiting on a review for this PR since Monday.`
    *Estou esperando review nesse PR desde segunda.*
12. **Trabalho em progresso (standup)** — `I've been pairing with Marina on the migration script all morning.`
    *Passei a manhã toda pareando com a Marina no script de migração.*
13. **RFC ainda em rascunho** — `I've been working on the RFC for the new auth flow — it's still a draft.`
    *Estou trabalhando na RFC do novo fluxo de auth — ainda é um rascunho.*
14. **Relato vindo do suporte** — `Customers have been reporting upload timeouts since this morning.`
    *Clientes vêm relatando timeouts de upload desde hoje de manhã.*
15. **Rollout em observação (RFC/status)** — `We've been running the new indexer in shadow mode for a week with no regressions.`
    *Estamos rodando o novo indexador em shadow mode há uma semana, sem regressões.*
16. **Arranjo temporário (entrevista técnica / contexto de time)** — `Our CI runner has been down since yesterday, so we've been running the suite locally.`
    *Nosso runner de CI está fora desde ontem, então estamos rodando a suíte localmente.*

## Pegadinhas

| ❌ ERRADO | ✅ CERTO | Por quê |
|---|---|---|
| `I've been fixing three bugs today.` | `I've fixed three bugs today.` | Quantidade concluída pede o simple: continuous diz *how long*, simple diz *how many* (British Council). |
| `I've been knowing about this bug since Monday.` | `I've known about this bug since Monday.` | `know` é stative e, segundo Oxford, "not used in the progressive tenses". |
| `I've been understanding the root cause now.` | `I understand the root cause now.` | `understand` é verbo de processo mental — Cambridge veta o continuous. |
| `We've been seeing timeouts since two hours.` | `We've been seeing timeouts for two hours.` | `since` marca ponto no tempo; período de tempo pede `for` (Cambridge, Oxford). |
| `I'm debugging this for two hours.` | `I've been debugging this for two hours.` | Calco do português ("estou debugando faz duas horas"): duração do passado até agora exige o perfect continuous. |
| `The deploy is running since 10am.` | `The deploy has been running since 10am.` | Mesmo erro com `since`: present continuous não liga o passado ao agora. |
| `How long are you investigating this?` | `How long have you been investigating this?` | `How long …?` sobre duração de atividade em curso usa present perfect continuous (Cambridge). |
| `Has the build been starting?` | `Has the build started?` | `start/stop/finish` são pontuais — Cambridge: "Not: *Has the concert been starting already?*". |
| `I've been finishing the migration.` | `I've finished the migration.` | Mesma regra: `finish` é pontual e o que se comunica é o resultado. |
| `We has been seeing errors.` | `We have been seeing errors.` | `has` só com `she/he/it` (Cambridge, tabela de formas). |
| `The job has being failing.` | `The job has been failing.` | A forma é `have/has` + **been** + `-ing`; `being` não entra aqui. |
| `I've been work on it all day.` | `I've been working on it all day.` | Falta o `-ing` no verbo principal. |
| `The cache has been invalidateing entries.` | `The cache has been invalidating entries.` | Verbo terminado em `-e` perde o `-e` antes de `-ing` (Cambridge). |
| `The worker has been retrying / *retriing* messages.` | `The worker has been retrying messages.` | Consoante + `-y` não muda no `-ing` (Cambridge). |
| `The consumer has been comiting offsets.` | `The consumer has been committing offsets.` | Última sílaba tônica + vogal e consoante única → dobra a consoante (`com**mit**`). |
| `We've been having three incidents this week.` | `We've had three incidents this week.` | `have` no sentido de posse/ocorrência contada é stative + quantidade concluída. |
| `I've been fixed the bug.` | `I've fixed the bug.` / `I've been fixing the bug.` | Mistura das duas estruturas: escolha `have + -ed` **ou** `have been + -ing`. |

## Checklist de domínio

- [ ] Escrevo a forma completa sem pensar: `have/has` + `been` + `-ing`, nas afirmativas, negativas (`haven't been`, `hasn't been`) e interrogativas (`Has it been …?`).
- [ ] Sei dizer em voz alta uma frase de incidente em curso com `since` e outra com `for`, sem trocar as duas.
- [ ] Sei justificar por que `We've been seeing timeouts since 3pm` é melhor que `We are seeing timeouts` num incident update.
- [ ] Decido em um segundo entre `I've fixed three bugs` e `I've been fixing bugs all day`, e sei nomear o critério (*how many* × *how long*).
- [ ] Explico um estado atual pela atividade recente: `the logs are full because … has been running all night`.
- [ ] Formulo e respondo `How long has …been …?` com `for` e com `since`.
- [ ] Reconheço na hora que `know, understand, believe, like, want, own, have (posse), hear, seem` não vão para o continuous, e sei a alternativa no simple.
- [ ] Não uso o continuous com `start`, `stop`, `finish`.
- [ ] Aplico as regras de `-ing` em verbos do dia a dia: `merge → merging`, `commit → committing`, `retry → retrying`, `deploy → deploying`, `roll back → rolling back`, `debug → debugging`.
- [ ] Sei que existem casos em que simple e continuous são equivalentes (`I've lived / I've been living here for 20 years`) e não travo procurando "a única correta".
