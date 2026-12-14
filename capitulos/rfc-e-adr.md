# RFC e ADR: decidir por escrito

Toda decisão de arquitetura que afeta mais de um time vira um documento curto. **RFC** (Request for Comments) é a proposta em discussão; **ADR** (Architecture Decision Record) é o registro da decisão tomada.

## Modelo

```markdown
---
id: rfc-<número>-<tema>
status: rascunho | em discussão | aceita | recusada | substituída por rfc-<n>
data_inicio: AAAA-MM-DD
autores: <nomes>
decisores: <nomes>
consultados: <times>
---

## Contexto
O problema e por que ele importa agora, com números (custo, incidentes, tempo).

## Proposta
O que muda, com diagrama se ajudar.

## Alternativas consideradas
| Alternativa | Prós | Contras |

## Impactos
Times, custos, migração, segurança, o que deixa de funcionar.

## Plano
Etapas, responsáveis e como medir se deu certo.

## Decisão
Preenchida ao final: o que foi decidido e por quê.
```

## Boas práticas

- Um tema por documento; curto o bastante para ler em 10 minutos.
- Prazo de discussão definido, com canal próprio.
- Decisão registrada mesmo quando a proposta é recusada.
- Exemplos de bons temas: adotar CDC, padronizar etiquetas de custo, trocar de ferramenta de orquestração.
