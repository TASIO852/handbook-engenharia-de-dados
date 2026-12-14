# CDC: carregar só o que mudou

Captura de mudanças (CDC, Change Data Capture) lê só as linhas inseridas, alteradas ou apagadas na origem desde a última carga, em vez de reler a tabela inteira.

## Por que vale a pena

| Carga completa | CDC |
| --- | --- |
| Custo proporcional ao tamanho da tabela, todo dia | Custo proporcional ao que mudou |
| Simples de entender | Exige controle de ordem e de deleção |
| Lenta em tabelas grandes | Permite latência de minutos |

## Como funciona

1. A origem publica as mudanças (log do banco, ferramenta de replicação ou coluna de data de alteração).
2. As mudanças chegam numa tabela de staging com o tipo de operação (inserção, alteração, deleção) e a ordem.
3. Um `MERGE` aplica as mudanças na tabela de destino: atualiza o que existe, insere o novo e apaga o deletado.

```sql
merge into trusted.tb_pedido d
using (
  select * from staging.stg_pedido_mudancas
  qualify row_number() over (partition by cod_pedido order by dt_hr_mudanca desc) = 1
) m
on d.cod_pedido = m.cod_pedido
when matched and m.operacao = 'D' then delete
when matched then update set vlr_total = m.vlr_total, des_status = m.des_status, dt_hr_atualizacao = m.dt_hr_mudanca
when not matched and m.operacao <> 'D' then insert (cod_pedido, vlr_total, des_status, dt_hr_atualizacao)
  values (m.cod_pedido, m.vlr_total, m.des_status, m.dt_hr_mudanca);
```

## Armadilhas

- **Deleções perdidas:** se a staging não registra o "D", a linha apagada na origem continua no destino para sempre.
- **Ordem:** duas mudanças da mesma linha no mesmo lote exigem pegar só a mais recente (o `qualify` acima).
- **Reprocessamento:** a carga precisa ser idempotente; rodar duas vezes não pode duplicar.
- **Código gerado:** ferramentas que geram o `MERGE` às vezes leem a origem duas vezes. Revise o SQL gerado; corrigir isso chega a reduzir mais da metade do custo.
- **Validação:** compare contagem e somas entre origem e destino (`origem_destino` no [qualidade-dados-ia](https://github.com/TASIO852/qualidade-dados-ia)).
