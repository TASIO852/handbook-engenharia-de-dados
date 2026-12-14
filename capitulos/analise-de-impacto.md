# Análise de impacto

Antes de mudar uma tabela, coluna, regra ou pipeline, descubra o que depende dela. A **linhagem** mostra o caminho do dado; a **análise de impacto** usa esse caminho para prever o que quebra.

## Tipos de mudança

| Mudança | Risco típico |
| --- | --- |
| Renomear ou remover coluna | Painéis e consultas quebram |
| Mudar tipo ou regra de cálculo | Números mudam sem ninguém perceber |
| Mudar granularidade (de pedido para item) | Somas duplicadas |
| Mudar horário ou frequência de carga | Dados desatualizados nos consumidores |
| Trocar a origem | Diferenças de cobertura e de definição |

## Fluxo

1. **Mapear os consumidores:** tabelas, views, painéis, APIs e pessoas (linhagem automática mais a lista de donos).
2. **Classificar o impacto:** quebra, mudança de número ou nenhum.
3. **Avisar com antecedência** os donos afetados, com data e o que muda.
4. **Testar em sandbox** com os consumidores críticos.
5. **Publicar com plano de volta** e comparar os números depois (antes e depois).

## Quando a análise não é feita

Painel errado na reunião da diretoria, retrabalho de vários times e perda de confiança no dado, que é o custo mais caro.

## Ferramentas

Linhagem a partir do SQL ([`linhagem.py` do qualidade-dados-ia](https://github.com/TASIO852/qualidade-dados-ia)), catálogo de dados com donos, OpenLineage nos pipelines e dbt (`dbt ls --select +modelo+`).
