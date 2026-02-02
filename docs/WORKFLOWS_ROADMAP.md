# AudioInsights Workflows - Roadmap para Enterprise

## Visão Geral

Este documento descreve a evolução dos workflows n8n para suportar features enterprise, incluindo real-time coaching, métricas de vendedores e integrações avançadas.

## Arquitetura de Workflows

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CAMADA DE CAPTURA (Existente)                  │
├─────────────────────────────────────────────────────────────────────┤
│  [STT Processor]  →  5min poll  →  Whisper  →  transcriptions       │
│  [Health Monitor] →  10min poll →  Alertas WhatsApp                 │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                      CAMADA DE ANÁLISE (Existente)                  │
├─────────────────────────────────────────────────────────────────────┤
│  [Hourly Extraction]  →  LLM Dual  →  hourly_extractions            │
│  [Daily Insights]     →  LLM      →  daily_insights + WhatsApp      │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                      CAMADA ENTERPRISE (Nova)                       │
├─────────────────────────────────────────────────────────────────────┤
│  [Real-time Coaching]    →  Webhook  →  LLM  →  Push Notifications  │
│  [Seller Metrics]        →  Daily    →  Aggregation + Rankings      │
│  [Network Analytics]     →  Daily    →  Cross-store insights        │
│  [Gamification Engine]   →  Event    →  Achievements + Leaderboards │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Workflows Existentes

### 1. STT Processor
- **Trigger**: A cada 5 minutos
- **Função**: S3 → Whisper → PostgreSQL
- **Status**: ✅ Produção

### 2. Hourly Extraction
- **Trigger**: A cada hora
- **Função**: Dual LLM (entities + strategic)
- **Status**: ✅ Produção

### 3. Daily Insights
- **Trigger**: 22h diário
- **Função**: Consolidação + WhatsApp
- **Status**: ✅ Produção

### 4. Health Monitor
- **Trigger**: A cada 10 minutos
- **Função**: Alertas de gap
- **Status**: ✅ Produção

### 5. Batch Reprocess
- **Trigger**: Manual
- **Função**: Reprocessamento em lote
- **Status**: ✅ Disponível

---

## Novos Workflows Enterprise

### 1. Real-time Coaching Pipeline

**Arquivo**: `audioinsights-realtime-coaching.json`

**Propósito**: Análise em tempo real de transcrições para coaching de vendedores.

**Trigger**: Webhook (POST /coaching/transcription)

**Fluxo**:
```
[Webhook] → [Valida Seller] → [Busca Contexto] → [LLM Analysis]
                                                       ↓
                                   ┌───────────────────┴───────────────┐
                                   ↓                                   ↓
                           [Salva Tips]                    [Atualiza Métricas]
                                   ↓
                        [Push Notification]
                        (se high priority)
```

**Output**:
```json
{
  "tips": [
    {
      "type": "upsell",
      "priority": "high",
      "message": "Cliente mencionou 'pele seca'",
      "action": "Ofereça kit hidratação"
    }
  ],
  "playbook_score": 85,
  "sentiment": 0.78,
  "current_stage": "benefits"
}
```

**Latência Target**: < 5 segundos end-to-end

---

### 2. Seller Daily Metrics

**Arquivo**: `audioinsights-seller-metrics.json`

**Propósito**: Agregação diária de métricas por vendedor.

**Trigger**: Diário à meia-noite (processa dia anterior)

**Fluxo**:
```
[Schedule] → [Get Sellers] → [Loop]
                               ↓
              ┌────────────────┴────────────────┐
              ↓                                 ↓
    [Conversation Metrics]            [Coaching Metrics]
              ↓                                 ↓
              └────────────────┬────────────────┘
                               ↓
                       [Merge & Save]
                               ↓
                    [Calculate Rankings]
                               ↓
                    [Check Achievements]
```

**Métricas Agregadas**:
- `conversation_count`
- `avg_playbook_score`
- `avg_sentiment`
- `upsell_attempts` / `upsell_successes`
- `coaching_tips_received` / `coaching_tips_acted`
- `rank_in_store` / `rank_in_network`

---

### 3. Network Analytics (Planejado)

**Propósito**: Insights cross-store para gestores de rede.

