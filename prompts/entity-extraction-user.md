# Entity Extraction - User Prompt Template

> Template do prompt de usuário para extração de entidades

## Prompt Template

```
Extraia entidades das transcricoes de conversas da loja "{{ $json.store_name }}".

TRANSCRICOES:
{{ $json.all_text }}

## PASSO 1: Classifique a relevancia comercial

Analise rapidamente: esta transcricao contem interacao comercial cliente-loja?
- Se NAO, retorne: {"classification":"non_commercial","reason":"...","commercial_percentage":0}
- Se SIM, continue para o PASSO 2

## PASSO 2: Extracao de Entidades (apenas se comercial)

## Schema de Output

Para transcricoes NAO-COMERCIAIS:
{"classification":"non_commercial","reason":"string","commercial_percentage":0}

Para transcricoes COMERCIAIS ou MISTAS:
{
  "classification": "commercial",
  "commercial_percentage": 0-100,
  "questions": [{"text":"","frequency":0,"category":"","source_quote":""}],
  "complaints": [{"text":"","severity":"","category":"","source_quote":""}],
  "compliments": [{"text":"","category":"","source_quote":""}],
  "product_mentions": [{"product":"","intent":"","sentiment":"","source_quote":""}],
  "metrics": {"estimated_conversations":0,"sentiment_score":0,"sentiment_label":""}
}

## Categorias Permitidas
- questions.category: "produto" | "preco" | "disponibilidade" | "uso" | "outro"
- complaints.category: "atendimento" | "produto" | "preco" | "disponibilidade" | "outro"
- complaints.severity: "low" | "medium" | "high"
- compliments.category: "atendimento" | "produto" | "ambiente" | "outro"
- product_mentions.intent: "compra" | "duvida" | "reclamacao" | "elogio"
- product_mentions.sentiment: "positive" | "neutral" | "negative"
- metrics.sentiment_label: "positive" | "neutral" | "negative" | "mixed"

Responda APENAS com JSON valido, sem markdown.
```

## Variáveis de Entrada

| Variável | Descrição | Fonte |
|----------|-----------|-------|
| `$json.store_name` | Nome da loja | Build Extraction Prompt node |
| `$json.all_text` | Transcrições concatenadas | Build Extraction Prompt node |

## Schema de Saída

### Transcrição Não-Comercial
```json
{
  "classification": "non_commercial",
  "reason": "conversa pessoal entre funcionarios",
  "commercial_percentage": 0
}
```

### Transcrição Comercial
```json
{
  "classification": "commercial",
  "commercial_percentage": 85,
  "questions": [
    {
      "text": "Tem colágeno hidrolisado?",
      "frequency": 1,
      "category": "disponibilidade",
      "source_quote": "vocês tem colágeno hidrolisado?"
    }
  ],
  "complaints": [],
  "compliments": [
    {
      "text": "Atendimento excelente",
      "category": "atendimento",
      "source_quote": "muito obrigada, vocês atendem muito bem"
    }
  ],
  "product_mentions": [
    {
      "product": "colágeno hidrolisado",
      "intent": "compra",
      "sentiment": "positive",
      "source_quote": "vou levar o colágeno"
    }
  ],
  "metrics": {
    "estimated_conversations": 3,
    "sentiment_score": 0.8,
    "sentiment_label": "positive"
  }
}
```
