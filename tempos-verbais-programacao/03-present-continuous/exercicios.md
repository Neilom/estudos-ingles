# Exercícios — Present continuous

10 questões. Gabarito comentado no fim do arquivo — resolva antes de olhar.

---

## 1. Múltipla escolha — standup

No seu update da daily, você quer dizer que o refactor de autenticação é o que você está fazendo neste momento. Qual frase usar?

- a) `I work on the auth refactor.`
- b) `I'm working on the auth refactor.`
- c) `I am work on the auth refactor.`
- d) `I'm work on the auth refactor.`

---

## 2. Múltipla escolha — documentação vs. status

Você está escrevendo o `README` de um serviço e precisa descrever a porta padrão, um fato permanente da configuração. Qual frase entra na documentação?

- a) `The service is running on port 8080.`
- b) `The service runs on port 8080.`
- c) `The service is run on port 8080.`
- d) `The service running on port 8080.`

---

## 3. Múltipla escolha — arranjo x previsão

O time já marcou o deploy para amanhã às 10, com convite no calendário. Qual frase você posta no canal do time?

- a) `We deploy tomorrow at 10.`
- b) `We're deploying tomorrow at 10.`
- c) `We're going to deploy tomorrow at 10, maybe.`
- d) `We will deploying tomorrow at 10.`

---

## 4. Complete a lacuna — incidente no Slack

Complete com a forma correta do verbo entre parênteses.

> Heads up: p99 latency ______ (increase) on the checkout endpoint, and the retry queue ______ (grow) fast. I ______ (look) into it now — I ______ (not / touch) the config until we have a hypothesis.

---

## 5. Complete a lacuna — ortografia do `-ing`

Escreva a forma `-ing` de cada verbo, na frase.

> a) I'm ______ (commit) the fix to a new branch.
> b) She's ______ (merge) main into the feature branch.
> c) We're ______ (run) the migration on a replica first.
> d) The job is ______ (retry) with exponential backoff.
> e) I'm ______ (write) the post-mortem now.
> f) Infra is ______ (monitor) the pods during the rollout.

---

## 6. Complete a lacuna — simple ou continuous?

Escolha entre present simple e present continuous e justifique mentalmente.

> a) We ______ (deploy) every Tuesday at 3 p.m.
> b) We ______ (deploy) twice a day this week because the release is unstable.
> c) The consumer ______ (retry) failed messages three times before dead-lettering them.
> d) Don't restart it — the consumer ______ (retry) the batch from 14:20 right now.
> e) This module ______ (contain) all the currency conversion logic.
> f) This sprint I ______ (focus) on tech debt.

---

## 7. Corrija a frase errada — code review

> `I'm agreeing with your comment, but I'm not understanding why we need a second cache layer here.`

Reescreva a frase no registro adequado a um code review e explique o que estava errado.

---

## 8. Corrija a frase errada — standup

> `I working on the payments bug since Monday, and CI always fails on Fridays so I'm blocked.`

Há três problemas: um de forma, um de tempo verbal e um de nuance. Reescreva.

---

## 9. Traduza PT → EN — daily completa

> "Nesta sprint estou focando em dívida técnica. Hoje estou terminando os testes do PR de autenticação e ainda estou esperando o review da Ana. Não estou mexendo no módulo de pagamentos esta semana. À tarde vou fazer pair com o Bruno na lógica de retry."

---

## 10. Traduza PT → EN — post-mortem e Slack

> a) "A taxa de erro está caindo desde o rollback, mas o uso de memória continua subindo."
> b) "Você ainda está trabalhando nessa branch, ou eu posso rebasear em cima dela?"
> c) "A API está lenta hoje." (comportamento de hoje, não característica permanente)
> d) "Sei por que está falhando: esse arquivo contém a validação antiga."

---
---

# Gabarito comentado

## 1 — Resposta: **b) `I'm working on the auth refactor.`**

Ação em progresso no momento da fala: `am/is/are` + `-ing` (Cambridge, *Present continuous: form* e *events at the time of speaking*).

