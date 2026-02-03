# AudioInsights - Especificações de Workflows

Documentação técnica e especificações para os workflows de análise do AudioInsights.

## Documentos

| Documento | Descrição |
|-----------|-----------|
| [ANALYTICS_CATALOG.md](./ANALYTICS_CATALOG.md) | **Catálogo completo** de todas as análises disponíveis e planejadas |
| [GAP_ANALYSIS.md](./GAP_ANALYSIS.md) | Análise de gaps entre promessas do site e implementação atual |
| [PLAYBOOK_SCORING.md](./PLAYBOOK_SCORING.md) | Spec do workflow de análise de aderência ao playbook |
| [SELLER_PERFORMANCE.md](./SELLER_PERFORMANCE.md) | Spec do workflow de métricas de vendedores |

## Status dos Workflows

### ✅ Implementados
- `Batch Reprocess Extractions` - Extração de entidades + análise estratégica

### 📋 Especificados (Prontos para Implementar)
- `Playbook Scoring` - Avaliação de aderência ao script de vendas
- `Seller Performance Analytics` - Métricas e rankings de vendedores

### 📝 Planejados
- `Anomaly Detection & Alerts` - Detecção de anomalias e alertas
- `Store Benchmarking` - Comparativo entre lojas
- `Temporal Patterns` - Análise de padrões temporais
- `Competitor Analysis` - Análise competitiva

### 🔮 Futuro (Phase 3)
- `Real-time Coaching` - Coaching em tempo real para vendedores

## Roadmap

```
Semana 1-2: Playbook Scoring
Semana 3-4: Seller Performance
Semana 5-6: Anomaly Detection + Melhorias Sortimento
Semana 7-8: Store Benchmarking + Temporal Patterns
```

## Como Usar

1. Consulte o [ANALYTICS_CATALOG.md](./ANALYTICS_CATALOG.md) para visão geral
2. Use as specs individuais para implementação no n8n
3. Crie os prompts na pasta `../prompts/` seguindo o padrão existente

---

*Última atualização: 2026-02-03*