**Trigger**: Diário às 6h

**Métricas**:
- Ranking de lojas
- Comparativos de performance
- Anomalias detectadas
- Oportunidades de rede

---

### 4. Gamification Engine (Planejado)

**Propósito**: Sistema de achievements e badges.

**Trigger**: Event-driven

**Achievements**:
| Badge | Critério |
|-------|----------|
| `first_sale` | Primeira venda registrada |
| `streak_7` | 7 dias consecutivos |
| `top_seller_day` | #1 do dia na loja |
| `playbook_master` | Score ≥ 95% |
| `sentiment_star` | Sentimento ≥ 90% |

---

## Schema de Banco Necessário

```sql
-- Tabela de vendedores
CREATE TABLE sellers (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id text REFERENCES stores(id),
  name text NOT NULL,
  employee_id text,
  voice_enrolled boolean DEFAULT false,
  is_active boolean DEFAULT true,
  created_at timestamptz DEFAULT now()
);

-- Conversas por vendedor
CREATE TABLE seller_conversations (
  id bigint PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  seller_id uuid REFERENCES sellers(id),
  transcription_id bigint REFERENCES transcriptions(id),
  talk_time_ratio real,
  playbook_score real,
  sentiment_achieved real,
  current_stage text,
  upsell_attempted boolean DEFAULT false,
  upsell_succeeded boolean,
  created_at timestamptz DEFAULT now()
);

-- Métricas diárias
CREATE TABLE seller_daily_metrics (
  id bigint PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  seller_id uuid REFERENCES sellers(id),
  metric_date date NOT NULL,
  conversation_count int DEFAULT 0,
  avg_playbook_score real,
  avg_sentiment real,
  upsell_attempts int DEFAULT 0,
  upsell_successes int DEFAULT 0,
  coaching_tips_received int DEFAULT 0,
  coaching_tips_acted int DEFAULT 0,
  rank_in_store int,
  rank_in_network int,
  UNIQUE(seller_id, metric_date)
);

-- Tips de coaching
CREATE TABLE coaching_tips (
  id bigint PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  seller_id uuid REFERENCES sellers(id),
  transcription_id bigint REFERENCES transcriptions(id),
  tip_type text NOT NULL,
  message text NOT NULL,
  context text,
  priority text DEFAULT 'medium',
  delivered_at timestamptz,
  acted_upon boolean,
  created_at timestamptz DEFAULT now()
);

-- Achievements
CREATE TABLE seller_achievements (
  id bigint PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  seller_id uuid REFERENCES sellers(id),
  achievement_type text NOT NULL,
  achieved_at timestamptz DEFAULT now(),
  metadata jsonb DEFAULT '{}',
  UNIQUE(seller_id, achievement_type, DATE(achieved_at))
);
```

---

## Configuração de Ambiente

### Variáveis Necessárias

```env
# Push Notifications (Pusher ou similar)
PUSHER_URL=https://api.pusher.com
PUSHER_APP_ID=your_app_id
PUSHER_KEY=your_key
PUSHER_SECRET=your_secret

# WebSocket Server (alternativa)
WS_SERVER_URL=wss://your-websocket-server.com
```

---

## Roadmap de Implementação

### Fase 1: Foundation (Sprint 1)
- [x] Schema de sellers e métricas
- [x] Real-time Coaching workflow
- [x] Seller Metrics workflow
- [ ] Migração de banco

### Fase 2: Integration (Sprint 2)
- [ ] Integração com diarization (collector)
- [ ] Push notification service
- [ ] WebSocket para frontend

### Fase 3: Analytics (Sprint 3)
- [ ] Network Analytics workflow
- [ ] Cross-store insights
- [ ] Anomaly detection

### Fase 4: Gamification (Sprint 4)
- [ ] Gamification Engine workflow
- [ ] Achievement notifications
- [ ] Leaderboard API

---

## Performance Targets

| Workflow | Latência | Frequência |
|----------|----------|------------|
| Real-time Coaching | < 5s | Per transcription |
| Seller Metrics | < 10min | Daily |
| Network Analytics | < 30min | Daily |
| Gamification | < 1s | Event-driven |

---

*Documento criado: 2026-02-02*
*Versão: 1.0*