- **a)** errada no contexto: `I work on the auth refactor` soa como fato permanente/atribuição fixa, não como "o que estou fazendo agora". Gramaticalmente possível, comunicativamente errado num standup.
- **c)** errada: dois verbos conjugados; `am` exige a forma `-ing` do principal.
- **d)** errada: a contração `I'm` já é `I am`, então falta o `-ing` em `work`.

## 2 — Resposta: **b) `The service runs on port 8080.`**

Fato permanente do sistema é present simple. Cambridge (*Present simple or present continuous?*) contrapõe "permanent facts and general truths" (simple) a "something temporary" (continuous).

- **a)** não é agramatical, mas muda o sentido: `is running` = o processo está de pé neste momento. Em documentação isso vira informação falsa (a doc descreve a configuração, não o estado atual).
- **c)** errada: `is run` é voz passiva ("é executado por alguém"), não descreve a porta.
- **d)** errada: falta o auxiliar `is`.

## 3 — Resposta: **b) `We're deploying tomorrow at 10.`**

Arranjo já combinado, com hora marcada. Cambridge, *Future: present continuous to talk about the future*: "It shows that we have already decided something and usually that we have already made a plan or arrangements."

- **a)** `We deploy tomorrow at 10` aparece em contexto de agenda/horário fixo, mas não é a escolha padrão para um combinado pontual do time; soa como cronograma imutável.
- **c)** o `maybe` contradiz o enunciado — já está decidido, não é previsão nem possibilidade.
- **d)** errada: `will` é seguido de infinitivo sem `to` (`will deploy`), não de `-ing`.

## 4 — Respostas: **`is increasing`**, **`is growing`**, **`'m looking`**, **`'m not touching`**

- `is increasing` e `is growing`: mudança gradual em curso — uso *change* de Cambridge ("to talk about a gradual change", ex.: `the economic situation is improving`).
- `'m looking`: ação no momento da fala.
- `'m not touching`: negativa curta de 1ª pessoa. Só existe `I'm not`; não use `amn't`. Note que a negativa vai no auxiliar, nunca no `-ing`.

Errado seria `latency increases` (sugeriria comportamento normal e permanente do endpoint, não um incidente) e `I don't touch the config` (rotina, não decisão para agora).

## 5 — Respostas

| | Forma | Regra (Cambridge, *-ing form spelling*) |
|---|---|---|
| a) | `committing` | vogal + uma consoante final com última sílaba tônica → dobra (`commit → committing` é o exemplo literal da fonte) |
| b) | `merging` | termina em `-e` mudo → tira o `e` (`move → moving`) |
| c) | `running` | uma sílaba, vogal + consoante única tônica → dobra (`rub → rubbing`) |
| d) | `retrying` | termina em `-y`: o `y` permanece (`cry → crying`, `try → trying`) |
| e) | `writing` | `-e` mudo cai |
| f) | `monitoring` | última sílaba átona → **não** dobra (`cover → covering`, `remember → remembering`); forma `monitoring` atestada no Oxford |

Erros clássicos: `commiting` (falta uma consoante), `mergeing` (mantém o `e`), `runing`, `retriing` (troca `y` por `i`), `writeing`, `monitorring` (dobra indevida).

## 6 — Respostas

- a) **`deploy`** — rotina estável do time: present simple.
- b) **`'re deploying`** — evento repetido, mas explicitamente temporário ("this week", "because the release is unstable"): Cambridge, *repeated temporary events*.
- c) **`retries`** — comportamento permanente do código, fato geral: present simple.
- d) **`is retrying`** — está acontecendo neste momento ("right now"): *event at the time of speaking*.
- e) **`contains`** — `contain` está na lista de verbos de qualidade permanente que não vão para o continuous (Cambridge: "Not: *Each chapter is containing…*").
- f) **`'m focusing`** — situação temporária ao redor de agora, delimitada pela sprint.

Por que as trocas erram: `We're deploying every Tuesday` (a) implicaria que a prática é passageira; `The consumer is retrying failed messages three times before dead-lettering them` (c) descreveria um episódio, não a política do código; `This module is containing…` (e) é agramatical pela lista fechada de stative verbs.

## 7 — Correção: **`I agree with your comment, but I don't understand why we need a second cache layer here.`**

