# Exercícios — Futuro II (future continuous, future perfect, future perfect continuous)

Responda sem olhar o gabarito, que está no fim do arquivo.

---

## 1. Múltipla escolha — compromisso de sprint

Você está fechando o planning e quer dizer que, na sexta, a migração de todos os tenants **já estará concluída**. Qual frase escrever no ticket?

a) `By Friday we will migrate all the tenants.`
b) `By Friday we will have migrated all the tenants.`
c) `Until Friday we will have migrated all the tenants.`
d) `By Friday we will have been migrating all the tenants.`

---

## 2. Múltipla escolha — janela de manutenção

Aviso no Slack sobre o que estará acontecendo entre 02:00 e 02:30 de amanhã:

a) `Tomorrow from 02:00 to 02:30 I will run the migration and writes will be rejected.`
b) `Tomorrow from 02:00 to 02:30 I'll be running the migration and writes will be rejected.`
c) `Tomorrow from 02:00 to 02:30 I will have run the migration and writes will be rejected.`
d) `Tomorrow from 02:00 to 02:30 I am running the migration and writes are being rejected.`

---

## 3. Complete a lacuna — `by the time`

Comentário de code review:

`By the time the worker ________ (retry), the presigned URL ________ (expire).`

---

## 4. Complete a lacuna — duração acumulada

Fala de entrevista técnica:

`By the end of this quarter I ________ (work) with distributed systems for five years.`

---

## 5. Complete a lacuna — `by` ou `until`?

Escolha a preposição correta em cada frase de comunicação de incidente:

1. `The service will be back within SLA ________ 10:00.`
2. `The write endpoint will stay disabled ________ the backfill finishes.`
3. `All rollback plans must be attached to the RFC ________ Wednesday.`

---

## 6. Corrija a frase errada — subordinada temporal

`By the time we will deploy the hotfix, the incident channel will have been archived.`

---

## 7. Corrija a frase errada — SLA

`The migration will be finished until 9 pm, so the dashboard will have updated until then.`

---

## 8. Corrija a frase errada — duração

`Next month this consumer will have been processing events since six months.`

---

## 9. Traduza PT → EN

1. "Amanhã eu não vou estar mexendo no serviço de billing — vou estar pareando com a Ana no refactor do auth." *(daily)*
2. "Até o fim da sprint teremos removido a feature flag." *(changelog)*
3. "O token não vai ter expirado até lá?" *(code review, pergunta negativa-interrogativa)*

---

## 10. Múltipla escolha — simple ou continuous no perfect?

Retrospectiva de time. Qual é a melhor escolha para cada frase?

**A.** "No fim de dezembro esse serviço vai completar um ano rodando em produção."
i) `By the end of December this service will have run in production for a year.`
ii) `By the end of December this service will have been running in production for a year.`

**B.** "Até dezembro a gente vai ter processado todos os eventos do backlog."
i) `By December we'll have processed every event in the backlog.`
ii) `By December we'll have been processing every event in the backlog.`

---
---

# Gabarito comentado

## 1. Resposta: **b**

`By Friday we will have migrated all the tenants.` O future perfect (`will have + past participle`) é a forma de conclusão antes de um prazo — o Cambridge descreve exatamente esse uso ("events finished by a certain time in the future", com time phrase do tipo `by tomorrow`).

- **a** errada no sentido: `will migrate` só diz que a migração acontece (na sexta ou em algum momento), sem a ideia de "já estará pronta até sexta".
- **c** errada: prazo em inglês é `by`, não `until` — o Cambridge lista isso como erro típico ("All applications must be received **by** Friday". *Not: until Friday*).
- **d** muda o sentido: `will have been migrating` enfatiza a duração da atividade, sugerindo que na sexta ainda estaremos migrando há um tempo — não que terminamos.

## 2. Resposta: **b**

Future continuous para ação temporária **em andamento** num momento futuro específico (Cambridge: "temporary actions and events that will be in progress at a particular time in the future").

- **a** com `will run` descreve o evento como um todo, sem foco na janela em curso; funciona pior como aviso de "durante esse intervalo estará acontecendo".
- **c** inverte o tempo: `will have run` diz que às 02:00 a migração **já terá terminado**, o que contradiz o aviso.
- **d** usa present continuous com valor futuro (plano/arranjo) e depois present continuous puro para as escritas; como aviso de "estará em curso naquele intervalo" o future continuous é a forma que marca isso explicitamente.

