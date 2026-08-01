# Exercícios — Present perfect continuous

10 questões. Gabarito comentado no fim do arquivo.

---

### 1. Múltipla escolha — abertura de incidente

São 15h20. Os timeouts começaram às 15h e continuam. Você vai escrever a primeira mensagem no canal `#incidents`. Qual frase usar?

- **a)** `We see timeouts on the payments API since 3pm.`
- **b)** `We are seeing timeouts on the payments API since 3pm.`
- **c)** `We've been seeing timeouts on the payments API since 3pm.`
- **d)** `We've seen three timeouts on the payments API since 3pm.`

---

### 2. Completar a lacuna — duração da investigação

No daily, você está no meio de um bug difícil:

> `I ______ (debug) this race condition ______ two hours and I still can't reproduce it locally.`

---

### 3. Corrigir a frase errada — quantidade concluída

Um colega escreveu no changelog da sprint:

> `I've been fixing three flaky tests in the checkout suite.`

Corrija e explique em uma linha qual regra foi violada.

---

### 4. Múltipla escolha — evidência visível no post-mortem

Você precisa explicar, no post-mortem, por que o volume de logs explodiu durante a noite. A causa (o loop de retry) parou às 6h, quando o rollback foi aplicado.

- **a)** `The logs are full because the retry loop has been running all night.`
- **b)** `The logs are full because the retry loop is running all night.`
- **c)** `The logs are full because the retry loop runs all night.`
- **d)** `The logs are full because the retry loop has been ran all night.`

---

### 5. Completar a lacuna — pergunta de duração no canal de incidente

> A: `How long ______ the consumer lag ______ (grow)?`
> B: `______ about forty minutes.`

---

### 6. Corrigir a frase errada — verbo de estado

Em um comentário de code review:

> `I've been knowing about this edge case since the first version of the parser.`

Corrija a frase.

---

### 7. Traduzir PT → EN — status de RFC

> "Estou trabalhando na RFC do novo fluxo de autenticação desde segunda — ainda é um rascunho."

---

### 8. Traduzir PT → EN — falha recorrente

> "O job noturno está falhando toda noite desde a mudança de schema."

---

### 9. Múltipla escolha — processo x resultado no standup

Você começou a migração ontem, avançou hoje de manhã, e ela **não** está concluída. O que dizer no standup?

- **a)** `I've finished the database migration.`
- **b)** `I've been working on the database migration since yesterday.`
- **c)** `I've been finishing the database migration since yesterday.`
- **d)** `I work on the database migration since yesterday.`

---

### 10. Corrigir a frase errada — ortografia e estrutura

Três frases de um mesmo incident update. Corrija cada uma:

- **a)** `The worker has being retriing the same message for an hour.`
- **b)** `The consumer has been comiting offsets out of order since 2am.`
- **c)** `We has been monitoring the error rate since the rollback.`

---
---

## Gabarito comentado

### 1. Resposta: **c)** `We've been seeing timeouts on the payments API since 3pm.`

A atividade começou em um ponto do passado (`3pm`) e continua agora, com ênfase na duração — uso central do present perfect continuous (Cambridge, *One continuing event*).

- **a)** ❌ Present simple com `since` não liga o passado ao presente; `we see` descreve rotina/fato geral. O inglês exige o aspecto perfeito para "desde X até agora".
- **b)** ❌ Erro típico de falante de português ("estamos vendo desde as 15h"). O present continuous cobre o momento da fala (Cambridge: *events at the time of speaking*), não a duração desde um ponto passado.
- **d)** ❌ Gramaticalmente correta, mas responde a outra pergunta: `three timeouts` é quantidade concluída (*how many*), então relata contagem, não um problema em curso. Como abertura de incidente, subnotifica o que está acontecendo agora.

### 2. Resposta: `I've been debugging this race condition for two hours …`

- `have been + -ing` porque a atividade começou no passado e segue em curso.
- `for`, não `since`: `two hours` é **período** de tempo (Cambridge, *For or since?*; Oxford: "Use `for`, not `since`, with a period of time").
- Ortografia: de**bug** termina em vogal + consoante única com última sílaba tônica → dobra a consoante: `debugging` (Cambridge, regras do `-ing`).
- ❌ `I'm debugging this for two hours` e ❌ `I debug this for two hours` são os dois calcos mais comuns do português.

### 3. Resposta: `I've fixed three flaky tests in the checkout suite.`

