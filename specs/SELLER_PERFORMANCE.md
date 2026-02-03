# Workflow Spec: Seller Performance Analytics

## Visão Geral

Workflow para agregar métricas de performance por vendedor, gerando rankings e insights individuais.

**Prioridade**: 🔴 P1 - Crítico
**Status**: Especificação

---

## Objetivo

Consolidar métricas de performance por vendedor para:
- Gerar rankings diários/semanais/mensais
- Identificar top performers e quem precisa de coaching
- Tracking de evolução individual
- Comparativo entre vendedores da mesma loja

---

## Trigger

| Tipo | Configuração |
|------|--------------|
| Schedule | Diário às 23h (após fechamento) |
| Webhook | POST /seller-metrics (para recálculo) |
| Dependência | Requer `playbook_scores` e `hourly_extractions` |

---

## Input

```typescript
interface SellerPerformanceInput {
  store_id: string;
  date: string;  // YYYY-MM-DD
  period: 'daily' | 'weekly' | 'monthly';
}
```

---

## Métricas por Vendedor

### Métricas Diretas (do Playbook Scoring)

| Métrica | Fonte | Cálculo |
|---------|-------|---------|
| `playbook_score_avg` | playbook_scores | Média dos scores |
| `conversations_count` | playbook_scores | COUNT de registros |
| `sales_completed` | playbook_scores | COUNT onde sale_completed=true |
| `conversion_rate` | playbook_scores | sales_completed / conversations_count |

### Métricas Derivadas (do Entity Extraction)

| Métrica | Fonte | Cálculo |
|---------|-------|---------|
| `compliments_received` | hourly_extractions | SUM de elogios ao vendedor |
| `complaints_received` | hourly_extractions | SUM de reclamações |
| `upsell_attempts` | playbook_scores | COUNT cross_sell_offer=true |
| `upsell_success_rate` | cruzamento | Upsells aceitos / tentados |

### Métricas de Checkpoint

| Métrica | Descrição |
|---------|-----------|
| `greeting_score` | Score médio de saudação |
| `needs_id_score` | Score de identificação de necessidades |
| `presentation_score` | Score de apresentação |
| `objection_score` | Score de tratamento de objeções |
| `closing_score` | Score de fechamento |
| `crosssell_score` | Score de cross-sell |

---

## Output Schema

```typescript
interface SellerPerformance {
  // Identificação
  seller_id: string;
  seller_name: string;
  store_id: string;
  store_name: string;
  period: 'daily' | 'weekly' | 'monthly';
  period_start: string;
  period_end: string;

  // Métricas Principais
  overall_score: number;           // 0-100
  conversations_count: number;
  sales_completed: number;
  conversion_rate: number;         // 0-100%

  // Métricas de Playbook
  playbook_score_avg: number;
  checkpoints: {
    greeting: number;
    needs_identification: number;
    product_presentation: number;
    objection_handling: number;
    closing_attempt: number;
    cross_sell_offer: number;
    farewell: number;
  };

  // Métricas de Satisfação
  compliments_received: number;
  complaints_received: number;
  satisfaction_score: number;      // Calculado

  // Rankings
  rank_in_store: number;
  rank_in_network: number;
  percentile: number;              // Top X%

  // Tendência
  score_change: number;            // vs período anterior
  trend: 'improving' | 'stable' | 'declining';

  // Insights
  strengths: string[];
  areas_for_improvement: string[];
  recommended_training: string[];
}
```

---

## Tabela do Banco de Dados

```sql
CREATE TABLE seller_performance (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id UUID NOT NULL REFERENCES sellers(id),
  store_id UUID NOT NULL REFERENCES stores(id),

  -- Período
  period VARCHAR(10) NOT NULL,  -- daily, weekly, monthly
  period_start DATE NOT NULL,
  period_end DATE NOT NULL,

  -- Métricas Principais
  overall_score INTEGER NOT NULL,
  conversations_count INTEGER NOT NULL DEFAULT 0,
  sales_completed INTEGER NOT NULL DEFAULT 0,
  conversion_rate DECIMAL(5,2) DEFAULT 0,

  -- Playbook
  playbook_score_avg DECIMAL(5,2),
  checkpoints JSONB,

  -- Satisfação
  compliments_received INTEGER DEFAULT 0,
  complaints_received INTEGER DEFAULT 0,
  satisfaction_score DECIMAL(5,2),

  -- Rankings
  rank_in_store INTEGER,
  rank_in_network INTEGER,
  percentile DECIMAL(5,2),

  -- Tendência
  score_change DECIMAL(5,2),
  trend VARCHAR(20),

  -- Insights (gerados por IA)
  strengths JSONB DEFAULT '[]'::jsonb,
  areas_for_improvement JSONB DEFAULT '[]'::jsonb,
  recommended_training JSONB DEFAULT '[]'::jsonb,

  -- Controle
  created_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(seller_id, period, period_start)
);

CREATE INDEX idx_seller_perf_seller ON seller_performance(seller_id);
CREATE INDEX idx_seller_perf_store ON seller_performance(store_id);
CREATE INDEX idx_seller_perf_period ON seller_performance(period, period_start);
CREATE INDEX idx_seller_perf_rank ON seller_performance(rank_in_store);
```

