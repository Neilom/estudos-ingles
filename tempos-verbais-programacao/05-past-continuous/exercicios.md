# Exercícios — Past continuous

10 questões. Tipos: múltipla escolha (MC), completar a lacuna, corrigir a frase errada e
traduzir PT→EN. Gabarito comentado no fim do arquivo.

---

## 1. Múltipla escolha — ação interrompida

Você está escrevendo a timeline de um post-mortem. Complete:

> "I ______ the payment worker when PagerDuty ______."

- a) `was debugging` / `was firing`
- b) `debugged` / `fired`
- c) `was debugging` / `fired`
- d) `debugged` / `was firing`

---

## 2. Completar a lacuna — cenário de fundo

Seção "Timeline" de um RCA. Use o past continuous do verbo entre parênteses:

> "At 14:00 the cluster ______ (still / drain) connections, and the load balancer
> ______ (not / route) new traffic to the healthy pods yet."

---

## 3. Corrigir a frase errada — code review em inglês

> ❌ "While the alert was firing, I was reading the stack trace."

Reescreva mantendo o sentido "o alerta disparou (num ponto) enquanto eu lia o stack trace".

---

## 4. Múltipla escolha — `when` x `while`

Qual frase está gramaticalmente correta para descrever "o build quebrou durante a minha revisão do PR"?

- a) `While the build broke, I was reviewing the PR.`
- b) `The build broke while I was reviewing the PR.`
- c) `While the build was breaking, I reviewed the PR.`
- d) `The build was breaking when I was reviewing the PR.`

---

## 5. Completar a lacuna — ortografia do `-ing`

Complete com o past continuous, prestando atenção na grafia:

> a) "The feature flag ______ (control) which users got v2."
> b) "I ______ (commit) the migration when the pre-commit hook rejected it."
> c) "We ______ (monitor) queue depth every 30 seconds."
> d) "The GC ______ (run) far more often than usual."

---

## 6. Completar a lacuna — negativa

Post-mortem, seção "Why we didn't detect it earlier". Use a forma negativa curta:

> "We ______ (not / track) p99 latency at the time, and the dashboard
> ______ (not / show) the retry count at all."

---

## 7. Reescrever como interrogativa

Transforme em pergunta direta (para usar num pair programming):

> "You were tailing the logs of the wrong replica."

E também em pergunta com `what`, sobre o objeto da ação.

---

## 8. Corrigir a frase errada — evento repetido

> ❌ "During the incident I was restarting the pod four times, and every Friday last quarter
> we were deploying at 6 pm."

Corrija as duas partes.

---

## 9. Corrigir a frase errada — verbos de estado

> ❌ "By 14:20 I was knowing the root cause: the client was depending on a token that
> was belonging to the old service account."

Corrija a frase.

---

## 10. Traduzir PT→EN

- a) "Enquanto o banco estava replicando, a API estava retornando 503."
- b) "Eu estava revisando o PR quando o pipeline quebrou, então não vi o comentário."
- c) "Às 14:05 nós ainda estávamos drenando conexões; ninguém estava olhando o dashboard de erros."

---
---

# Gabarito comentado

## 1. Resposta: **c) `was debugging` / `fired`**

Padrão canônico: evento de fundo em past continuous + evento principal pontual em past simple.
Cambridge: "we can use the past continuous for the background event (the less important event) and
the past simple for the main event" (`Lisa was cycling to school when she saw the accident`).

- **a) errada:** põe os dois verbos no continuous. O disparo do pager é pontual, não um processo em
  andamento; e com os dois no continuous o leitor perde qual é o evento principal.
- **b) errada:** gramaticalmente possível, mas muda o sentido — vira uma sequência de dois eventos
  fechados ("debuguei e depois disparou"), perdendo a ideia de interrupção do que estava em curso.
- **d) errada:** inverte os papéis. Coloca o evento pontual (`fire`) como fundo em curso e a ação
  longa (`debug`) como evento fechado — o oposto da realidade descrita.

## 2. Resposta: **"At 14:00 the cluster `was still draining` connections, and the load balancer `wasn't routing` new traffic to the healthy pods yet."**

- `was` porque `the cluster` é 3ª pessoa do singular; `were` seria para you/we/they e plurais.
- `still` entra **entre** o auxiliar e o `-ing` (`was still draining`).
- Negativa: `wasn't routing` — a negação vai no auxiliar `be`, nunca em `did`.
- Uso: evento em progresso num ponto definido do passado (`At 14:00`), exatamente o exemplo do
  Cambridge `At 4 pm last Tuesday, I was working in the office.`
- **Erros comuns:** *was draining still*; *didn't routing*; *was drained* (passiva, muda o sentido).

## 3. Resposta: **"The alert fired while I was reading the stack trace."**
(Também aceitável: **"The alert fired when I was reading the stack trace."**)

`while` significa "during the time that": a oração introduzida por `while` é a que está **em curso**.
O evento pontual (`fired`) fica na oração principal, em past simple. Cambridge, em *While and
whilst*, marca explicitamente `Not: While the phone rang` e dá `The phone rang while/when we were
having dinner.`

- **Por que a original está errada:** `was firing` transforma o disparo do alerta em processo de
  fundo, e `while` fica ligando duas ações em curso quando o enunciado pede um ponto no tempo.
- **Também errado:** *When the alert was firing, I read the stack trace.* — inverte fundo e
  evento principal.

## 4. Resposta: **b) `The build broke while I was reviewing the PR.`**

