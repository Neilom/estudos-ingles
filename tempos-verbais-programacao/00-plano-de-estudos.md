---
guia: Tempos verbais do inglês para quem programa
carga_semanal: 15h
duracao: 3 semanas
tempo_conteudo: 36h
tempo_total_com_revisao: 45h
atualizado_em: 2026-08-01
---

# Plano de estudos

Cronograma calculado para **15h/semana** (informado por você). São 36h de conteúdo
mais 9h de revisão e produção escrita, distribuídas em 3 semanas de 5 dias × 3h.

## Ordem de leitura

A ordem numérica **já respeita todos os pré-requisitos** — siga de 01 a 12 sem pular.
O grafo de dependências:

```
01 Fundamentos (formas verbais e aspecto)   ← base de tudo
 ├── 02 Present simple
 │    └── 03 Present continuous
 ├── 04 Past simple
 │    ├── 05 Past continuous
 │    └── 06 Present perfect simple
 │         └── 07 Present perfect continuous
 └── 08 Past perfect            ← precisa de 04 + 05 + 06
      (02 + 03) → 09 Futuro I
                   └── 10 Futuro II
      (01…10)   → 11 Voz passiva
      (01…10)   → 12 If/time clauses, reported speech, modais no passado
```

Dois pontos que valem a atenção:

- **Não comece pelo 06 (present perfect)** sem ter fechado o 04 (past simple). Metade
  dos erros de present perfect é na verdade erro de fronteira com o past simple.
- **11 e 12 são de síntese.** Eles atravessam todos os tempos, então só rendem depois
  que 01–10 estiverem no lugar. Deixe-os no fim mesmo se a passiva parecer urgente.

## Cronograma — 3 semanas, 15h/semana

### Semana 1 — presente e passado simples (15h)

| Dia | Tópico | Tempo | Entregável do dia |
|-----|--------|-------|-------------------|
| 1 | 01 Fundamentos | 3h30 | Tabela dos 30 irregulares escrita de memória |
| 2 | 02 Present simple | 2h30 | 5 frases de documentação de API descrevendo comportamento do sistema |
| 3 | 03 Present continuous | 2h30 | Seu standup real escrito em inglês, contrastando com o present simple |
| 4 | 04 Past simple | 3h30 | Uma timeline de incidente (5 eventos) com horário |
| 5 | **Revisão** | 3h | Refazer os exercícios errados de 01–04 + reescrever o standup do dia 3 |

**Marco 1 (fim da semana 1):** você consegue escrever um standup completo — o que fez
ontem (past simple), o que está fazendo (present continuous) e como o sistema se
comporta (present simple) — sem consultar o guia.

### Semana 2 — aspecto perfeito e passado composto (15h)

| Dia | Tópico | Tempo | Entregável do dia |
|-----|--------|-------|-------------------|
| 6 | 05 Past continuous | 2h30 | 5 frases de cenário de fundo de incidente com `when`/`while` |
| 7 | 06 Present perfect simple | 3h30 | Uma descrição de PR usando `I've …`, `already`, `yet`, `since`/`for` |
| 8 | 07 Present perfect continuous | 3h30 | Um update de investigação em andamento no Slack |
| 9 | 08 Past perfect | 2h30 | Um parágrafo de root cause analysis com ordem de eventos |
| 10 | **Revisão** | 3h | Drill do par present perfect x past simple + refazer exercícios errados de 05–08 |

**Marco 2 (fim da semana 2):** você escolhe entre past simple, present perfect e past
perfect sem hesitar, e escreve um post-mortem curto com a ordem de eventos correta.

### Semana 3 — futuro, passiva e síntese (15h)

| Dia | Tópico | Tempo | Entregável do dia |
|-----|--------|-------|-------------------|
| 11 | 09 Futuro I + 10 Futuro II | 4h | Um plano de release: compromisso em Slack + janela de manutenção + prazo com `by` |
| 12 | 11 Voz passiva (parte 1) | 2h | Converter 10 frases suas de ativa para passiva e julgar qual versão é melhor |
| 13 | 11 Voz passiva (parte 2) | 1h30 | Release notes de um release real seu, em inglês |
| 14 | 12 If/time clauses, reported speech, modais | 4h30 | 3 comentários de code review com hedging + 1 contrafactual de post-mortem |
| 15 | **Revisão final** | 3h | Todos os checklists de domínio dos 12 tópicos, marcando o que ainda falha |

**Marco 3 (fim da semana 3):** você escreve um post-mortem blameless completo — passiva
para não apontar pessoas, past perfect para a ordem dos fatos, 3rd conditional para o
contrafactual, e modais perfeitos nos action items.

## Marcos de revisão espaçada

Repetição espaçada importa mais que releitura. Agende:

| Quando | O que revisar | Tempo |
|--------|---------------|-------|
| Fim de cada dia de estudo | O `## Checklist de domínio` do tópico do dia | 10 min |
| Fim de cada semana | Só os exercícios que você errou naquela semana | 3h (já no cronograma) |
| +7 dias após a semana 3 | `## Pegadinhas` dos 12 tópicos, de uma vez | 1h30 |
| +30 dias após a semana 3 | Refazer os `exercicios.md` de 04, 06, 07 e 12 (os que mais confundem) | 2h |
| Contínuo | Escrever seu standup e suas descrições de PR em inglês, mesmo quando o time é brasileiro | 5 min/dia |

## Se você tiver menos tempo numa semana

Corte na seguinte ordem, sem culpa:

1. Os entregáveis escritos (mas não os exercícios).
2. Tópico 10 (Futuro II) — o future perfect continuous é o item de menor retorno prático.
3. Tópico 05 (Past continuous) — você sobrevive bem com past simple até fechar o resto.

**Não corte:** 01, 04, 06 e 12. São os que sustentam todo o resto e onde estão os erros
que mais aparecem em texto de trabalho.
