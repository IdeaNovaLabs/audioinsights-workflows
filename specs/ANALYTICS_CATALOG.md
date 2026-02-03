# AudioInsights - Catálogo Completo de Análises

## Visão Geral

Este documento lista todas as análises que o AudioInsights pode realizar, organizadas por categoria, nível de agregação e status de implementação.

---

## 📊 Índice de Análises

| # | Análise | Categoria | Status | Workflow |
|---|---------|-----------|--------|----------|
| 1 | Extração de Entidades | Conversas | ✅ Implementado | Batch Reprocess |
| 2 | Análise Estratégica | Oportunidades | ✅ Implementado | Batch Reprocess |
| 3 | Playbook Scoring | Qualidade | 📋 Especificado | Novo workflow |
| 4 | Performance de Vendedores | Pessoas | 📋 Especificado | Novo workflow |
| 5 | Detecção de Anomalias | Alertas | 📝 Planejado | Novo workflow |
| 6 | Análise de Sortimento | Produtos | 📝 Planejado | Melhoria |
| 7 | Análise Competitiva | Mercado | 📝 Planejado | Novo workflow |
| 8 | Análise Temporal | Padrões | 📝 Planejado | Novo workflow |
| 9 | Benchmarking de Lojas | Rede | 📝 Planejado | Novo workflow |
| 10 | Coaching em Tempo Real | Real-time | 🔮 Futuro | Novo workflow |

---

## 1. 📝 Extração de Entidades

**Status**: ✅ Implementado
**Workflow**: `Batch Reprocess Extractions`

### O que analisa

| Entidade | Campos Extraídos | Uso |
|----------|------------------|-----|
| **Perguntas** | texto, frequência, categoria, citação | FAQ, treinamento, conteúdo |
| **Reclamações** | texto, severidade, categoria, citação | Alertas, melhorias |
| **Elogios** | texto, categoria, citação | Best practices, reconhecimento |
| **Menções de Produtos** | produto, intenção, sentimento, citação | Demanda, sortimento |

### Categorias Disponíveis

```yaml
perguntas:
  - produto
  - preco
  - disponibilidade
  - uso
  - outro

reclamacoes:
  - atendimento
  - produto
  - preco
  - disponibilidade
  - outro
  severidade: [low, medium, high]

elogios:
  - atendimento
  - produto
  - ambiente
  - outro

mencoes_produto:
  intencao: [compra, duvida, reclamacao, elogio]
  sentimento: [positive, neutral, negative]
```

### Métricas Derivadas

- Total de conversas estimadas
- Score de sentimento (0-1)
- Label de sentimento (positive/neutral/negative/mixed)
- % de conversas comerciais vs não-comerciais

---

## 2. 🎯 Análise Estratégica

**Status**: ✅ Implementado
**Workflow**: `Batch Reprocess Extractions`

### O que analisa

| Análise | Campos | Uso |
|---------|--------|-----|
| **Oportunidades** | tipo, texto, evidência, prioridade, impacto | Ações de vendas |
| **Ações Recomendadas** | ação, urgência, racional | Task management |
| **Padrões** | padrão, frequência, implicação | Tendências |
| **Resumo Estratégico** | texto livre | Executive summary |

### Tipos de Oportunidade

```yaml
tipos:
  - upsell         # Vender versão premium
  - cross-sell     # Vender complementar
  - melhoria       # Melhorar processo
  - novo-produto   # Adicionar ao sortimento
  - treinamento    # Capacitar equipe
  - processo       # Otimizar operação

prioridades: [low, medium, high]

urgencias:
  - immediate      # Hoje
  - this_week      # Esta semana
  - this_month     # Este mês
```

---

## 3. 📋 Playbook Scoring

**Status**: 📋 Especificado
**Workflow**: `Playbook Scoring` (novo)

### O que analisa

| Checkpoint | Peso | O que avalia |
|------------|------|--------------|
| Saudação | 10% | Cumprimento acolhedor |
| Identificação de Necessidades | 20% | Perguntas para entender cliente |
| Apresentação do Produto | 20% | Benefícios e conexão com necessidade |
| Tratamento de Objeções | 15% | Resposta a dúvidas/resistências |
| Fechamento | 15% | Tentativa de concluir venda |
| Cross-sell | 10% | Oferta de complementar |
| Despedida | 10% | Agradecimento e convite |

### Métricas Geradas

- Score geral (0-100)
- Score por checkpoint
- Pontos fortes identificados
- Áreas de melhoria
- Oportunidades perdidas
- Tipo de conversa (venda, dúvida, reclamação)
- Se venda foi concluída

### Agregações Disponíveis

```yaml
por_conversa:
  - score_individual
  - checkpoints_detalhados

por_vendedor:
  - score_medio
  - checkpoints_medios
  - evolucao_temporal

por_loja:
  - score_medio_loja
  - melhores_vendedores
  - checkpoints_problematicos

por_rede:
  - score_medio_rede
  - ranking_lojas
  - gaps_globais
```

