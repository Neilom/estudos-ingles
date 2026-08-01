# Exercícios — Fundamentos: formas verbais e aspecto

10 questões. Faça tudo antes de olhar o gabarito, que está no fim do arquivo.

---

## 1. Múltipla escolha — forma depois de auxiliar

Você está escrevendo a descrição de um PR. Qual alternativa está correta?

- **a)** `I have wrote the migration and I have ran it against a copy of prod.`
- **b)** `I have written the migration and I have run it against a copy of prod.`
- **c)** `I have written the migration and I have ran it against a copy of prod.`
- **d)** `I have wrote the migration and I have run it against a copy of prod.`

---

## 2. Múltipla escolha — qual auxiliar constrói o quê

Em qual par o auxiliar está construindo **voz passiva** (e não aspecto contínuo)?

- **a)** `The runner is deploying the service.`
- **b)** `The service is deployed by the runner.`
- **c)** `The runner has deployed the service.`
- **d)** `The runner does deploy the service.`

---

## 3. Complete a lacuna — aspecto no standup

Complete com a forma correta do verbo entre parênteses.

1. Right now CI ______________ (run) the integration suite.
2. The nightly job ______________ (run) at 02:00 UTC every day.
3. So far this sprint I ______________ (fix) four flaky tests.
4. The staging pod ______________ (restart) for about twenty minutes now.
5. By the time you read this, the rollback ______________ (finish).

---

## 4. Complete a lacuna — ortografia

Escreva a `-ing` form e o past simple de cada verbo. Todos são regulares.

| base | `-ing` form | past simple |
|---|---|---|
| stop | | |
| develop | | |
| deploy | | |
| retry | | |
| cache | | |
| control | | |

---

## 5. Corrija a frase — stative verbs

Todas as frases abaixo saíram de um code review. Cinco estão erradas. Corrija as erradas e marque as corretas com "OK".

1. `I am knowing why the test fails on CI only.`
2. `This helper belongs to the billing module, not to core.`
3. `Each response is containing a pagination cursor.`
4. `We are needing a rollback plan before Friday.`
5. `I'm not seeing the point of this abstraction.`
6. `This variable name means something else in the payments service.`
7. `The retry budget is depending on the circuit breaker state.`

---

## 6. Corrija a frase — auxiliar `do` e 3ª pessoa

Cada frase tem exatamente um erro. Corrija.

1. `Does the consumer retries on a 429?`
2. `He don't have a repro for the race condition.`
3. `Is the cron job runs every hour, or only on weekdays?`
4. `What does the reconciler? I couldn't find any docs.`
5. `The worker retry three times before it gives up.`

---

## 7. Múltipla escolha — `rise` / `raise` / `lose` / `loose`

Qual linha de post-mortem está totalmente correta?

- **a)** `The p99 raised to 4s and we lost about 3,000 messages.`
- **b)** `The p99 rose to 4s and we loosed about 3,000 messages.`
- **c)** `The p99 rose to 4s and we lost about 3,000 messages.`
- **d)** `The p99 raised to 4s and we loose about 3,000 messages.`

---

## 8. Múltipla escolha — ordem das palavras

Você quer dizer, num post-mortem, que o consumer vinha falhando desde sexta até o momento em que vocês descobriram. Qual forma está correta?

- **a)** `The consumer had been failing silently since Friday.`
- **b)** `The consumer had failing been silently since Friday.`
- **c)** `The consumer has been failed silently since Friday.`
- **d)** `The consumer was been failing silently since Friday.`

---

## 9. Traduza PT → EN

1. (standup) "Terminei o handler de webhook ontem e já abri o PR."
2. (Slack) "Vou fazer deploy em produção em dez minutos."
3. (code review) "Isso quebra a API pública — a gente precisa de uma flag."
4. (incidente) "A taxa de erro subiu de 0,2% para 14% às 03:12 UTC."
5. (docs) "A imagem é construída no CI e enviada para o ECR pelo workflow de release."
6. (incidente) "O pool de conexões nunca era encerrado no SIGTERM."

---

## 10. Múltipla escolha — verbos que mudam de sentido

Complete: você quer avisar no Slack que vai ter uma reunião com o tech lead hoje para discutir o design.

