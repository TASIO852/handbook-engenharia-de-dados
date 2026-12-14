# Produtos de dados

## De projeto para produto

| Orientação a projeto | Orientação a produto |
| --- | --- |
| Cada pedido vira um projeto novo | Dados viram ativos reutilizáveis |
| Entrega e encerra | Tem dono, roteiro e evolução |
| Cada área copia e transforma de novo | Uma versão confiável, consumida por todos |
| Difícil de descobrir o que existe | Catálogo com descrição, dono e qualidade |

## O que todo produto de dados tem

- **Dono** (time de domínio) e **objetivo** de negócio.
- **Contrato:** esquema, frequência, nível de serviço e regras de qualidade.
- **Descoberta:** entrada no catálogo com descrição, linhagem e exemplos de uso.
- **Acesso controlado:** quem pode ler e como pedir acesso.
- **Métricas de uso e de qualidade**, para saber se vale a pena manter.

## Plataforma de produtos de dados

Uma plataforma interna oferece o caminho pavimentado: ingestão padrão, camadas, catálogo, qualidade, permissões e custo por produto. Os times de domínio criam e mantêm os produtos; o time de plataforma cuida das ferramentas. É a ideia de *data mesh* aplicada de forma prática.

## Documentar um produto de dados

Use o modelo do [template-projeto-python](https://github.com/TASIO852/template-projeto-python/blob/main/doc/modelos/documentacao-produto-de-dados.md): contexto e definição, público, fontes, regras de cálculo, granularidade, qualidade, atualização, painéis e APIs que consomem, e dono.