`while` + ação em curso (`was reviewing`); o evento pontual (`broke`) na oração principal, em past simple.

- **a) errada:** `While the build broke` coloca um evento pontual depois de `while`. É o padrão que o
  Cambridge marca como incorreto (`Not: While the phone rang`).
- **c) errada:** inverte tudo — trata `break` como processo de fundo e a revisão (ação longa) como
  evento fechado.
- **d) errada:** os dois verbos no continuous. Fica gramatical, mas descreve dois processos
  paralelos sem interrupção — perde o "quebrou naquele instante", que é o fato principal. Para duas
  ações realmente simultâneas o correto seria `while`, não `when`, e ambas de fato duradouras.

## 5. Respostas: **a) `was controlling` — b) `was committing` — c) `were monitoring` — d) `was running`**

Regras de grafia do `-ing` (Cambridge, *Present continuous*, seção "-ing form spelling"):

- `control → controlling`: verbo terminado em vogal + `l` dobra o `l` (mesmo caso de
  `travel → travelling`). Errado: *controling*.
- `commit → committing`: vogal + consoante única **com última sílaba tônica** → dobra a consoante
  (exemplo literal do Cambridge). Errado: *commiting*, *comitting*.
- `monitor → monitoring`: também termina em vogal + consoante, **mas a última sílaba não é tônica** —
  não dobra, igual a `cover → covering` e `remember → remembering`. Errado: *monitorring*.
  Note o `were` (sujeito `we`).
- `run → running`: vogal + consoante única, sílaba tônica → dobra. Errado: *runing*.

## 6. Resposta: **"We `weren't tracking` p99 latency at the time, and the dashboard `wasn't showing` the retry count at all."**

- `weren't` para `we`; `wasn't` para `the dashboard` (3ª pessoa do singular).
- A negativa do past continuous é `was not/wasn't` ou `were not/weren't` + `-ing` (tabela de formas
  do Cambridge). **Nunca** *didn't tracking* nem *didn't were tracking*.
- `at the time` aqui é locução adverbial, não conjunção: localiza o estado, não liga orações.

## 7. Respostas:

- Pergunta sim/não: **"Were you tailing the logs of the wrong replica?"**
- Pergunta com `what`: **"What logs were you tailing?"** (ou `Which replica were you tailing the logs of?`)

A interrogativa se faz por inversão sujeito–auxiliar: `Were + you + tailing…?`. Em perguntas com
`wh-`, a palavra interrogativa vem primeiro e a inversão continua (`What were you tailing?`),
exatamente como no exemplo do Cambridge `What were you thinking about when you won the race?`

- **Errado:** *Did you were tailing…?* (dupla marcação de pergunta), *Did you tailing…?*,
  *You were tailing…?* como pergunta escrita formal (só funciona como pergunta de entonação na fala).

## 8. Resposta: **"During the incident I `restarted` the pod four times, and every Friday last quarter we `used to deploy` at 6 pm."**
(Se o deploy semanal ainda for verdade hoje, o correto é o past simple/present simple, não `used to`.)

- `restarted`: repetição **contada** é evento principal, e o Cambridge é explícito — "If they are
  repeated main events, we use the past simple", com `Not: I was phoning you four times last night.`
- `used to deploy`: hábito passado que não é mais verdade. Cambridge: "We don't use the past
  continuous in the same way as *used to* when we talk about things in the past which are no longer
  true", com `Not: We were going on holiday…`
- **Quando o continuous seria certo aqui:** se a repetição fosse cenário de fundo, não contagem:
  `The pod was constantly restarting during the incident.` (com `constantly`, evento de fundo
  repetido, indesejado — uso documentado pelo Cambridge).

## 9. Resposta: **"By 14:20 I knew the root cause: the client depended on a token that belonged to the old service account."**

`know`, `depend` e `belong` são state verbs (verbos de estado). Cambridge, *Verbs: types*: "We
usually use the simple form rather than the continuous form of state verbs" (`I don't know the name
of the street.` / `Who owns this house?`).

- **Errado:** *was knowing*, *was depending*, *was belonging* — nenhum dos três aceita continuous
  nesse sentido.
- **Cuidado com a exceção:** alguns verbos têm sentido de estado **e** de ação e mudam de
  significado (`We have two dogs` x `We're having a meeting`). `know`, `depend` e `belong` não estão
  nesse grupo nos exemplos do Cambridge.

## 10. Respostas:

**a) "While the database was replicating, the API was returning 503s."**
Duas ações simultâneas em curso → as duas em past continuous, ligadas por `while`. Também válido:
`As the database was replicating, the API was returning 503s.` (Cambridge, *As*: depois de `as` com
esse sentido "the verb after is often in the continuous form"). Errado: *While the database
replicated…* (perde o "estava replicando" em curso).

**b) "I was reviewing the PR when the pipeline broke, so I didn't see the comment."**
Fundo em continuous (`was reviewing`) + evento principal pontual em past simple (`broke`), ligados
por `when`. A consequência também é fato fechado → past simple negativo `didn't see`. Errado:
*when the pipeline was breaking*; *so I wasn't seeing the comment*.

**c) "At 14:05 we were still draining connections; nobody was watching the error dashboard."**
`At 14:05` = ponto no tempo com ação em progresso → past continuous. `were` para `we`; `was` para
`nobody` (tratado como singular). `still` entre auxiliar e `-ing`. Errado: *we still were
draining*; *nobody were watching*; *At 14:05 we drained connections* (isso significaria que a
drenagem foi um evento concluído às 14:05).