## 3. Resposta: `By the time the worker **retries**, the presigned URL **will have expired**.`

A oração de `by the time` vai no **presente** (`retries`), e o futuro fica na oração principal. Cambridge, verbete *By*: "**By the time** you wake up, I'll have finished work! *Not: By the time you will wake up…*" — e a regra geral em *Conjunctions: time*: não se usa `will` depois de conjunção que se refere a tempo futuro.

Também aceitável: `by the time the worker has retried` (present perfect), com nuance de ação completada antes.

## 4. Resposta: `By the end of this quarter I **will have been working** with distributed systems for five years.`

Duração acumulada até um ponto futuro = future perfect continuous, quase sempre com `for + período`. Cambridge: "I will have been studying English for three years by the end of this course."

- `will work` estaria errado (não expressa acumulação até um ponto).
- `will have worked` é gramatical e aparece no Cambridge com `for` ("Next month I will have worked for the company for six years"), mas o continuous é o que **enfatiza a duração** da atividade, que é o ponto da frase numa entrevista.
- `since five years` é erro: `since` marca ponto de partida (`since 2021`), `for` marca duração.

## 5. Respostas: 1. `by` — 2. `until` — 3. `by`

1. Prazo/limite máximo → `by 10:00`. Cambridge, *Until*: "We use `by`, not `until`, to talk about something that will happen before a particular time or deadline. *Not: The movie will be finished until/till 9 pm.*"
2. Situação que **continua** até um limite → `until the backfill finishes`. Repare no presente `finishes`: depois de `until`, formas do presente para referência futura (Cambridge, *Until*).
3. Prazo de entrega → `by Wednesday`, exatamente o caso do "typical error" do Cambridge ("All applications must be received by Friday").

## 6. Correção: `By the time we **deploy** the hotfix, the incident channel will have been archived.`

O erro é `will` dentro da subordinada temporal. `by the time` equivale a 'when' e pede presente simple (ou present perfect). O future perfect fica na oração principal, que é justamente onde ele está — essa parte da frase já estava certa.

## 7. Correção: `The migration will be finished **by** 9 pm, so the dashboard will have updated **by then**.`

Dois erros de `until` como prazo. `until` significa "up to (the time that)" e serve para duração; prazo é `by`. E "até lá" com sentido de prazo é `by then` (`by` + `then` = 'at that time', que o Cambridge documenta como válido tanto para passado quanto para futuro).

Se a intenção fosse duração, a frase seria outra: `The write endpoint will stay read-only until 9 pm.`

## 8. Correção: `Next month this consumer will have been processing events **for** six months.`

`since` introduz o **ponto de partida** (`since February`, `since the last release`); `for` introduz a **duração** (`for six months`). Cambridge, *Future perfect continuous*: "she will have been living in France **for a year**".

Alternativa igualmente correta: `…will have been processing events since February.`

## 9. Respostas modelo

1. `Tomorrow I won't be working on the billing service — I'll be pairing with Ana on the auth refactor.`
   Future continuous nas duas orações (o que estará/não estará em curso amanhã). Negativa: `won't be working`. Errado seria *"I don't will work"* ou *"I will not working"* (falta o `be`).
2. `By the end of the sprint we'll have removed the feature flag.`
   Prazo → `by`; conclusão antes do prazo → `will have + participle`. Errado: *"until the end of the sprint"* (prazo não usa `until`) e *"we'll have remove"* (depois de `have` vem particípio).
3. `Won't the token have expired by then?`
   Negativa-interrogativa com `won't` — o Cambridge registra essa forma como mais comum que `Will the token not have expired…?`. A ordem é `Won't + sujeito + have + participle`.

## 10. Respostas: **A → ii**, **B → i**

- **A**: o ponto é a **duração** ("um ano rodando"), então future perfect continuous (`will have been running … for a year`). A opção **i** (`will have run`) não está agramatical, mas perde a ênfase na duração continuada e soa como "terá rodado (e talvez parado)".
- **B**: o ponto é o **resultado concluído** (todos os eventos processados), então future perfect simple. A opção **ii** (`will have been processing every event`) é estranha: o continuous descreve atividade em curso/duração, e não combina com um objeto que expressa totalidade concluída (`every event in the backlog`).

**Regra de bolso:** "quanto já foi feito?" → `will have + participle`. "Há quanto tempo isso vem acontecendo?" → `will have been + -ing` + `for`.
