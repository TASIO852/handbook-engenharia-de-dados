# Code review em projetos de dados

## Antes de revisar

- O card tem contexto de negócio, link da documentação da tabela e da DAG em desenvolvimento.
- O autor rodou em desenvolvimento e anexou a evidência (contagens, amostra, tempo de execução).

## Checklist

| Item | O que conferir |
| --- | --- |
| Nomenclatura | Tabela, colunas, DAG e arquivos seguem o padrão ([governança](governanca-e-nomenclatura.md)) |
| DDL | Tipos corretos, chave definida, particionamento e clusterização pensados para as consultas reais, descrição em cada coluna |
| SQL | Sem `SELECT *` em produção, filtros na partição, junções corretas (sem multiplicar linhas), sem leitura duplicada |
| Incrementalidade | Carga idempotente; reprocessar não duplica |
| Qualidade | Contrato de qualidade criado ou atualizado (chave, nulos, domínio, atualidade) |
| Dados sensíveis | Colunas pessoais identificadas, mascaradas ou em área restrita |
| Orquestração | Dependências, novas tentativas, alerta de falha, horário que não conflita com outras cargas |
| Custo | Estimativa de volume lido por execução; etiquetas de custo nos jobs |
| Documentação | Dicionário de dados, linhagem e dono atualizados |
| Permissões | Acesso mínimo; backup das permissões antes de recriar a tabela |

## Como comentar

- Separe o que bloqueia (erro, risco, segurança) do que é sugestão.
- Explique o porquê e, quando der, mostre o trecho corrigido.
- Revisão boa é rápida: combine um prazo (por exemplo, um dia útil).
