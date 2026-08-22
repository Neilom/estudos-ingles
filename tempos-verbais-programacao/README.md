# Tempos verbais do inglês para quem programa

Guia de estudos em 12 tópicos. Todo o conteúdo gramatical vem de fonte primária
(Cambridge English Grammar Today, British Council LearnEnglish, Oxford Learner's
Dictionaries) e todos os exemplos estão ancorados em situações reais de trabalho:
daily/standup, code review, descrição de PR, changelog, post-mortem de incidente,
Slack, documentação de API, RFC e entrevista técnica.

- **12 tópicos**, 4 arquivos cada (`README.md`, `conceitos.md`, `exercicios.md`, `referencias.md`)
- **36h de conteúdo** + revisões — ver [`00-plano-de-estudos.md`](00-plano-de-estudos.md)
- Atualizado em: 2026-08-01

## Índice

| # | Tópico | Peso | Tempo | Link | Status |
|---|--------|------|-------|------|--------|
| 01 | Fundamentos: formas verbais e aspecto | 10% | 3h30 | [01-fundamentos-formas-verbais](01-fundamentos-formas-verbais/README.md) | ✅ |
| 02 | Present simple | 10% | 2h30 | [02-present-simple](02-present-simple/README.md) | ✅ |
| 03 | Present continuous | 10% | 2h30 | [03-present-continuous](03-present-continuous/README.md) | ✅ |
| 04 | Past simple | 10% | 3h30 | [04-past-simple](04-past-simple/README.md) | ✅ |
| 05 | Past continuous | 6% | 2h30 | [05-past-continuous](05-past-continuous/README.md) | ✅ |
| 06 | Present perfect simple | 10% | 3h30 | [06-present-perfect-simple](06-present-perfect-simple/README.md) | ✅ |
| 07 | Present perfect continuous | 6% | 3h30 | [07-present-perfect-continuous](07-present-perfect-continuous/README.md) | ✅ |
| 08 | Past perfect (simple e continuous) | 8% | 2h30 | [08-past-perfect](08-past-perfect/README.md) | ✅ |
| 09 | Futuro I: will, be going to e presente com valor futuro | 10% | 1h30 | [09-futuro-will-going-to](09-futuro-will-going-to/README.md) | ✅ |
| 10 | Futuro II: future continuous, perfect e perfect continuous | 6% | 2h30 | [10-futuro-continuous-perfect](10-futuro-continuous-perfect/README.md) | ✅ |
| 11 | Voz passiva em todos os tempos | 7% | 3h30 | [11-voz-passiva](11-voz-passiva/README.md) | ✅ |
| 12 | If/time clauses, reported speech e modais no passado | 7% | 4h30 | [12-condicionais-reported-speech](12-condicionais-reported-speech/README.md) | ✅ |

**Total: 100% · 36h de conteúdo · 48 arquivos**

## Como usar cada tópico

1. `README.md` — o guia. Leia na ordem: por que importa → conceitos-chave →
   comparações que confundem → números e limites → frases prontas → pegadinhas → checklist.
2. `conceitos.md` — glossário. Consulte quando esbarrar num termo gramatical.
3. `exercicios.md` — 10 questões com gabarito comentado no fim do arquivo.
   Faça **antes** de olhar o gabarito.
4. `referencias.md` — os links oficiais, para quando você quiser conferir a regra na fonte.

O `## Checklist de domínio` no fim de cada `README.md` é o critério de saída do tópico.
Se você não responde de cabeça, o tópico não está fechado.

## Lacunas ⚠️

Tudo que os tópicos **não** conseguiram confirmar em fonte oficial está marcado com
`⚠️ verificar` dentro dos próprios arquivos. Nenhum número, regra ou frequência foi
inventado. Resumo por natureza da lacuna:

### A) Fontes que não abriram (bloqueio de rede / HTTP 403)

Um bloqueio de WAF impediu a leitura direta de várias páginas do British Council e do
Merriam-Webster. **Nenhuma regra do material depende exclusivamente dessas páginas** —
todas foram confirmadas no Cambridge ou no Oxford. Os links estão registrados para
consulta manual:

| Arquivo | Fonte não lida |
|---------|----------------|
| `01-fundamentos-formas-verbais/referencias.md:32-35` | British Council: stative verbs, talking about the present, verbs, advanced present simple/continuous |
| `02-present-simple/referencias.md:29` | Merriam-Webster |
| `03-present-continuous/referencias.md:32-33` | British Council: present continuous, stative verbs |
| `04-past-simple/referencias.md:34` | British Council: past simple (lido só por trechos indexados) |
| `05-past-continuous/referencias.md:49,65` | British Council: past continuous; Merriam-Webster (notas de flexão) |
| `08-past-perfect/referencias.md:29,35` | British Council (lido via proxy de texto); Merriam-Webster |
| `10-futuro-continuous-perfect/referencias.md:20-26` | British Council: future continuous/perfect, time & if clauses, talking about the future |
| `12-condicionais-reported-speech/referencias.md:29` | British Council: conditionals, reported speech (lido só por trechos indexados) |

