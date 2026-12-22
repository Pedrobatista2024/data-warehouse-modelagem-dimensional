# Data warehouse com modelagem dimensional

Projeto de estudo de modelagem dimensional a partir de um cenário simulado (empresa fictícia "Aurora Tech Solutions"), unificando fontes de vendas, marketing e suporte em uma estrutura de data warehouse.

## Objetivo

Praticar a organização de dados em camadas e a modelagem dimensional, com tabelas fato e dimensão, para permitir consultas analíticas em SQL sobre os dados simulados.

## Modelagem

- **Camadas:** organização dos dados em raw/staging antes da modelagem final.
- **Dimensões:** tabelas como `dim_clientes`, `dim_produtos` e `dim_tempo`, com os atributos usados para filtrar e agrupar as análises.
- **Fatos:** tabelas como `fato_vendas` e `fato_marketing`, com as medidas dos eventos simulados.
- **Consultas:** scripts SQL de análise sobre o modelo dimensional.

## Tecnologias

- SQL
- SQLite (banco local `aurora_dw.db`)
- Arquivos CSV como fontes de dados simuladas

## Estrutura do repositório

- Arquivos CSV com os dados simulados das fontes.
- Scripts SQL de criação e consulta do modelo.
- `aurora_dw.db`: banco SQLite gerado localmente a partir dos dados do projeto.

## Limitações

- Os dados são simulados, criados para fins de estudo; não representam uma empresa real nem um ambiente de produção.
- Arquivos de dados e o banco SQLite estão versionados no repositório, o que é aceitável neste projeto de estudo, mas não é uma prática recomendada para dados reais.
- Não há um pipeline automatizado de carga documentado; o foco do projeto é a modelagem e as consultas SQL.
