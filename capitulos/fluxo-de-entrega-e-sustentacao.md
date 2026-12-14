# Fluxo de entrega e sustentação

Como uma tarefa de dados sai do card e chega à produção num time de plataforma, e como o time cuida do que já está rodando. As camadas e a nomenclatura estão em [governança e nomenclatura](governanca-e-nomenclatura.md), e o checklist de revisão em [code review de dados](code-review-de-dados.md).

## As seis etapas

| Etapa | Quem | O que acontece |
| --- | --- | --- |
| 1. Receber | Engenheiro e analista de domínio | O card chega da planning (scrumban). Leia tudo e tire dúvidas com o analista de domínio antes de escrever código |
| 2. Desenvolver | Engenheiro | Segue a arquitetura padrão da camada (raw, trusted, refined) |
| 3. Validar em sandbox | Engenheiro, analista e área de negócio | A tabela é materializada na sandbox e os dados são homologados com quem pediu |
| 4. Code review | Outro engenheiro do time | Ninguém revisa o próprio PR. Vale o checklist do time |
| 5. Produtizar | Tech lead ou time de produtização | Nova análise antes de subir. O card pode voltar se algo não fecha |
| 6. Acompanhar | Engenheiro | Fica disponível durante a validação em produção para dúvidas e ajustes |

## O que o card precisa ter

Antes de começar, o card traz a documentação da tabela:
- nome da tabela, do dataset e do projeto ou camada;
- chaves únicas;
- campos de particionamento e clusterização;
- campos finais com tipo e descrição;
- regras de negócio;
- diagrama entidade-relacionamento, quando ajudar.

Durante o trabalho, o engenheiro mantém o card vivo: move entre as raias, cria o checklist das subtarefas, comenta cada atuação, vincula o PR e a DAG e anexa as evidências.

## Ambientes

| Ambiente | Para quê | Regras |
| --- | --- | --- |
| Sandbox | Todo desenvolvimento, de qualquer camada | Expira; nunca alimenta produção |
| Sandbox sensível | Desenvolvimento com dados pessoais ou sigilosos | Projeto separado, acesso restrito |
| Produção | Camadas raw, trusted e refined | Só recebe código via CI/CD, nunca à mão |
| Produção sensível | Raw, trusted e refined sensíveis | Projeto, repositório e permissões próprios |
| Ferramentas | Orquestrador, funções de ingestão, integração | Uma instância de dev e uma de produção |

Separar dados sensíveis em projetos e repositórios próprios deixa o controle de acesso simples: quem não precisa nem enxerga. O CI/CD bloqueia procedure não sensível que lê de origem sensível.

## Um repositório por tipo de artefato

| Repositório | Guarda |
| --- | --- |
| `sql` | Procedures e DDLs de trusted e refined não sensíveis, parâmetros de carga |
| `sql-sensivel` | O mesmo para dados sensíveis |
| `ddl` | DDLs da raw e das camadas sensíveis, em pastas `camada/dataset/tabela` |
| `funcoes` | Funções de ingestão, separadas em sensíveis e não sensíveis |
| `orquestracao` | DAGs e variáveis por ambiente (`dev` e `prod`) |

Cada repositório documenta no README a estrutura de pastas, o CI/CD e os arquivos obrigatórios.

## Artefatos de cada PR

| Camada | Arquivos |
| --- | --- |
| Raw | `create_<tabela>.sql`; a função (`main.py`, `requirements.txt`, plano de execução); a DAG com variáveis de dev e prod |
| Trusted e refined | `create_<tabela>.sql`, `prc_load_<tabela>.sql`, o registro na tabela de parâmetros de carga, `config.yaml` do CI/CD e a DAG |

A tabela de parâmetros de carga guarda, por tabela, os parâmetros da procedure e o log de execução. Sem o registro dela, a procedure não roda parametrizada. Corrija um parâmetro trocando o registro; nunca apague a tabela.

## Regras de PR

- Uma tabela por PR.
- Branch a partir da `main` atualizada: `<projeto>-<numero-do-card>-<tabela>`.
- Commits semânticos que dizem qual artefato mudou.
- PRs numerados no título na ordem de produtização: tabela materializada → parâmetros de carga → procedure → DAG.
- Primeiro a consulta SQL homologada com a área de negócio, depois a conversão em procedure.

## Evidências

Anexe ao card antes de pedir revisão:
- a tabela criada na sandbox;
- a execução da DAG com sucesso;
- os dados carregados na tabela.

Evidência encurta o code review e a produtização, porque ninguém precisa reproduzir o teste.

## Qualidade obrigatória

Toda DAG checa a qualidade das origens antes de carregar: se a origem foi atualizada dentro da tolerância em dias e se a chave não tem duplicidade. O padrão de tarefas está no [airflow-lab](https://github.com/TASIO852/airflow-lab/blob/main/doc/padroes-de-dags.md), e os modelos de regra no [qualidade-dados-ia](https://github.com/TASIO852/qualidade-dados-ia).

Tabelas que dependem de tabelas de outros times (as "cross", usadas pela empresa toda) precisam de um horário compatível com o das origens. Senão a carga quebra todo dia e afeta outros processos.

## Sustentação em escala

Uma escala semanal cuida dos pipelines em produção: tech lead e um engenheiro de cada frente.

- Cargas críticas vêm primeiro.
- Quem está de plantão procura a causa raiz, não só reexecuta.
- Se precisar do dono do pipeline, fala com o tech lead da squad, que encaminha.
- O incidente vira card; a correção sai por PR, revisada pelo tech lead.
- Uma página do plantão registra incidentes, causas e correções, para o próximo não começar do zero.

## Onboarding com buddy

Toda pessoa nova ganha um buddy, um colega que guia as primeiras semanas sem parar o próprio trabalho:
- responde ou encaminha as dúvidas;
- ajuda a entender as primeiras tarefas;
- repassa os padrões de engenharia;
- acompanha os treinamentos obrigatórios e os prazos;
- confere que os acessos foram pedidos (nuvem, GitHub, portal da plataforma, Jira, Slack).

A primeira tarefa é um "hello world" da plataforma: uma tabela de exemplo de ponta a ponta (DDL, parâmetros de carga, procedure, `config.yaml`, PR, DAG com qualidade e evidências), seguindo este capítulo.