### B) Dados de frequência que não existem em fonte oficial de gramática

Nenhuma fonte publica estatística de corpus para estes pontos. As afirmações ficaram
qualitativas e explicitamente marcadas como observação de uso, não como dado citável:

| Arquivo | Lacuna |
|---------|--------|
| `04-past-simple/README.md:127` | Frequência dos verbos irregulares em texto de software — a tabela é seleção prática; só as **formas** são normativas |
| `05-past-continuous/README.md:175` | Quantidade total de conjunções de tempo |
| `09-futuro-will-going-to/README.md:196` | Frequência relativa entre `will`, `be going to` e present continuous futuro |
| `10-futuro-continuous-perfect/README.md:70` e `referencias.md:30` | A afirmação de que o future perfect continuous é raro no inglês real |
| `11-voz-passiva/referencias.md:50` | Frequência da passiva em documentação técnica (Cambridge só diz "often ... in technical contexts") |
| `06-present-perfect-simple` | Diferença BrE/AmE apresentada só qualitativamente — sem percentual inventado |

### C) Listas apresentadas como fechadas, mas que as fontes dão como exemplo

| Arquivo | Lacuna |
|---------|--------|
| `01-fundamentos-formas-verbais/README.md:128` | `depend` e `need` não constam nas listas nomeadas de stative verbs |
| `01-fundamentos-formas-verbais/README.md:144` | `think` não está na tabela estado/ação de "Verbs: types" — prefira `see`/`have`/`be` como exemplo |
| `02-present-simple/README.md:157` | Não há lista exaustiva de advérbios de frequência nem escala de porcentagem (`always = 100%` é convenção de livro didático) |
| `03-present-continuous/README.md:186` e `exercicios.md:166` | `agree` não consta na lista fechada de stative verbs — `I agree` fica como convenção de registro |
| `07-present-perfect-continuous/README.md:126` | Os stative verbs são dados por categoria, não como lista fechada; vários têm segundo uso dinâmico |

### D) Regras de ortografia e de uso inferidas por analogia

| Arquivo | Lacuna |
|---------|--------|
| `02-present-simple/README.md:148` e `referencias.md:28` | A regra geral "`-o` → `-es`" não existe no Cambridge; `echoes` foi atestado por verbete de dicionário |
| `03-present-continuous/README.md:133,136` | Regra `-ie → -ying` e casos de sílaba átona não enunciados na página consultada; `refactor → refactoring` e `tie → tying` por analogia |
| `05-past-continuous/README.md:149,152` | `queueing`/`queuing` e `cancelling`/`canceling` não aparecem na página de regras do Cambridge |
| `05-past-continuous/README.md:173` | `at the time` não é classificado como conjunção por nenhuma fonte (Cambridge registra como *phrase*) |
| `08-past-perfect/README.md:99` | Não há regra explícita de `after` + past perfect (Cambridge só ilustra `after` + past simple nas duas orações) |
| `11-voz-passiva/README.md:206` e `referencias.md:43` | Nenhuma fonte declara explicitamente que `will be being + PP` não existe — a recomendação de evitar vem da ausência na tabela |
| `11-voz-passiva/README.md:280` e `referencias.md:47` | `by` (agente) x `with` (instrumento) aplicado a componentes de software: as fontes só dão exemplos do mundo físico |
| `12-condicionais-reported-speech/README.md:185` e `exercicios.md:143` | `by the time` não aparece na lista fechada de conjunções de tempo do Cambridge — a proibição de `will` vale por analogia |
| `12-condicionais-reported-speech/README.md:162` | `today → that day` não consta na tabela de marcadores temporais do Cambridge (ela lista `now → then`) |

### E) Convenções de mercado, não regras gramaticais

| Arquivo | Lacuna |
|---------|--------|
| `04-past-simple/README.md:222` | Changelog sem sujeito (`Fixed:`, `Added:`) não é descrito por nenhuma fonte gramatical |
| `12-condicionais-reported-speech/README.md:243` e `conceitos.md:105` | `we should have` em vez de `you should have` em review é prática de mercado; o Cambridge só documenta que o passado modal soa "less direct" |

### Nota terminológica (não é lacuna)

O rótulo **"zero conditional"** vem do British Council. O Cambridge English Grammar
Today não usa esse nome — trata o padrão como *real conditionals*. Registrado em
`12-condicionais-reported-speech/`.
