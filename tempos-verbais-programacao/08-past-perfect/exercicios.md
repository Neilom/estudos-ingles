# Exercícios - past perfect simple e past perfect continuous

10 questões. Gabarito comentado no fim do arquivo.

---

## 1. Múltipla escolha - timeline de post-mortem

Você está escrevendo a seção *Timeline* de um post-mortem. Complete:

> At 03:04 we restarted the consumer. By then, the dead-letter queue ______ 40,000 messages.

a) received
b) had received
c) has received
d) had been receiving

---

## 2. Completar a lacuna - duração antes do evento passado

Preencha com a forma correta de `retry`:

> Nobody looked at the dashboard until Monday morning. The import job ______ (retry) for almost eleven hours by then.

---

## 3. Corrigir a frase errada - evento único

A frase abaixo apareceu na seção *Background* de um RCA. Corrija-a e explique em uma linha:

> We had migrated the billing service to Postgres in 2019.

(contexto: é um fato isolado sobre a história do serviço, não comparado com nenhum outro evento passado)

---

## 4. Múltipla escolha - past perfect simple x continuous

Escolha a opção que enfatiza a **duração** da atividade:

> The memory graph looked strange because the worker ______ the same payload over and over.

a) had processed
b) had been processing
c) processed
d) has been processing

---

## 5. Corrigir a frase errada - verbo de estado

Corrija a frase de retrospectiva:

> We'd been knowing about the connection leak since the January load test, but it wasn't prioritised.

---

## 6. Completar a lacuna - posição de advérbio

Reescreva colocando `already` na posição correta:

> When the on-call engineer opened the runbook, the primary ______ (fail over / already).

---

## 7. Múltipla escolha - past perfect x past simple

Qual frase diz que a **queda do consumer veio antes** do deploy terminar?

a) *The consumer crashed when the deploy finished.*
b) *The consumer had crashed before the deploy finished.*
c) *The consumer was crashing when the deploy finished.*
d) *The consumer has crashed before the deploy finished.*

---

## 8. Traduzir PT → EN - reported speech

> Ela disse na retrospectiva que o alerta tinha sido silenciado desde a migração, então ninguém foi acionado.

---

## 9. Traduzir PT → EN - 3rd conditional (action item)

> Se tivéssemos rodado a migração num dataset do tamanho de produção, teríamos percebido a contenção de lock em staging.

---

## 10. Corrigir a frase errada - contração `'d`

Corrija as duas ocorrências de `'d` nesta frase de comentário de PR:

> If we'd add a retry budget earlier, we'd caught this in the load test.

---
---

# Gabarito comentado

## 1. Resposta: **b) had received**

O ponto de referência é 03:04, um momento do passado ("By then"), e a chegada das mensagens é anterior a ele: past perfect simple. É exatamente o padrão de `by the time` / `by then` descrito em Cambridge, *By* (`the man had died by the time the ambulance arrived`).

- **a) received** (past simple) coloca os dois eventos no mesmo plano e perde a informação de que a fila já estava naquele estado *antes* do restart.
- **c) has received** move o ponto de referência para o agora (present perfect). Numa timeline datada de post-mortem isso está errado: o intervalo termina em 03:04, não no momento da escrita (Cambridge: *time up to then* vs. *time up to now*).
- **d) had been receiving** é gramatical, mas muda o sentido: enfatiza a atividade em curso, não o total acumulado. Com um número fechado (40,000 messages) o natural é o simple, que enfatiza a conclusão/resultado (Cambridge, *Past perfect simple or past perfect continuous?*).

## 2. Resposta: **had been retrying**

`for almost eleven hours` é duração acumulada até um ponto do passado ("by then" = Monday morning): past perfect continuous, o mesmo padrão de `Everything was wet. It had been raining for hours.` (British Council, *Perfect aspect*).

- `had retried` diria "tinha feito retry" enfatizando a conclusão, e soa estranho com `for almost eleven hours` quando a intenção é a duração.
- `was retrying` (past continuous) descreveria a ação em andamento naquele momento, sem carregar as onze horas anteriores.

## 3. Resposta: **We migrated the billing service to Postgres in 2019.**

Explicação: é um evento único no passado, sem segundo ponto de referência passado, então é past simple. Antiguidade não pede past perfect - British Council, *Past perfect*: `The Romans spoke Latin.` (NÃO `The Romans had spoken Latin.`).

Observação: o past perfect voltaria a ser correto se houvesse um segundo ponto no passado. Ex.: *By the time the incident happened, we had already migrated the billing service to Postgres.*

