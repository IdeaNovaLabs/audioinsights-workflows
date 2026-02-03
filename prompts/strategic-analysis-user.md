# Strategic Analysis - User Prompt Template

> Template do prompt de usuário para análise estratégica

## Prompt Template

```
Analise estrategicamente as conversas da loja "{{ $json.store_name }}".

TRANSCRICOES:
{{ $json.all_text }}

## Schema de Output

Retorne um JSON com:

1. **opportunities**: Oportunidades de negocio
   - text: descricao clara da oportunidade
   - type: "upsell" | "cross-sell" | "melhoria" | "novo-produto" | "treinamento" | "processo"
   - evidence: citacao EXATA das transcricoes
   - priority: "low" | "medium" | "high"
   - potential_impact: descricao do impacto esperado

2. **action_items**: Acoes sugeridas
   - action: o que fazer (verbo no infinitivo)
   - urgency: "immediate" | "this_week" | "this_month"
   - rationale: por que fazer

3. **patterns**: Padroes comportamentais
   - pattern: descricao do padrao
   - frequency: "isolated" | "recurring" | "frequent"
   - implication: o que significa para o negocio

4. **strategic_summary**: Resumo estrategico em 2-3 frases

Responda APENAS com JSON valido, sem markdown.
```

## Variáveis de Entrada

| Variável | Descrição | Fonte |
|----------|-----------|-------|
| `$json.store_name` | Nome da loja | Build Extraction Prompt node |
| `$json.all_text` | Transcrições concatenadas | Build Extraction Prompt node |

## Schema de Saída

```json
{
  "opportunities": [
    {
      "text": "Oportunidade de cross-sell de vitamina D com colágeno",
      "type": "cross-sell",
      "evidence": "cliente perguntou sobre colágeno e mencionou que quer melhorar a pele",
      "priority": "high",
      "potential_impact": "Aumento de 30% no ticket médio para clientes de colágeno"
    }
  ],
  "action_items": [
    {
      "action": "Treinar equipe para sugerir vitamina D junto com colágeno",
      "urgency": "this_week",
      "rationale": "3 clientes de colágeno não foram informados sobre benefício combinado"
    }
  ],
  "patterns": [
    {
      "pattern": "Clientes perguntam frequentemente sobre preço antes de decidir",
      "frequency": "frequent",
      "implication": "Sensibilidade a preço pode indicar necessidade de parcelamento ou promoções"
    }
  ],
  "strategic_summary": "Hora analisada apresenta forte demanda por colágeno com oportunidade clara de cross-sell. Recomenda-se treinamento imediato da equipe para maximizar ticket médio."
}
```

## Tipos de Oportunidade

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `upsell` | Vender versão premium do mesmo produto | Colágeno comum → Colágeno Verisol |
| `cross-sell` | Vender produto complementar | Colágeno + Vitamina D |
| `melhoria` | Melhorar processo ou atendimento | Reduzir tempo de espera |
| `novo-produto` | Sugestão de novo produto para estoque | Cliente procurou produto indisponível |
| `treinamento` | Capacitação da equipe | Conhecimento técnico de produtos |
| `processo` | Otimização de processo operacional | Organização de prateleiras |

## Níveis de Urgência

| Urgência | Prazo | Critério |
|----------|-------|----------|
| `immediate` | Hoje | Perda de venda iminente ou reclamação grave |
| `this_week` | Esta semana | Oportunidade recorrente identificada |
| `this_month` | Este mês | Melhoria estrutural de médio prazo |