- `I'm agreeing` → `I agree`: em review, a concordância se expressa no present simple. ⚠️ verificar — `agree` **não** consta na lista fechada de stative verbs de Cambridge e o verbete do Oxford consultado não traz a etiqueta "not used in the progressive tenses"; trate isso como convenção de registro (o que se lê em PRs reais), não como regra oficial confirmada.
- `I'm not understanding` → `I don't understand`: aqui há base oficial. `understand` é *mental process verb* na lista de Cambridge e o Oxford o marca como "not usually used in the progressive tenses".
- Alternativa idiomática e educada para o segundo trecho: `I'm not sure I follow why we need a second cache layer here.` — `follow` é verbo de ação e o hedge `I'm not sure` suaviza.

## 8 — Correção: **`I've been working on the payments bug since Monday, and CI keeps failing on Fridays, so I'm blocked.`**

Três problemas:

1. **Forma:** `I working` não existe — falta o auxiliar. Cambridge: a estrutura é `am/is/are` + `-ing`.
2. **Tempo verbal:** com `since Monday`, o inglês usa o present perfect continuous, porque a ação começou no passado e continua até agora (Cambridge, *Present perfect simple or present perfect continuous?*: "ongoing events or activities which started at a time in the past and are still continuing up until now"). `I'm working since Monday` é o calque direto de "estou trabalhando desde segunda". Detalhamento fica no tópico do perfect.
3. **Nuance:** `CI always fails on Fridays` (present simple) relata um fato neutro e previsível do pipeline. Se você quer expressar irritação com um evento regular e não desejado, Cambridge autoriza o continuous com `always`: `CI is always failing on Fridays`. `keeps failing` é a saída neutra e comum no Slack. Qualquer das três é aceitável — o erro é não perceber que elas comunicam coisas diferentes.

## 9 — Tradução de referência

> `This sprint I'm focusing on tech debt. Today I'm finishing the tests for the auth PR, and I'm still waiting on Ana's review. I'm not touching the payments module this week. This afternoon I'm pairing with Bruno on the retry logic.`

Comentários:

- `This sprint I'm focusing on…` — situação temporária do período (uso *temporary states*), não "agora neste segundo".
- `I'm finishing` — em progresso hoje.
- `I'm still waiting on the review` — em progresso e sem prazo definido. `wait on` e `wait for` circulam ambos em ambiente de trabalho; `waiting on Ana's review` é o mais ouvido em standup.
- `I'm not touching` — negativa no auxiliar.
- `This afternoon I'm pairing with Bruno` — arranjo já combinado, com valor de futuro. Não use `I will pair` aqui: já está acordado, não é decisão do momento nem previsão.
- Erros a evitar: `I focus on tech debt` (viraria a sua função permanente), `I wait the review` (falta a preposição e o tempo errado), `In the afternoon I go to pair` (calque de "vou fazer pair").

## 10 — Traduções de referência

**a)** `Error rate has been dropping since the rollback, but memory usage is still climbing.`
Atenção à pegadinha do `since`: "desde" marca um ponto de origem que se estende até agora, e isso pede present perfect continuous, não present continuous (ver a pegadinha "desde com continuous" mais acima e o tópico 07). A segunda oração não tem marcador de origem, então fica no continuous mesmo: `is still climbing` mantém o foco no processo. Evite `memory usage still climbs`, que descreveria comportamento normal do sistema.

**b)** `Are you still working on this branch, or can I rebase on top of it?`
Interrogativa por inversão: auxiliar (`Are`) antes do sujeito (`you`). `You are still working on this branch?` só funciona como pergunta de confirmação na fala, com entonação; em texto, use a inversão.

**c)** `The API is being slow today.`
`be` no continuous = comportamento momentâneo, não característica (Cambridge: "current actions or behaviour rather than about a quality or characteristic"). `The API is slow` diria que ela é lenta por natureza.

**d)** `I know why it's failing: this file contains the old validation.`
Dois stative verbs no simple (`know` — mental process; `contain` — permanent quality), com um continuous legítimo no meio (`it's failing` = está falhando agora). Erros: `I'm knowing` (explicitamente rejeitado por Cambridge) e `this file is containing`.