- **a)** `I have a meeting with the tech lead today.`
- **b)** `I'm having a meeting with the tech lead today.`
- **c)** As duas estão gramaticalmente possíveis, mas significam coisas diferentes.
- **d)** `I am having a meeting` está errado, porque `have` é stative.

---
---

# Gabarito comentado

## 1. → **b)**

`I have written the migration and I have run it against a copy of prod.`

Depois do auxiliar `have` vem **past participle**, nunca past simple.

- `write` → past simple `wrote`, past participle `written`.
- `run` → past simple `ran`, past participle **`run`** (igual à base form).

Por que as outras falham:
- **a)** dois erros: `wrote` e `ran` são past simple.
- **c)** acertou `written`, errou `ran` — o participle de `run` é `run`. Essa é a pegadinha real, porque `have run` "parece" errado para quem fala português.
- **d)** acertou `run`, errou `wrote`.

## 2. → **b)**

`be` aparece em **a)** e **b)**, mas com formas diferentes:
- **a)** `is deploying` = `be` + `-ing` form → aspecto **continuous**. O runner é quem age.
- **b)** `is deployed` = `be` + **past participle** → **voz passiva**. O serviço recebe a ação.
- **c)** `has deployed` = `have` + past participle → aspecto **perfect**, não passiva.
- **d)** `does deploy` = auxiliar `do` enfático + base form. Nem passiva nem aspecto.

Regra a levar: o auxiliar `be` sozinho não decide nada — quem decide é a forma que vem depois dele.

## 3.

1. `is running` — em progresso no momento da fala → present continuous.
2. `runs` — rotina permanente do sistema → present simple, 3ª pessoa com `-s`.
3. `have fixed` — período que vai até agora ("so far this sprint") → present perfect. `I fixed` seria errado aqui porque o sprint não terminou.
4. `has been restarting` — duração de atividade até agora ("for about twenty minutes now") → present perfect continuous, na ordem `has` → `been` → `-ing`.
5. `will have finished` — evento concluído antes de um ponto no futuro → future perfect: `will` + `have` + past participle.

Erros comuns: usar `is running` no item 2 (transforma um fato do sistema em algo temporário) e `has restarted` no item 4 (isso conta **quantas vezes**, não **por quanto tempo**).

## 4.

| base | `-ing` form | past simple | regra |
|---|---|---|---|
| stop | **stopping** | **stopped** | vogal + consoante única, sílaba tônica → dobra |
| develop | **developing** | **developed** | última sílaba **átona** → **não** dobra |
| deploy | **deploying** | **deployed** | vogal + `y` → nada muda |
| retry | **retrying** | **retried** | consoante + `y`: `-y` fica no `-ing`, vira `-ied` no passado |
| cache | **caching** | **cached** | base em `-e`: tira o `-e` no `-ing`, acrescenta só `-d` no passado |
| control | **controlling** | **controlled** | vogal + `l` → dobra (BrE e AmE aqui coincidem, porque a sílaba é tônica) |

Armadilha clássica: escrever `developping` por analogia com `stopping`. O que decide é a **tonicidade da última sílaba** — `stop` é monossílabo tônico, `de-VE-lop` tem a última sílaba átona.

## 5.

1. ❌ → `I **know** why the test fails on CI only.` — `know` é stative.
2. **OK** — `belongs` no present simple é exatamente o correto.
3. ❌ → `Each response **contains** a pagination cursor.` — `contain` é stative (qualidade permanente).
4. ❌ → `We **need** a rollback plan before Friday.` — `need` no sentido de necessidade não vai em continuous.
5. ⚠️ **Tecnicamente irregular, mas aceito em conversa informal.** `see` no sentido de "perceber/entender" é stative: a forma segura é `I **don't see** the point of this abstraction.` `I'm not seeing` circula em fala informal, mas em code review escrito prefira o simple.
6. **OK** — `mean` é stative e está no present simple.
7. ❌ → `The retry budget **depends** on the circuit breaker state.`

Padrão a memorizar: se o verbo descreve **como as coisas são**, não **o que está acontecendo**, use simple.

## 6.

