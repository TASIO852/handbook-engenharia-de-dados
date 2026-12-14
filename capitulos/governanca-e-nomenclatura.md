# Governança: camadas e nomenclatura

## Camadas do data lake

| Camada | O que guarda | Regra |
| --- | --- | --- |
| Landing | O arquivo ou evento exatamente como chegou | Temporária; nunca é consultada por usuários |
| Raw | Cópia fiel da origem, com histórico | Atualizada por `MERGE` com a origem; sem regra de negócio |
| Trusted | Dado limpo, tipado, deduplicado e validado | Aqui entram os contratos de qualidade |
| Refined | Modelos de negócio (fatos, dimensões, métricas) | Organizada por domínio (vendas, logística, financeiro) |
| Consumer | Tabelas prontas para um painel, API ou produto | Uma por caso de uso |
| Sandbox | Exploração e protótipo | Expira sozinha; nunca alimenta produção |

Dados sensíveis (pessoais ou sigilosos) vivem em espaços próprios de cada camada, com acesso restrito e mascaramento.

## Regras gerais de nomenclatura

- Minúsculas, sem acento, palavras separadas por `_` (em nuvem, `-` em nomes de recursos).
- O nome diz a camada, o domínio e o conteúdo, nesta ordem.
- Nada de nomes de pessoas, datas soltas ou `teste_final_v2`.

## Prefixos

| Objeto | Padrão | Exemplo |
| --- | --- | --- |
| Tabela | `tb_<assunto>` | `tb_pedido`, `tb_entrega` |
| View | `vw_<assunto>` | `vw_pedido_atrasado` |
| Staging | `stg_<origem>_<assunto>` | `stg_erp_pedido` |
| Fato e dimensão (refined) | `ft_` e `dim_` | `ft_venda`, `dim_cliente` |
| Procedure | `prc_<acao>_<alvo>` | `prc_load_tb_pedido` |
| DAG | `<dominio>_<origem>_<frequencia>` | `vendas_erp_diario` |
| Bucket ou pasta | `<empresa>-<camada>-<dominio>-<ambiente>` | `acme-raw-vendas-prd` |

## Colunas

| Prefixo | Tipo de dado | Exemplo |
| --- | --- | --- |
| `id_` ou `cod_` | Identificador | `cod_pedido` |
| `dt_` | Data | `dt_emissao` |
| `dt_hr_` | Data e hora | `dt_hr_criacao` |
| `vlr_` | Valor monetário | `vlr_total` |
| `qt_` | Quantidade | `qt_itens` |
| `flg_` | Booleano | `flg_cancelado` |
| `nome_`, `des_` | Texto e descrição | `nome_cliente`, `des_status` |

## Padrões de ingestão

| Origem | Padrão |
| --- | --- |
| Arquivo (CSV, JSON, Parquet) | Chega na landing, é validado e entra na raw com data de carga |
| Banco relacional | Carga incremental por coluna de alteração ou por CDC (ver [CDC](cdc.md)) |
| API | Ingestão agendada com paginação, limite de requisições e checkpoint |
| Eventos (Kafka, Pub/Sub, Kinesis) | Consumidor grava na raw em micro-lotes ou em streaming |