## 4. Resposta: **b) had been processing**

O past perfect continuous foca na atividade e na duração e sugere ação em curso/repetida até aquele ponto do passado (Cambridge, *Past perfect continuous*; *Past perfect simple or past perfect continuous?* - `I'd been waiting an hour for the bus` foca na duração).

- **a) had processed** enfatiza a conclusão da ação, o oposto do que se pede.
- **c) processed** não estabelece a relação de anterioridade com `looked`.
- **d) has been processing** usa o presente como ponto de referência; aqui o ponto é `looked`, no passado.

## 5. Resposta: **We'd known about the connection leak since the January load test, but it wasn't prioritised.**

`know` é verbo de estado e não é usado na forma contínua: Cambridge, *Past perfect simple or past perfect continuous?* traz literalmente `We'd known for a long time that the company was going to close.` / NÃO `We'd been knowing...`. British Council reforça: `Up until that moment, I'd never believed in astrology` (NÃO `been believing`).

Note que `since the January load test` continua perfeitamente correto: `for` e `since` são comuns com o past perfect simple também (British Council: `I had worked there for ten years`).

## 6. Resposta: **the primary had already failed over**

Frase completa: *When the on-call engineer opened the runbook, the primary had already failed over.*

`already` vai na mid position, depois do primeiro auxiliar (`had`) e antes do particípio: Cambridge, *Already* - `His family had already heard the news.`

Erros a evitar:
- `had failed over already` no meio da oração seguido de complemento, ou `had already the primary failed over`: `already` nunca separa verbo e objeto (Cambridge, *Already*).
- `the primary already failed over` (past simple com `already`): Cambridge, *Already: typical errors*, marca isso como erro típico em inglês britânico padrão, embora registre que se ouve falantes de inglês americano usando `already` com past simple.

## 7. Resposta: **b) The consumer had crashed before the deploy finished.**

Past perfect (evento anterior) + past simple (evento posterior) é exatamente o recurso para ordenar dois eventos passados: British Council, *Past perfect* - `When the police arrived, the thief had escaped.`

- **a)** past simple + past simple indica simultaneidade ou reação imediata, não anterioridade (Cambridge, *Past perfect simple or past simple?* - `The music started when the curtains opened`).
- **c)** past continuous descreve a queda em andamento no momento em que o deploy terminou, não antes dele.
- **d)** `has crashed` é present perfect: ponto de referência é o agora, o que não combina com `before the deploy finished`, uma referência passada.

## 8. Resposta sugerida: **She said in the retro that the alert had been muted since the migration, so nobody got paged.**

- `disse que ... tinha sido silenciado` → backshift: o verbo de relato está no passado (`said`), então o past simple/present perfect original vira past perfect (Cambridge, *Reported speech*: `past simple → past perfect simple`).
- `had been muted` é past perfect na voz passiva (`had been` + past participle), que não deve ser confundido com o past perfect continuous (`had been` + -ing).
- `so nobody got paged` fica em past simple: é a consequência dentro do próprio plano narrativo do incidente, não um evento anterior a ele.
- Variante aceitável: *She said the alert had been muted ever since the migration, so nobody was paged.*

## 9. Resposta sugerida: **If we had run the migration against a production-sized dataset, we would have noticed the lock contention in staging.**

- Cláusula `if` com past perfect: obrigatório no 3rd conditional (Cambridge, *Past perfect simple*: `I would have helped to paint the house if you'd asked me.`).
- Cláusula principal com `would have` + past participle. **Não** se usa past perfect na principal: Cambridge avisa `If we had seen you walking, we would have stopped` / NÃO `...we had stopped`.
- Contraída também é correta: *If we'd run the migration...*.

## 10. Resposta: **If we had added a retry budget earlier, we would have caught this in the load test.**

Os dois `'d` estavam errados por motivos opostos:

- `we'd add` foi lido como `we would add`, porque `'d` + infinitivo sem `to` é `would`. Na cláusula `if` do 3rd conditional o necessário é `had` + past participle: `we'd added` / `we had added`.
- `we'd caught` foi construído como `had` + participle, mas a cláusula principal precisa de `would have` + participle: `we would have caught` / `we'd have caught`.

Fonte da ambiguidade: Cambridge, *Contractions* - `'d = had and would`. A leitura se resolve pelo que vem depois: `'d` + past participle = `had`; `'d` + infinitivo = `would`; `'d have` + participle = `would have`.