---

## Workflow n8n - Estrutura

```
[Schedule: 23h Daily]
        │
        ▼
[Get Active Stores]
        │
        ▼
[Loop Each Store]
        │
        ├──► [Aggregate Playbook Scores] ──► Por vendedor
        │
        ├──► [Aggregate Entity Metrics] ──► Elogios/Reclamações
        │
        ├──► [Calculate Rankings] ──► Rank na loja
        │
        ├──► [Compare with Previous Period] ──► Tendência
        │
        ├──► [AI: Generate Insights] ──► Pontos fortes/fracos
        │
        ▼
[Save Seller Performance]
        │
        ▼
[Calculate Network Rankings] ──► Rank global
        │
        ▼
[Update Leaderboard]
```

---

## Prompt para Geração de Insights

```
Você é um coach de vendas analisando a performance de um vendedor.

## Dados do Vendedor: {{ $json.seller_name }}

- Score Geral: {{ $json.playbook_score_avg }}
- Conversas: {{ $json.conversations_count }}
- Vendas: {{ $json.sales_completed }}
- Taxa de Conversão: {{ $json.conversion_rate }}%

## Scores por Checkpoint:
- Saudação: {{ $json.checkpoints.greeting }}
- Identificação: {{ $json.checkpoints.needs_identification }}
- Apresentação: {{ $json.checkpoints.product_presentation }}
- Objeções: {{ $json.checkpoints.objection_handling }}
- Fechamento: {{ $json.checkpoints.closing_attempt }}
- Cross-sell: {{ $json.checkpoints.cross_sell_offer }}

## Satisfação:
- Elogios: {{ $json.compliments_received }}
- Reclamações: {{ $json.complaints_received }}

## Tarefa

Gere insights acionáveis:

1. **strengths**: 2-3 pontos fortes (checkpoints acima de 80)
2. **areas_for_improvement**: 2-3 áreas para melhorar (checkpoints abaixo de 70)
3. **recommended_training**: 1-2 sugestões de treinamento específico

Responda em JSON:
{
  "strengths": ["...", "..."],
  "areas_for_improvement": ["...", "..."],
  "recommended_training": ["...", "..."]
}
```

---

## Dashboards Gerados

### Ranking de Vendedores (Visão Loja)

```
┌─────────────────────────────────────────────────────────────┐
│  #   Vendedor        Score   Conv%   Satisf   Trend        │
├─────────────────────────────────────────────────────────────┤
│  1   Ana Silva        89      96%     92%      ↑ +5        │
│  2   João Santos      76      88%     85%      → 0         │
│  3   Maria Oliveira   72      72%     68%      ↓ -3        │
│  4   Pedro Lima       65      65%     61%      ↑ +2        │
└─────────────────────────────────────────────────────────────┘
```

### Perfil Individual do Vendedor

```
┌─────────────────────────────────────────────────────────────┐
│  Ana Silva - Shopping Iguatemi                              │
│  Score: 89 (Top 5% da rede)                                 │
├─────────────────────────────────────────────────────────────┤
│  Pontos Fortes:                                             │
│  ✓ Excelente identificação de necessidades                 │
│  ✓ Alta taxa de fechamento                                  │
│                                                             │
│  Oportunidades:                                             │
│  ⚠ Cross-sell pode melhorar (48% vs meta 70%)              │
│                                                             │
│  Sugestão: Treinamento de produtos complementares          │
└─────────────────────────────────────────────────────────────┘
```

---

## Dependências

- [ ] Tabela `sellers` com cadastro de vendedores
- [ ] Workflow `Playbook Scoring` funcionando
- [ ] Identificação de vendedor na transcrição (ou voice enrollment)

---

## Considerações

### Identificação de Vendedores

Opções para identificar o vendedor:
1. **Nome mencionado na conversa**: "Oi, sou a Ana, posso ajudar?"
2. **Voice enrollment**: Cadastro de voz do vendedor (futuro)
3. **Horário/escala**: Cruzar com escala de trabalho
4. **Atribuição manual**: Gerente atribui no app

### Privacidade

- Métricas são para coaching, não punição
- Vendedor tem acesso às próprias métricas
- Ranking pode ser opt-in por loja

---

*Especificação criada em 2026-02-03*
