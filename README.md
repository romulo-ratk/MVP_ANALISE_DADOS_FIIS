# MVP — Análise de Dados e Boas Práticas

**Fundos imobiliários diante do IFIX, do IDIV e dos ciclos da Selic (2021–2025)**

Autor: Rômulo A. T. Kohler — Pós-graduação em Ciência de Dados e Analytics (PUC-Rio)

## Conteúdo

| Caminho | Descrição |
|---|---|
| `Romulo_Kohler_MVP_Analise_Dados_FII.ipynb` | Notebook do MVP: problema, dados, análise exploratória, pré-processamento e respostas às hipóteses |
| `dados/` | Cópia congelada dos dados usados, em Parquet, lida automaticamente pelo notebook |

Arquivos em `dados/`:

| Arquivo | Fonte | Conteúdo |
|---|---|---|
| `cvm_inf_mensal_fii_geral_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Cadastro mensal dos fundos |
| `cvm_inf_mensal_fii_complemento_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Patrimônio, cotas, dividend yield e amortização |
| `cvm_inf_mensal_fii_ativo_passivo_2021_2025.parquet` | CVM — Informe Mensal Estruturado de FII | Composição da carteira |
| `b3_cotahist_fii_2020_2025.parquet` | B3 — COTAHIST | Pregões de FII no mercado à vista (dez/2020 a dez/2025) |
| `b3_indices_ifix_idiv_2020_2025.parquet` | B3 — estatísticas históricas dos índices | Fechamentos diários do IFIX e do IDIV |
| `bcb_sgs_selic_meta_2020_2025.parquet` | Banco Central — SGS, série 432 | Meta da taxa Selic |

## Como executar

1. Abra o notebook no Google Colab.
2. Execute todas as células (**Ambiente de execução → Executar tudo**).

O notebook procura os dados na pasta `dados/` local e, se não encontrar, lê a cópia desta pasta no GitHub. Nenhuma etapa exige login ou credenciais. Os dados preparados são gerados em `dados/preparados/` durante a execução.

## Fontes e condições de uso

- CVM: Portal de Dados Abertos, Open Database License (ODbL) — https://dados.cvm.gov.br/dataset/fii-doc-inf_mensal
- B3: cotações históricas e estatísticas históricas dos índices, dados divulgados publicamente, usados para fins acadêmicos — https://www.b3.com.br
- Banco Central do Brasil: dados abertos do SGS — https://dadosabertos.bcb.gov.br
