# AudioInsights - Prompts de IA

Prompts utilizados nos workflows de processamento de transcrições.

## Workflow: Batch Reprocess Extractions

Workflow ID: `qka93P6bawpq2Bx5`

### Extração de Entidades

| Arquivo | Descrição |
|---------|-----------|
| [entity-extraction-system.md](./entity-extraction-system.md) | System prompt para classificação e extração |
| [entity-extraction-user.md](./entity-extraction-user.md) | User prompt template com schema de output |

**Objetivo**: Extrair entidades de conversas de lojas (perguntas, reclamações, elogios, menções de produtos) com filtro de relevância comercial.

### Análise Estratégica

| Arquivo | Descrição |
|---------|-----------|
| [strategic-analysis-system.md](./strategic-analysis-system.md) | System prompt para análise de negócio |
| [strategic-analysis-user.md](./strategic-analysis-user.md) | User prompt template com schema de output |

**Objetivo**: Identificar oportunidades de negócio, padrões comportamentais e ações recomendadas baseadas em evidências das conversas.

## Modelo Utilizado

- **Provedor**: Anthropic
- **Modelo**: Claude Haiku 4.5 (`claude-haiku-4-5-20251001`)
- **Credencial**: `Anthropic-Autocache`
- **Configuração**:
  - Temperature: 0.3 (mais determinístico)
  - Max Tokens: 2500
  - Max Iterations: 3

## Arquitetura no n8n

```
[Build Extraction Prompt]
         │
         ├──► [AI Agent: Entity Extraction] ──► [Parse Entities]
         │           │
         │    [Anthropic: Entities]
         │    (ai_languageModel)
         │
         └──► [AI Agent: Strategic Analysis] ──► [Parse Strategic]
                     │
              [Anthropic: Strategic]
              (ai_languageModel)
```

## Atualizando Prompts

1. Edite o arquivo markdown correspondente
2. Copie o conteúdo do bloco de código para o node no n8n
3. Teste com uma execução manual
4. Valide o output JSON

## Versionamento

Os prompts são versionados junto com o repositório. Alterações significativas devem ser documentadas no commit.
