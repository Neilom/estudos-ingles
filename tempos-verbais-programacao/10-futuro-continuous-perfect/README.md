---
topico: "Futuro II — future continuous, future perfect e future perfect continuous"
peso: 6
pre_requisitos:
  - "09 Futuro I (will, be going to e formas do presente com valor futuro)"
tempo_estimado: "2h30"
atualizado_em: 2026-08-01
---

# Futuro II — future continuous, future perfect e future perfect continuous

## Por que isso importa

Todo compromisso de time de engenharia tem uma data de corte: "até sexta o backfill acaba", "quando o cliente acordar a migração já terminou", "no fim do mês esse serviço completa um ano em produção". Em inglês essas três ideias exigem três formas diferentes — e nenhuma delas é `will` simples. Quem só sabe `will` acaba escrevendo *"we will migrate all tenants until Friday"*, que para um leitor nativo significa outra coisa (ou nada). O future perfect é literalmente o tempo do compromisso de sprint e do SLA; o future continuous é o tempo da janela de manutenção; o future perfect continuous é o tempo do "está rodando há X tempo" contado a partir de uma data futura.

## Conceitos-chave

### 1. Future continuous (futuro contínuo / futuro progressivo) — `will be + -ing`

**Definição.** Refere-se a ações e eventos **temporários que estarão em andamento** num momento específico do futuro (Cambridge, *Future continuous*).

- **Quando usar:** para dizer o que estará acontecendo durante um ponto ou uma janela futura — deploy, janela de manutenção, monitoramento pós-release, indisponibilidade.
  `This time next week, I'll be taking photographs with my new camera.` (exemplo do Cambridge)
  `I'll be running the migration during the maintenance window.`
- **Quando NÃO usar:** quando o foco é a **conclusão** antes de um prazo (aí é future perfect: `by Friday we'll have migrated…`); quando você está anunciando uma **decisão tomada na hora** — nesse caso é `'ll` + infinitivo (`Wait, I'll open a PR for that`, Cambridge, *Future: will and shall*); e depois de conjunção temporal referindo-se ao futuro (`when`, `until`, `by the time`) — ali não entra `will` (Cambridge, *Conjunctions: time*).

### 2. Future perfect simple (futuro perfeito) — `will have + past participle`

**Definição.** Usado quando **olhamos do futuro para trás**: a ação está concluída antes de um determinado momento futuro. Normalmente vem com uma expressão de tempo, como `by tomorrow`, `for three years` (Cambridge, *Future perfect simple*).

- **Quando usar:** prazo de sprint, SLA, janela de expiração, pré-condição de um passo seguinte.
  `Do you think she'll have seen the doctor by four o'clock?` (exemplo do Cambridge)
  `By Friday we'll have migrated all the tenants.` / `The cache will have expired by then.`
- **Quando NÃO usar:** para previsão ou fato futuro sem ideia de conclusão prévia (`There will be strong winds tomorrow`, Cambridge, *Future: will and shall*); e **nunca** dentro da oração introduzida por `by the time`, `when`, `until` — o `by the time`-clause vai no presente (ver Pegadinhas).

### 3. Future perfect continuous (futuro perfeito contínuo) — `will have been + -ing`

**Definição.** Também olha do futuro para trás, mas para **enfatizar a duração** de uma atividade até aquele ponto futuro (Cambridge, *Future perfect continuous*).

- **Quando usar:** tempo acumulado de operação, de espera, de estudo/experiência — quase sempre com `for + duração` e um ponto futuro (`in September`, `by the end of…`).
  `In September the head teacher will have been teaching at the school for 20 years.` (exemplo do Cambridge)
  `By next month this service will have been running in production for a year.`
