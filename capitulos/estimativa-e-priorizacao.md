# Estimativa e priorização

## Planning poker

O time estima cada card em pontos da sequência de Fibonacci (1, 2, 3, 5, 8, 13), comparando com cards de referência já entregues.

- **Capacidade de partida:** 10 pontos por pessoa por sprint de duas semanas, ajustada pela velocidade real depois de 3 sprints.
- **Card de 13 pontos** não cabe numa sprint com uma pessoa: quebre antes de começar.
- Divergência grande entre os votos é sinal de entendimento diferente: converse e vote de novo.

## Checklist de complexidade do card de dados

As respostas guiam a pontuação:

| Pergunta | Aumenta o esforço quando |
| --- | --- |
| A tabela já existe? | Não existe |
| Tipo de carga e frequência | Incremental ou CDC, ou em tempo real |
| Quantas origens? Tenho acesso a todas? | Muitas origens ou acesso pendente |
| Complexidade da regra (cálculos e junções) | Alta |
| Já há consulta base ou diagrama? | Não há |
| Precisa refatorar padrão ou otimizar performance? | Sim |
| A DAG já existe? | Não existe |
| Há contrato de qualidade nas origens? | Não há |
| A tabela ou a origem é sensível? | Sim (exige mascaramento e acesso restrito) |
| Precisa de backup de permissões ou de dados, ou de carga histórica? | Sim |
| Há dependências de outros times? | Sim |

## Priorização do backlog

Dê nota de 1 a 6 em cada critério e some:

| Critério | Escala |
| --- | --- |
| Valor para o negócio | Clientes afetados, receita ou economia esperada |
| Urgência | Prazo até a data limite (quanto mais perto, maior a nota) |
| Ligação com a estratégia | Fator extra para o que está nos objetivos do ano |
| Complexidade | Tamanho (PP a GGG); quanto menor, maior a nota |

Ordene pela soma e revise a cada planejamento.

## Estimativa para clientes

Use o mesmo checklist e acrescente: escopo e o que está fora dele, contexto de negócio, documentação existente, riscos, dependências e premissas. Estime por faixa (mínimo e máximo) e registre as premissas na proposta.