Regra violada: quantidade concluída pede o present perfect **simple**. O British Council resume assim: o simple "says how many" (`She's read ten books this summer`), o continuous "says how long" (`She's been reading that book all day`).

- Se o objetivo fosse enfatizar o esforço sem contar itens, a alternativa correta seria `I've been fixing flaky tests all week` — sem o numeral.

### 4. Resposta: **a)** `… the retry loop has been running all night.`

É o uso de *recent past activity* do Cambridge: atividade terminada no passado recente, sem tempo específico, cujo **resultado é visível agora** ("I've just been cleaning the car" → o carro está molhado e limpo). Aqui: os logs estão cheios agora.

- **b)** ❌ `is running all night` mistura present continuous com um período fechado da noite passada; e a atividade já parou às 6h.
- **c)** ❌ `runs all night` descreve rotina permanente do sistema, não o que aconteceu neste incidente.
- **d)** ❌ `has been ran` é forma inexistente: depois de `been` vem a forma em `-ing`, não o particípio passado.

### 5. Resposta: A: `How long has the consumer lag been growing?` B: `For about forty minutes.`

- `How long …?` + present perfect continuous é a construção que Cambridge dá para perguntar sobre a duração de uma atividade ("How long have you been waiting for me?").
- `has` porque o sujeito (`the consumer lag`) é terceira pessoa do singular.
- Na resposta, `for` + período (`about forty minutes`). Resposta curta com `for` é o padrão do exemplo da fonte ("About ten minutes").
- ❌ `How long are you growing…` / ❌ `How long is the lag growing?` perdem a ligação passado → agora.

### 6. Resposta: `I've known about this edge case since the first version of the parser.`

`know` é stative verb: o Oxford Learner's Dictionaries marca explicitamente "not used in the progressive tenses", e o Cambridge veta o continuous com verbos de processo mental (`know, like, understand, believe`), com o contraexemplo "Not: *They haven't been knowing each other for very long*".

- `since the first version of the parser` está correto: é um **ponto** no tempo, não um período.
- Alternativa igualmente válida: `I've known about this edge case since we shipped the first parser.`

### 7. Resposta: `I've been working on the RFC for the new auth flow since Monday — it's still a draft.`

- Atividade única em curso desde um ponto do passado → present perfect continuous com `since`.
- O continuous é o que comunica "não terminei": trocar por `I've written the RFC` afirmaria que está pronta (Cambridge: "I've written the Politics essay" = evento concluído).
- ❌ `I'm working on the RFC since Monday` — present continuous não aceita essa ancoragem no passado.

### 8. Resposta: `The nightly job has been failing every night since the schema change.`

- Uso de *repeated continuing events*: atividade repetida que começou num momento do passado e continua se repetindo (Cambridge; British Council: "They've been playing tennis every Sunday for years").
- `has` (terceira pessoa) + `been` + `failing`.
- ❌ `The nightly job fails every night since the schema change` — present simple descreveria comportamento normal e permanente do sistema, não uma regressão iniciada em um ponto do tempo.
- ❌ `has been failed` — depois de `been` vem `-ing`.

### 9. Resposta: **b)** `I've been working on the database migration since yesterday.`

Foco na atividade em andamento, que pode continuar — exatamente o contraste que o British Council descreve ("Describes an activity which may continue").

- **a)** ❌ Falso: `I've finished` afirma conclusão, e a migração não terminou.
- **c)** ❌ `finish` é verbo de ação pontual; Cambridge adverte que o present perfect continuous "não é normalmente usado" com `start, stop, finish` ("Not: *Has the concert been starting already?*").
- **d)** ❌ Present simple com `since` não expressa a duração do passado até agora.

### 10. Respostas:

- **a)** `The worker has been retrying the same message for an hour.`
  Dois erros: `has being` → `has been` (a estrutura é `have/has` + **been** + `-ing`); e `retriing` → `retrying`, porque consoante + `-y` **não** muda antes de `-ing` (Cambridge: "The `-y` ending does not change in the `-ing` form", `cry → crying`).
- **b)** `The consumer has been committing offsets out of order since 2am.`
  `com**mit**` termina em vogal + consoante única com a última sílaba tônica → dobra a consoante: `committing` (Cambridge dá exatamente este par: `commit → committing`).
- **c)** `We have been monitoring the error rate since the rollback.`
  `has` só com `she/he/it`; com `we` o auxiliar é `have` (Cambridge, tabela de formas do present perfect continuous). A contração `We've been monitoring …` também está correta.
