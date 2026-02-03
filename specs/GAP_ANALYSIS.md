# AudioInsights - Gap Analysis: Prompts vs Site Promises

## Resumo Executivo

Análise comparativa entre o que o site [audioinsights.com.br](https://www.audioinsights.com.br) promete e o que os workflows atuais entregam.

**Data da Análise**: 2026-02-03
**Workflow Analisado**: `[AudioInsights] Batch Reprocess Extractions` (qka93P6bawpq2Bx5)

---

## Status Atual dos Prompts

### ✅ Funcionalidades Implementadas

| Feature | Prompt | Campo de Saída |
|---------|--------|----------------|
| Perguntas de clientes | entity-extraction | `questions[]` |
| Reclamações com severidade | entity-extraction | `complaints[]` |
| Elogios categorizados | entity-extraction | `compliments[]` |
| Menções de produtos | entity-extraction | `product_mentions[]` |
| Sentiment score/label | entity-extraction | `metrics.sentiment_*` |
| Filtro de relevância comercial | entity-extraction | `classification` |
| Oportunidades de negócio | strategic-analysis | `opportunities[]` |
| Ações recomendadas | strategic-analysis | `action_items[]` |
| Padrões comportamentais | strategic-analysis | `patterns[]` |
| Resumo estratégico | strategic-analysis | `strategic_summary` |

---

## Gaps Identificados

### 🔴 Prioridade 1 - Crítico (Features Principais do Site)

#### 1.1 Aderência ao Playbook / Script de Vendas

**O que o site promete:**
> "Estão seguindo o padrão? Veja se o script está sendo usado"
> Dashboard mostra: "Aderência Playbook: 78%"

**Gap**: Não há análise de checkpoints do playbook de vendas.

**Impacto**: Feature central prometida no site, aparece em múltiplos dashboards.

**Solução**: Novo workflow `Playbook Scoring`

---

#### 1.2 Ranking e Performance de Vendedores

**O que o site promete:**
> "Quem tá vendendo bem e quem não tá - Ranking de lojas e vendedores"
> Dashboard mostra ranking com: Nome, Score, Satisfação, Conversão

**Gap**: Prompts não identificam vendedores nem calculam métricas individuais.

**Impacto**: Impossível gerar rankings e dashboards de performance individual.

**Solução**: Novo workflow `Seller Performance Analytics`

---

### 🟡 Prioridade 2 - Importante (Features de Dashboard)

#### 2.1 Objeções de Preço Específicas

**O que o site promete:**
> "Objeção de preço cresceu 15% essa semana — revisar argumentário"

**Gap**: `complaints` não categoriza objeções de preço separadamente.

**Solução**: Adicionar campo `price_objections[]` no entity-extraction ou criar workflow específico.

---

#### 2.2 Cross-sell Não Oferecido

**O que o site promete:**
> "Vendedor João não ofereceu acessório em 4 das últimas 5 vendas"
> "23 lojas não estão oferecendo produto complementar após experimentação"

**Gap**: Detecta oportunidades, mas não detecta quando vendedor **falhou** em oferecer.

**Solução**: Integrar com Playbook Scoring (checkpoint: cross_sell_offer)

---

#### 2.3 Demanda Não Atendida (Ruptura de Estoque)

**O que o site promete:**
> "Clientes perguntando por tamanho GG em 18 lojas — verificar estoque"
> "Cliente pediu e não tinha? Você fica sabendo"

**Gap**: `product_mentions` não diferencia produtos disponíveis de indisponíveis.

**Solução**: Adicionar campo `stockout_requests[]` ou `unavailable_products[]`

---

#### 2.4 Alertas de Anomalias

**O que o site promete:**
> "Loja Shopping Iguatemi: 8 reclamações sobre fila no caixa hoje"
> "Loja Morumbi: sentimento negativo 40% acima da média"

**Gap**: Workflows não geram alertas automáticos para anomalias.

**Solução**: Novo workflow `Anomaly Detection & Alerts`

---

### 🟢 Prioridade 3 - Nice-to-Have

#### 3.1 Promoções Expiradas

**O que o site mostra:**
> "3 clientes perguntaram sobre promoção que acabou ontem"

**Gap**: Não há detecção de menções a campanhas/promoções.

**Solução**: Adicionar `campaign_mentions[]` no strategic-analysis.

---

#### 3.2 Tempo Médio de Atendimento

**O que o site mostra:**
> "Tempo Médio: 4:32 (-45s)"

**Gap**: Requer diarização + timestamps, não apenas extração de texto.

**Solução**: Implementar após speaker diarization (Phase 2).

---

## Matriz de Cobertura

| Categoria | Cobertura Atual | Prioridade | Workflow Proposto |
|-----------|-----------------|------------|-------------------|
| Entidades básicas | 90% | - | Já implementado |
| Análise estratégica | 70% | P2 | Melhorias incrementais |
| **Playbook/Script** | **0%** | **P1** | `playbook-scoring` |
| **Performance vendedor** | **0%** | **P1** | `seller-performance` |
| Ruptura/Sortimento | 30% | P2 | Melhoria em entity-extraction |
| Alertas/Anomalias | 20% | P2 | `anomaly-alerts` |
| Campanhas/Promoções | 0% | P3 | Melhoria em strategic-analysis |

---

## Próximos Passos

### Fase 1 - Workflows Críticos (P1)
1. [ ] Criar spec do workflow `Playbook Scoring`
2. [ ] Criar spec do workflow `Seller Performance Analytics`
3. [ ] Implementar workflows no n8n
4. [ ] Criar tabelas no banco para novos dados

### Fase 2 - Melhorias Incrementais (P2)
5. [ ] Adicionar `price_objections` ao entity-extraction
6. [ ] Adicionar `stockout_requests` ao entity-extraction
7. [ ] Criar workflow `Anomaly Detection & Alerts`

### Fase 3 - Features Complementares (P3)
8. [ ] Adicionar `campaign_mentions` ao strategic-analysis
9. [ ] Implementar speaker diarization para tempo médio

---

## Dependências

| Workflow | Depende de |
|----------|------------|
| Playbook Scoring | Transcrições (já existe) |
| Seller Performance | Playbook Scoring + cadastro de vendedores |
| Anomaly Alerts | Daily Insights + baseline de métricas |

---

*Documento gerado em 2026-02-03*