---

## 4. 👤 Performance de Vendedores

**Status**: 📋 Especificado
**Workflow**: `Seller Performance Analytics` (novo)

### O que analisa

| Métrica | Descrição | Fonte |
|---------|-----------|-------|
| Score Geral | Performance agregada | Calculado |
| Conversas | Quantidade de atendimentos | playbook_scores |
| Vendas | Quantidade de fechamentos | playbook_scores |
| Taxa de Conversão | Vendas / Conversas | Calculado |
| Elogios Recebidos | Menções positivas | hourly_extractions |
| Reclamações | Menções negativas | hourly_extractions |
| Score de Satisfação | Calculado de elogios/reclamações | Calculado |

### Rankings Disponíveis

```yaml
rankings:
  - rank_na_loja      # Posição entre colegas
  - rank_na_rede      # Posição global
  - percentil         # Top X%
  - evolucao          # Melhoria vs período anterior

periodos:
  - diario
  - semanal
  - mensal
  - trimestral
```

### Insights Gerados por IA

- Pontos fortes do vendedor
- Áreas para desenvolvimento
- Treinamentos recomendados
- Comparativo com top performers

---

## 5. 🚨 Detecção de Anomalias

**Status**: 📝 Planejado
**Workflow**: `Anomaly Detection & Alerts` (novo)

### O que detecta

| Anomalia | Trigger | Ação |
|----------|---------|------|
| Pico de reclamações | >3x média em 1h | Alerta urgente |
| Queda de sentimento | >20% abaixo média | Alerta warning |
| Padrão de problema | Mesmo tema 5+ vezes | Investigação |
| Vendedor em dificuldade | Score <50 por 3h | Suporte gerente |
| Produto problemático | 3+ reclamações/dia | Review qualidade |

### Canais de Alerta

```yaml
canais:
  - push_notification  # App/PWA
  - whatsapp          # Gerente
  - email             # Supervisor
  - dashboard         # Indicador visual
  - webhook           # Integração externa

prioridades:
  critical:  [push, whatsapp, email]
  warning:   [push, dashboard]
  info:      [dashboard]
```

---

## 6. 📦 Análise de Sortimento

**Status**: 📝 Planejado
**Workflow**: Melhoria no `Batch Reprocess` ou novo

### O que analisa

| Análise | Descrição | Uso |
|---------|-----------|-----|
| Produtos mais pedidos | Ranking de menções | Estoque prioritário |
| Ruptura de estoque | Cliente pediu, não tinha | Compras |
| Demanda latente | Produto não existe no mix | Novos produtos |
| Cross-sell natural | Produtos mencionados juntos | Combos/kits |
| Sazonalidade | Variação de demanda por período | Planejamento |

### Campos Adicionais no Prompt

```yaml
stockout_requests:
  - product_requested: string
  - frequency: number
  - customer_reaction: string
  - alternative_offered: boolean
  - alternative_accepted: boolean

product_associations:
  - product_a: string
  - product_b: string
  - frequency: number
  - context: "comprou_junto" | "perguntou_junto" | "comparou"
```

---

## 7. 🏆 Análise Competitiva

**Status**: 📝 Planejado
**Workflow**: `Competitor Analysis` (novo)

### O que detecta

| Análise | Descrição | Exemplo |
|---------|-----------|---------|
| Menções a concorrentes | Nome de outras lojas | "Na Centauro tá mais barato" |
| Comparação de preço | Cliente comparando valores | "Vi por R$X em outro lugar" |
| Comparação de qualidade | Percepção de produto | "O da marca Y é melhor" |
| Motivo de escolha | Por que veio aqui | "Vim aqui porque..." |
| Risco de churn | Cliente insatisfeito comparando | "Vou ver em outro lugar" |

### Campos Extraídos

```yaml
competitor_mentions:
  - competitor_name: string
  - context: "price" | "quality" | "service" | "location" | "other"
  - sentiment: "favorable_to_us" | "favorable_to_competitor" | "neutral"
  - customer_decision: "stayed" | "left" | "undecided"
  - quote: string
```

---

## 8. ⏰ Análise Temporal

**Status**: 📝 Planejado
**Workflow**: `Temporal Patterns` (novo)

### O que analisa

| Análise | Granularidade | Uso |
|---------|---------------|-----|
| Volume por hora | Hora do dia | Escala de equipe |
| Volume por dia | Dia da semana | Planejamento |
| Picos de movimento | Horários críticos | Reforço de equipe |
| Sazonalidade | Mensal/Anual | Planejamento comercial |
| Correlação eventos | Promoções, feriados | ROI de campanhas |

### Heatmaps Gerados

```yaml
heatmaps:
  - conversas_por_hora_dia       # 24x7 matrix
  - sentimento_por_hora          # Quando clientes estão mais/menos felizes
  - vendas_por_hora              # Horários de pico de conversão
  - reclamacoes_por_hora         # Horários problemáticos
```