- **Quando NÃO usar:** quando o que importa é o **resultado/quantidade concluída**, não a duração (`by Friday we'll have processed 4 million rows`, não *we'll have been processing*); com a ideia de prazo puro ("entregar até"); e em textos curtos de trabalho onde a forma soa pesada — geralmente `will have been running for a year` pode virar `will hit one year in production`.

## Comparações que confundem

| Par | Forma A | Forma B | Como decidir |
|---|---|---|---|
| **future perfect × future simple (`will`)** | `By Friday we'll have migrated all the tenants.` = na sexta a migração **já estará concluída** | `We'll migrate all the tenants on Friday.` = a migração **acontece** na sexta | Se a frase responde "estará pronto até quando?", é `will have + participle`. Se responde "quando acontece?", é `will + base form`. Cambridge descreve o future perfect como "olhar do futuro para o passado" e o `will` simples como previsão/fato/decisão. |
| **future continuous × present continuous com valor futuro** | `We'll be monitoring the dashboards after the release.` = ação **em curso** num momento futuro | `We're deploying on Thursday at 6 pm.` = **plano/arranjo já decidido** | Present continuous futuro = decisão/agendamento já feito (`The band is visiting Denmark next May`, Cambridge). Future continuous = "estará rolando naquele momento". E o present continuous **não** serve para previsão (`It's going to rain again soon.` *Not: It's raining again soon.*, Cambridge). |
| **`by` × `until`/`till`** | `The migration will be finished **by** 9 pm.` = não mais tarde que 21h | `The endpoint will stay read-only **until** 9 pm.` = continua assim **até** 21h | Cambridge, *Until*: "We use `by`, not `until`, to talk about something that will happen before a particular time or deadline. *Not: The movie will be finished until/till 9 pm.*" Prazo → `by`. Duração contínua até um limite → `until`. |
| **future perfect × future perfect continuous** | `By December we'll have processed every event in the backlog.` = resultado concluído | `By December this consumer will have been processing events for six months.` = duração acumulada | Pergunte: "quanto já foi feito?" → simple. "Há quanto tempo isso vem acontecendo?" → continuous (com `for`). |

## Números e limites

### As três formas completas

| Forma | Afirmativa | Negativa | Interrogativa | Fonte |
|---|---|---|---|---|
| **Future continuous** | `will` / `shall` + `be` + `-ing`: *I will be working* / *I'll be working* | `will not be working` / `won't be working` | `Will … be working?` / negativa-interrogativa `Won't … be working?` | Cambridge, *Future continuous (I will be working)* |
| **Future perfect simple** | `will` / `shall` + `have` + `-ed` form (past participle): *I will have worked* / *I'll have worked* | `will not have worked` / `won't have worked` / `shall not have worked` / `shan't have worked` | `Will … have worked?` / `Won't … have worked?` | Cambridge, *Future perfect simple (I will have worked eight hours)* |
| **Future perfect continuous** | `will` / `shall` + `have been` + `-ing`: *I will have been working* / *I'll have been working* | `will not have been working` / `won't have been working` / `shan't have been working` | `Will … have been working?` / `Won't … have been working?` | Cambridge, *Future perfect continuous (I will have been working here ten years)* |

Notas oficiais sobre `shall` e contrações:

- `shall` só tem referência de futuro com **I** e **we**, e é mais formal que `will`; no future perfect continuous o Cambridge acrescenta que é também **menos comum**. (Cambridge, *Future perfect simple* / *Future perfect continuous*)
- Contrações: `'ll` (para `will` e `shall`, muito comum na fala, especialmente depois de pronome sujeito), `won't`, `shan't`. (Cambridge, *Future: will and shall*)
- `Shall I`, `shall we`, `shan't I`, `shan't we` em perguntas de future perfect e de future perfect continuous são **raros**. (nota explícita nas duas páginas do Cambridge)
- A negativa-interrogativa com `won't` é mais comum que a com `will … not`: `Won't she have retired by the end of the year?` (mais comum que *Will she not have retired?*). (Cambridge, *Future perfect simple*)
- ⚠️ verificar: a afirmação corrente de que o **future perfect continuous é raro no inglês real** (frequência de corpus). As páginas oficiais consultadas (Cambridge English Grammar Today) só marcam como raras as variantes com `shall`/`shan't` em perguntas — não encontrei número ou declaração oficial de frequência para a forma inteira. Não afirme percentual sem checar um corpus (ex.: English Grammar Profile / Cambridge English Corpus).

### Marcadores temporais compatíveis (lista fechada, com fonte)

| Marcador | Uso | Exemplo de fonte oficial |
|---|---|---|
| `by + ponto no tempo` | prazo, "não mais tarde que" | "They said that the plumber would be here **by Monday**." (Cambridge, *By*) — combina com future perfect: "**by four o'clock**" (Cambridge, *Future perfect simple*) |
| `by the time + presente` | conecta uma ação que já terá acontecido antes de uma segunda | "**By the time** you wake up, I'll have finished work!" *Not: By the time you will wake up…* (Cambridge, *By*) |
| `by then` | `by` + `then` = "não mais tarde que aquele momento"; `then` significa 'at that time' e serve para passado **ou** futuro | "This time next week, I'll be on a plane to Kiev. Where will you be **then**?" (Cambridge, *Then*) |
| `in + período` | quando algo vai acontecer, daqui a X: `in three days`, `in three days' time`, `in a year's time` | "we'll be seeing each other again **in three days' time**… We can also say *in three days*" (Cambridge, *At, on and in (time)*) — cuidado: `in six hours` para **quanto tempo se leva** não aceita `' time` |
| `this time next week` | ponto futuro específico; sem preposição antes de `this/next` | "**This time next week**, I'll be taking photographs with my new camera." (Cambridge, *Future continuous*); "não usamos at/on/in antes de expressões começadas por `this`, `next`, `last`…" (Cambridge, *At, on and in (time)*) |
| `next + período`, `at the end of + período` | ponto futuro de referência do future perfect | "**Next month** my parents will have been together for thirty years."; "**At the end of this month**, they will have been in their house for one year." (Cambridge, *Future perfect simple*) |
| `for + duração` | duração acumulada até o ponto futuro (obrigatório na prática no future perfect continuous) | "will have been living in France **for a year**"; "**for three years** by the end of this course" (Cambridge, *Future perfect continuous*) |

E os que **não** entram nesse conjunto: `until`/`till` para prazo (é `by`); `up to` é para quantidade e `as far as` para distância, não para tempo-limite (Cambridge, *Until*).

### Por que `by the time` pede presente na oração subordinada

`by the time` funciona como **conjunção subordinativa de tempo** (equivale a 'when'). E a regra geral do inglês é: **não se usa `will` depois de conjunção que se refere a tempo futuro** — a oração vai no presente simple (ou present perfect), e é a oração principal que carrega o futuro.

- "We don't use `will` after conjunctions referring to future time: *When people **walk** into the room, they will feel something special.* **Not:** *When people will walk into the room…*" (Cambridge, *Conjunctions: time*)
- "We use present verb forms to refer to the future after `until` … We also use the present perfect after `until` to refer to actions or events that will continue up to a point in the future: *We'll sit here till Donna **has finished**.* **Not:** *…until Donna will have finished.*" (Cambridge, *Until*)
- Aplicado ao caso: **`By the time the maintenance window closes, we'll have finished the migration.`** — presente na subordinada, future perfect na principal.

## Frases prontas para o trabalho

**Future continuous — janela de manutenção, deploy, monitoramento**

1. `I'll be running the migration during the maintenance window, so writes will be rejected for about 20 minutes.`
   *(Slack / aviso de janela de manutenção)* — "Vou estar rodando a migração durante a janela de manutenção, então as escritas vão ser rejeitadas por uns 20 minutos."
2. `We'll be monitoring the dashboards for two hours after the release — ping me if error rates move.`
   *(post-release / plano de rollout)* — "Vamos estar monitorando os dashboards por duas horas depois do release — me chama se a taxa de erro mudar."
3. `This time next week we'll be serving all traffic from the new cluster.`
   *(RFC / plano de migração)* — "Semana que vem nesse horário estaremos servindo todo o tráfego pelo cluster novo."
4. `I won't be working on the billing service tomorrow — I'll be pairing with Ana on the auth refactor.`
   *(daily / standup)* — "Amanhã eu não vou estar mexendo no serviço de billing — vou estar pareando com a Ana no refactor do auth."
5. `Will you be reviewing the PR today, or should I ask someone else?`
   *(code review, pedido educado)* — "Você vai estar revisando o PR hoje, ou eu peço pra outra pessoa?"

**Future perfect — prazo de sprint, SLA, pré-condição**

6. `By Friday we'll have migrated all the tenants to the new schema.`
   *(compromisso de sprint)* — "Até sexta teremos migrado todos os tenants para o schema novo."
7. `The cache will have expired by then, so the first request after the deploy will be slow.`
   *(code review / comentário de código)* — "O cache já vai ter expirado até lá, então a primeira requisição depois do deploy vai ser lenta."
8. `By the time the on-call rotation changes, the incident report will have been published.`
   *(post-mortem de incidente)* — "Quando a escala de plantão virar, o relatório do incidente já vai ter sido publicado." (repare: `changes`, presente, na subordinada)
9. `We'll have restored the service within our 4-hour SLA — the backup finished at 02:10.`
   *(comunicação de SLA)* — "Vamos ter restabelecido o serviço dentro do nosso SLA de 4 horas — o backup terminou às 02:10."
10. `In two weeks' time the feature flag will have been removed, so please don't add new code paths behind it.`
    *(changelog / aviso de depreciação)* — "Em duas semanas a feature flag já vai ter sido removida, então por favor não adicione novos caminhos de código atrás dela."
11. `Won't the token have expired by the time the worker retries?`
    *(code review, pergunta negativa-interrogativa)* — "O token não vai ter expirado até a hora que o worker tentar de novo?"
12. `We won't have finished the load tests by Thursday — I'd rather move the release to Monday.`
    *(planejamento de sprint)* — "Não vamos ter terminado os testes de carga até quinta — prefiro mover o release pra segunda."

**Future perfect continuous — duração acumulada**

13. `By next month this service will have been running in production for a year without a single rollback.`
    *(retrospectiva / entrevista técnica)* — "No mês que vem esse serviço vai estar rodando em produção há um ano sem um único rollback."
14. `By the end of the quarter I'll have been working with Kubernetes for three years.`
    *(entrevista técnica em inglês)* — "No fim do trimestre eu já vou estar trabalhando com Kubernetes há três anos."
15. `If we don't merge it this week, that branch will have been waiting for review for a month.`
    *(code review / cobrança educada)* — "Se a gente não fizer merge essa semana, essa branch vai estar esperando review há um mês."

## Pegadinhas

| ❌ ERRADO | ✅ CERTO | Por quê |
|---|---|---|
| *By the time we **will deploy**, the cache will have expired.* | `By the time we deploy, the cache will have expired.` | Não se usa `will` depois de conjunção temporal referindo-se ao futuro (Cambridge, *By* / *Conjunctions: time*). |
| *We'll wait until the pipeline **will have finished**.* | `We'll wait until the pipeline has finished.` | Depois de `until`, presente ou present perfect para futuro (Cambridge, *Until*). |
| *The migration will be finished **until** Friday.* | `The migration will be finished by Friday.` | Prazo → `by`. `until` marca duração até um limite (Cambridge, *Until*: prazo é `by`). Em PT "até sexta" cobre os dois sentidos; em inglês não. |
| *All applications must be received **until** Friday.* | `All applications must be received by Friday.` | Mesmo erro, direto da seção "typical errors" do Cambridge (*Until*). |
| *By Friday we will **migrate** all the tenants.* (querendo dizer "já estará migrado") | `By Friday we'll have migrated all the tenants.` | `will` + base form não expressa conclusão anterior a um prazo. |
| *By Friday we will have **migrate** all the tenants.* | `By Friday we'll have migrated all the tenants.` | Depois de `have` vem o past participle (`-ed` form), não o infinitivo. |
| *This service will have been running in production **since** a year.* | `…will have been running in production for a year.` | Duração acumulada usa `for + período` (Cambridge, *Future perfect continuous*: "for a year", "for three years"). |
| *By Friday we'll **have been migrating** all the tenants.* | `By Friday we'll have migrated all the tenants.` | O que importa é o resultado concluído, não a duração; o continuous muda o sentido para "estaremos migrando desde…". |
| *In next Friday this time we'll be deploying.* | `This time next Friday we'll be deploying.` | Sem `at/on/in` antes de expressões com `this`, `next`, `last` (Cambridge, *At, on and in (time)*). |
| *The job will run **in two hours' time**.* (querendo dizer "leva duas horas para rodar") | `The job will take two hours to run.` / *quando*: `The job will run in two hours.` | `in + período + 's time` diz **quando** algo vai acontecer, não **quanto tempo** se leva (Cambridge, *At, on and in (time)*). |
| *We are deploying tomorrow if nothing breaks — it's raining on the pipeline soon.* | `…it's going to break the pipeline soon.` | Present continuous não serve para previsão; use `going to`/`will` (Cambridge, *Future: typical errors*). |
| *Tomorrow at 3 pm I **will run** the migration, don't merge anything.* (foco na janela em curso) | `Tomorrow at 3 pm I'll be running the migration, don't merge anything.` | Ação em progresso num momento futuro pede future continuous (Cambridge, *Future continuous*). |

## Checklist de domínio

- [ ] Sei montar afirmativa, negativa e interrogativa das três formas sem pensar: `will be + -ing`, `will have + participle`, `will have been + -ing`.
- [ ] Sei contrair corretamente: `'ll`, `won't`, `shan't` — e sei que `shall` só vale para `I`/`we` e é mais formal.
- [ ] Escolho entre future perfect e `will` simples pela pergunta "estará pronto até quando?" vs "quando acontece?".
- [ ] Escolho entre future continuous e present continuous futuro pela pergunta "estará em curso naquele momento?" vs "já está agendado?".
- [ ] Uso `by` para prazo e `until`/`till` para duração — e nunca escrevo *"finished until Friday"*.
- [ ] Coloco a oração de `by the time` / `when` / `until` no **presente** e o futuro só na oração principal.
- [ ] Sei quando o future perfect continuous acrescenta algo (duração com `for`) e quando ele só deixa a frase pesada.
- [ ] Consigo dizer de cabeça um compromisso de sprint, um aviso de janela de manutenção e uma comunicação de SLA, cada um na forma certa.
- [ ] Reconheço `by then`, `in two weeks' time` e `this time next week` como marcadores de ponto futuro e sei com quais formas eles combinam.
