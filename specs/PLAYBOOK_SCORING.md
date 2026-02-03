# Workflow Spec: Playbook Scoring

## Visão Geral

Workflow para analisar aderência dos vendedores ao script/playbook de vendas, gerando scores por conversa e por vendedor.

**Prioridade**: 🔴 P1 - Crítico
**Status**: Especificação

---

## Objetivo

Avaliar cada conversa vendedor-cliente quanto à aderência ao playbook de vendas da loja, identificando:
- Quais etapas foram cumpridas
- Quais foram puladas
- Score geral de aderência (0-100)
- Pontos de melhoria específicos

---

## Trigger

| Tipo | Configuração |
|------|--------------|
| Schedule | A cada hora (após Batch Reprocess Extractions) |
| Webhook | POST /playbook-scoring (para reprocessamento) |
| Dependência | Requer `hourly_extractions` populado |

---

## Input

```typescript
interface PlaybookScoringInput {
  store_id: string;
  extraction_hour: string;
  transcription_text: string;
  store_name: string;
}
```

---

## Playbook Checkpoints

### Etapas Padrão (Varejo Geral)

| # | Checkpoint | Peso | Descrição |
|---|------------|------|-----------|
| 1 | `greeting` | 10% | Cumprimento adequado e acolhedor |
| 2 | `needs_identification` | 20% | Perguntas para entender necessidade do cliente |
| 3 | `product_presentation` | 20% | Apresentação de produto com benefícios |
| 4 | `objection_handling` | 15% | Tratamento de dúvidas/objeções |
| 5 | `closing_attempt` | 15% | Tentativa de fechar a venda |
| 6 | `cross_sell_offer` | 10% | Oferta de produto complementar |
| 7 | `farewell` | 10% | Despedida cordial |

### Configuração por Segmento

```yaml
segments:
  produtos_naturais:
    checkpoints:
      - greeting: 10%
      - needs_identification: 20%
      - health_consultation: 15%  # Específico do segmento
      - product_presentation: 15%
      - usage_instructions: 10%   # Específico do segmento
      - objection_handling: 10%
      - closing_attempt: 10%
      - cross_sell_offer: 10%

  moda:
    checkpoints:
      - greeting: 10%
      - style_discovery: 15%      # Específico do segmento
      - product_presentation: 15%
      - fitting_room_offer: 10%   # Específico do segmento
      - objection_handling: 15%
      - closing_attempt: 15%
      - accessories_offer: 10%    # Cross-sell específico
      - farewell: 10%
```

---

## Output Schema

```typescript
interface PlaybookScore {
  // Identificação
  store_id: string;
  extraction_hour: string;
  conversation_id: string;

  // Scores
  overall_score: number;  // 0-100
  checkpoints: {
    greeting: CheckpointResult;
    needs_identification: CheckpointResult;
    product_presentation: CheckpointResult;
    objection_handling: CheckpointResult;
    closing_attempt: CheckpointResult;
    cross_sell_offer: CheckpointResult;
    farewell: CheckpointResult;
  };

  // Análise
  strengths: string[];           // O que foi bem feito
  improvements: string[];        // Pontos de melhoria
  missed_opportunities: string[]; // Oportunidades perdidas

  // Metadados
  conversation_type: 'sale' | 'inquiry' | 'complaint' | 'return' | 'other';
  sale_completed: boolean | null;

  // Vendedor (se identificável)
  seller_name?: string;
  seller_id?: string;
}

interface CheckpointResult {
  completed: boolean;
  score: number;       // 0-100 para este checkpoint
  evidence?: string;   // Citação da transcrição
  notes?: string;      // Observações
}
```

---

## Prompt: System Message

```
Você é um avaliador de qualidade de atendimento especializado em varejo.

## Seu Papel
Analisar transcrições de conversas vendedor-cliente e avaliar a aderência ao playbook de vendas.

## Playbook de Vendas - Checkpoints

1. **SAUDAÇÃO** (10%)
   - Cumprimento cordial e acolhedor
   - Tom de voz positivo
   - Exemplo: "Bom dia! Seja bem-vindo, posso ajudar?"

2. **IDENTIFICAÇÃO DE NECESSIDADES** (20%)
   - Perguntas abertas para entender o cliente
   - Escuta ativa
   - Exemplo: "O que você está procurando hoje?" / "É para você ou para presente?"

3. **APRESENTAÇÃO DO PRODUTO** (20%)
   - Apresentar características e BENEFÍCIOS
   - Conectar com a necessidade identificada
   - Exemplo: "Esse produto é ótimo para [necessidade], porque [benefício]"

4. **TRATAMENTO DE OBJEÇÕES** (15%)
   - Responder dúvidas com segurança
   - Contornar objeções de preço/qualidade
   - Exemplo: "Entendo sua preocupação. Na verdade, [argumento]"

5. **FECHAMENTO** (15%)
   - Tentativa de concluir a venda
   - Senso de urgência ou benefício
   - Exemplo: "Posso separar para você?" / "Vai levar?"

6. **CROSS-SELL** (10%)
   - Oferecer produto complementar
   - Mesmo que cliente recuse
   - Exemplo: "Temos também [produto] que combina muito bem"

7. **DESPEDIDA** (10%)
   - Agradecer independente de compra
   - Convidar para retorno
   - Exemplo: "Obrigado pela visita! Volte sempre"

## Regras de Avaliação

1. **Seja justo**: Avalie apenas o que está explícito na transcrição
2. **Contexto importa**: Uma conversa curta pode não ter todos os checkpoints
3. **Qualidade > Quantidade**: Melhor fazer bem 4 checkpoints do que mal 7
4. **Não penalize**: Se cliente interrompe ou não dá abertura, não penalize vendedor

## Tipos de Conversa

- **sale**: Conversa com intenção de compra
- **inquiry**: Apenas tirando dúvidas
- **complaint**: Reclamação
- **return**: Troca/devolução
- **other**: Não se encaixa nas anteriores

Responda APENAS com JSON válido.
```