---

## 9. 🏪 Benchmarking de Lojas

**Status**: 📝 Planejado
**Workflow**: `Store Benchmarking` (novo)

### O que compara

| Métrica | Descrição | Benchmark |
|---------|-----------|-----------|
| Score médio | Performance geral | Média da rede |
| Taxa de conversão | Eficiência de vendas | Top quartil |
| Satisfação | Sentimento dos clientes | Meta corporativa |
| Aderência playbook | Consistência | Melhor loja |
| Tempo médio | Eficiência de atendimento | Média da rede |

### Rankings Gerados

```yaml
rankings:
  - overall_performance    # Score composto
  - customer_satisfaction  # Baseado em sentimento
  - sales_effectiveness    # Conversão
  - playbook_compliance    # Aderência
  - improvement_rate       # Evolução vs período anterior

visualizacoes:
  - ranking_tabela
  - mapa_de_calor_geografico
  - grafico_radar_comparativo
  - timeline_evolucao
```

---

## 10. 🎯 Coaching em Tempo Real

**Status**: 🔮 Futuro (Phase 3)
**Workflow**: `Real-time Coaching` (novo)

### O que entrega

| Feature | Latência | Canal |
|---------|----------|-------|
| Sugestão de upsell | <5s | App/Smartwatch |
| Alerta de cliente frustrado | <3s | Vibração |
| Dica de produto | <5s | Push notification |
| Score parcial | Real-time | Dashboard live |

### Triggers

```yaml
triggers:
  produto_mencionado:
    action: sugerir_complementar
    latency: <5s

  frustração_detectada:
    action: alerta_gerente + dica_vendedor
    latency: <3s

  objeção_preço:
    action: argumentario_sugerido
    latency: <5s

  interesse_alto:
    action: incentivo_fechamento
    latency: <5s
```

### Requisitos Técnicos

- Streaming transcription (não batch)
- WebSocket para push
- Latência end-to-end <10s
- Speaker diarization em tempo real

---

## 📈 Matriz de Valor vs Complexidade

```
                    VALOR ALTO
                        │
    ┌───────────────────┼───────────────────┐
    │                   │                   │
    │  QUICK WINS       │  STRATEGIC        │
    │                   │                   │
    │  • Sortimento     │  • Playbook ←     │
    │  • Anomalias      │  • Vendedores ←   │
    │                   │  • Real-time      │
    │                   │                   │
────┼───────────────────┼───────────────────┼────
    │                   │                   │
    │  FILL-INS         │  CONSIDER LATER   │
    │                   │                   │
    │  • Temporal       │  • Competitiva    │
    │  • Benchmarking   │                   │
    │                   │                   │
    │                   │                   │
    └───────────────────┼───────────────────┘
                        │
                    VALOR BAIXO

        COMPLEXIDADE     COMPLEXIDADE
           BAIXA            ALTA
```

---

## 🚀 Roadmap de Implementação

### Sprint 1 (Semana 1-2)
- [ ] Workflow: Playbook Scoring
- [ ] Tabela: playbook_scores
- [ ] Dashboard: Aderência ao Playbook

### Sprint 2 (Semana 3-4)
- [ ] Workflow: Seller Performance
- [ ] Tabela: seller_performance
- [ ] Dashboard: Ranking de Vendedores

### Sprint 3 (Semana 5-6)
- [ ] Workflow: Anomaly Detection
- [ ] Melhorias: Sortimento no entity-extraction
- [ ] Alertas: WhatsApp + Push

### Sprint 4 (Semana 7-8)
- [ ] Workflow: Store Benchmarking
- [ ] Workflow: Temporal Patterns
- [ ] Dashboard: Visão Rede

### Futuro (Phase 3)
- [ ] Real-time Coaching
- [ ] Speaker Diarization
- [ ] Mobile App para Vendedores

---

## 📊 Resumo por Stakeholder

### Para o Gerente de Loja
| Análise | Benefício |
|---------|-----------|
| Playbook Scoring | Ver se equipe segue o script |
| Ranking Vendedores | Saber quem precisa de ajuda |
| Anomalias | Ser alertado de problemas |
| Temporal | Otimizar escala |

### Para o Supervisor Regional
| Análise | Benefício |
|---------|-----------|
| Benchmarking | Comparar lojas |
| Best Practices | Replicar o que funciona |
| Tendências | Antecipar problemas |

### Para a Diretoria
| Análise | Benefício |
|---------|-----------|
| Visão Rede | KPIs consolidados |
| Competitiva | Posicionamento |
| ROI | Impacto de ações |

### Para o Vendedor
| Análise | Benefício |
|---------|-----------|
| Score Pessoal | Saber como está indo |
| Dicas de Melhoria | Crescer profissionalmente |
| Ranking | Gamificação |
| Real-time Coaching | Ajuda na hora |

---

*Documento criado em 2026-02-03*
*Última atualização: 2026-02-03*