1. `Does the consumer **retry** on a 429?` — depois de `does` vem **base form**. O `-s` já está no auxiliar; não se marca duas vezes.
2. `He **doesn't** have a repro for the race condition.` — 3ª pessoa do singular exige `doesn't`, não `don't`. Note que `have` aqui é **verbo principal**, e é justamente por isso que precisa do auxiliar `do`.
3. `**Does** the cron job **run** every hour, or only on weekdays?` — não se usa `be` para fazer pergunta em present simple. `Is the cron job running?` também seria correto, mas com outro sentido (agora, não em geral).
4. `What does the reconciler **do**?` — quando `do` é verbo principal, ele tem que aparecer, além do auxiliar `does`. `*What does the reconciler?` é exatamente o erro que o Cambridge marca.
5. `The worker **retries** three times before it gives up.` — concordância: sujeito 3ª pessoa do singular no present simple leva `-s`.

## 7. → **c)**

`The p99 **rose** to 4s and we **lost** about 3,000 messages.`

- `rise / rose / risen` é intransitivo: algo sobe por si. `raise / raised / raised` é transitivo e exige objeto (`we raised the timeout`). Como `the p99` sobe sozinho, é `rose`.
- `lose / lost / lost` é o verbo. `loose` é **adjetivo** ("solto", "frouxo") e não tem forma `*loosed` nesse sentido.

Por que as outras falham: **a)** e **d)** usam `raised` sem objeto; **b)** e **d)** confundem `lose` com `loose`.

## 8. → **a)**

Duração até um ponto **no passado** → past perfect continuous, e a ordem é rígida: `had` → `been` → `-ing form`.

- **b)** ordem quebrada; `been` nunca sai de trás do `had`.
- **c)** dois problemas: `has` ancora em **agora**, mas o enunciado ancora num momento passado; e `been failed` é passiva (`be` + past participle), não continuous — o consumer estava falhando, não sendo falhado.
- **d)** `was been` não existe. O aspecto perfect é construído com `have`, nunca com `be`.

## 9. Traduções de referência

1. `I finished the webhook handler yesterday and I've already opened the PR.`
   Duas metades com aspectos diferentes de propósito: `yesterday` datou o evento → past simple; o PR aberto é resultado que ainda vale → present perfect. `*Yesterday I have finished` está errado, porque present perfect não aceita tempo passado específico.
2. `I'm deploying to prod in ten minutes.`
   Present continuous para arranjo já decidido. `I will deploy` também é compreensível, mas soa como decisão tomada no momento da fala.
3. `This breaks the public API — we need a flag.`
   `breaks` no present simple porque é uma propriedade do código, não algo em progresso. `need` é stative: nunca `*we are needing`.
4. `Error rate rose from 0.2% to 14% at 03:12 UTC.`
   Past simple com hora específica. `rose`, não `raised` (sem objeto). Aceitável também: `The error rate went from 0.2% to 14%`.
5. `The image is built on CI and pushed to ECR by the release workflow.`
   Voz passiva dupla: `is built` e `(is) pushed`, os dois com `be` + past participle. `built`, não `build` — `build` é irregular. Note que o segundo `is` pode ser omitido porque é o mesmo auxiliar.
6. `The connection pool was never shut down on SIGTERM.`
   Passiva no passado. `shut` é irregular com as três formas iguais: `shut / shut / shut`. `*was never shutted down` não existe.

## 10. → **c)**

As duas frases são gramaticais e significam coisas diferentes — é exatamente o caso de verbo com sentido de estado e de ação que o Cambridge documenta:

- `I **have** a meeting` — `have` no sentido de possuir/ter na agenda: estado, forma simple.
- `I**'m having** a meeting` — `have` no sentido de **realizar** a reunião: ação, aceita continuous. O exemplo do Cambridge é literalmente `We're having a meeting to discuss it`.

Por que as outras falham:
- **a)** e **b)** não estão erradas, mas escolher só uma ignora o contraste, que é o ponto da questão.
- **d)** é a afirmação falsa mais tentadora. `have` é stative **num** dos seus sentidos (posse), não em todos. Compare com `We have two replicas` (posse, simple obrigatório) e `We're having trouble with the pool` (ação, continuous natural).