---

## Prompt: User Message Template

```
Avalie a aderência ao playbook de vendas na seguinte conversa da loja "{{ $json.store_name }}".

TRANSCRIÇÃO:
{{ $json.transcription_text }}

## Output Esperado

Retorne um JSON com:

1. **overall_score**: Score geral de 0-100
2. **checkpoints**: Avaliação de cada checkpoint
   - completed: boolean
   - score: 0-100
   - evidence: citação exata (se aplicável)
   - notes: observações
3. **strengths**: Lista do que foi bem feito
4. **improvements**: Lista de pontos de melhoria
5. **missed_opportunities**: Oportunidades que o vendedor perdeu
6. **conversation_type**: Tipo da conversa
7. **sale_completed**: Se a venda foi concluída (true/false/null se incerto)
8. **seller_name**: Nome do vendedor se mencionado na conversa

Responda APENAS com JSON válido, sem markdown.
```

---

## Tabela do Banco de Dados

```sql
CREATE TABLE playbook_scores (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_id UUID NOT NULL REFERENCES stores(id),
  extraction_hour TIMESTAMPTZ NOT NULL,

  -- Scores
  overall_score INTEGER NOT NULL CHECK (overall_score >= 0 AND overall_score <= 100),

  -- Checkpoints (JSONB para flexibilidade por segmento)
  checkpoints JSONB NOT NULL,

  -- Análise
  strengths JSONB DEFAULT '[]'::jsonb,
  improvements JSONB DEFAULT '[]'::jsonb,
  missed_opportunities JSONB DEFAULT '[]'::jsonb,

  -- Metadados
  conversation_type VARCHAR(20),
  sale_completed BOOLEAN,
  seller_name VARCHAR(255),
  seller_id UUID REFERENCES sellers(id),

  -- Controle
  llm_model VARCHAR(50) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(store_id, extraction_hour)
);

CREATE INDEX idx_playbook_scores_store ON playbook_scores(store_id);
CREATE INDEX idx_playbook_scores_seller ON playbook_scores(seller_id);
CREATE INDEX idx_playbook_scores_date ON playbook_scores(extraction_hour);
CREATE INDEX idx_playbook_scores_score ON playbook_scores(overall_score);
```

---

## Workflow n8n - Estrutura

```
[Webhook/Schedule Trigger]
        │
        ▼
[Get Hourly Extractions] ──► Busca transcrições da hora
        │
        ▼
[Loop Each Extraction]
        │
        ├──► [AI Agent: Playbook Scoring]
        │           │
        │    [Anthropic: Playbook]
        │
        ▼
[Parse Score JSON]
        │
        ▼
[Save Playbook Score] ──► INSERT/UPSERT no banco
        │
        ▼
[Aggregate Daily Stats] ──► (Opcional) Consolidar stats do dia
```

---

## Métricas Geradas

### Por Conversa
- Score geral (0-100)
- Score por checkpoint
- Oportunidades perdidas

### Por Vendedor (Agregado)
- Score médio diário/semanal/mensal
- Checkpoints mais fortes
- Checkpoints que precisam melhorar
- Evolução ao longo do tempo

### Por Loja (Agregado)
- Score médio da loja
- Comparativo com outras lojas
- Vendedores acima/abaixo da média

### Por Rede (Agregado)
- Score médio da rede
- Melhores lojas
- Checkpoints problemáticos globalmente

---

## Integração com Dashboards

### Visão Loja
```
Aderência Playbook: 78% (+5pts)
┌────────────────────────────────────┐
│ Saudação          ████████░░  85%  │
│ Identificação     ███████░░░  72%  │
│ Apresentação      ████████░░  80%  │
│ Objeções          ██████░░░░  65%  │
│ Fechamento        ███████░░░  70%  │
│ Cross-sell        █████░░░░░  48%  │ ← Ponto de atenção
│ Despedida         █████████░  92%  │
└────────────────────────────────────┘
```

### Feed de Insights
- "Cross-sell está 30% abaixo da meta - treinar equipe"
- "Vendedor João não está identificando necessidades"
- "Loja Centro tem melhor score de fechamento da rede"

---

## Configuração do Modelo

- **Modelo**: Claude Haiku 4.5
- **Temperature**: 0.2 (mais consistente para scoring)
- **Max Tokens**: 2000
- **Max Iterations**: 2

---

## Dependências

- [x] Tabela `transcriptions` com dados
- [x] Workflow `Batch Reprocess Extractions` funcionando
- [ ] Tabela `playbook_scores` criada
- [ ] (Opcional) Tabela `sellers` para vincular vendedores
- [ ] (Opcional) Playbook customizado por segmento/loja

---

*Especificação criada em 2026-02-03*
