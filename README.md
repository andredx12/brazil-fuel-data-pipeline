# Brazil Fuel Data Pipeline

Pipeline de dados completo com os preços de combustíveis da ANP (Agência Nacional do Petróleo, Gás Natural e Biocombustíveis): extração, limpeza, validação, modelagem estrela em DuckDB, consultas SQL e visualização.

**1.703.139 coletas de preço · 19.765 postos · 462 municípios · 27 UFs · jan/2024 a dez/2025**

- Notebook no Kaggle: [brazil-fuel-data-pipeline](https://www.kaggle.com/code/andeklekkdk/brazil-fuel-data-pipeline)
- Dataset tratado no Kaggle: [Brazil Fuel Prices - Star Schema (ANP 2024-2025)](https://www.kaggle.com/datasets/andeklekkdk/brazil-fuel-prices-star-schema-anp-2024-2025)

## Arquitetura

O pipeline segue a arquitetura medalhão, com três camadas:

```
ANP (zip/csv)
     |
     v
 raw/       CSVs brutos, do jeito que vieram da fonte
     |
     v
 silver/    Parquet limpo, tipado e validado
     |
     v
 gold/      Banco DuckDB com modelo estrela
     |
     v
 SQL + gráficos + dataset publicado no Kaggle
```

## Modelo de dados

```
                dim_tempo
                    |
  dim_posto --- fato_preco --- dim_produto
                 /       \
          dim_local    dim_bandeira
```

| Tabela | Linhas | Conteúdo |
|---|---:|---|
| `fato_preco` | 1.703.139 | Uma linha por coleta, com os IDs das dimensões e o valor de venda |
| `dim_tempo` | 731 | Calendário diário com ano, mês, trimestre, semestre e dia da semana |
| `dim_produto` | 6 | Combustível e unidade de medida |
| `dim_local` | 462 | Região, UF e município |
| `dim_bandeira` | 55 | Bandeira do posto |
| `dim_posto` | 19.765 | CNPJ, nome e endereço do posto (versão mais recente) |

A contagem da fato bate exatamente com a da camada silver, confirmando que nenhuma linha se perdeu nos JOINs.

## Problemas encontrados nos dados e tratamentos

| Problema | Tratamento |
|---|---|
| Arquivos da ANP mudaram de `.csv` para `.zip` | Download e descompactação em memória com `zipfile` + `io.BytesIO` |
| Nomes de arquivo sem padrão (`2024_01` e `2024.02`) | Ordenação pelos números do nome com regex |
| Arquivo em UTF-8 com BOM (`ï»¿` no cabeçalho) | Leitura com `encoding="utf-8-sig"` |
| 9.114 linhas totalmente vazias | Removidas com `dropna(how="all")` |
| Preço como texto com vírgula (`5,68`) | Conversão para `float` |
| Data como texto `dd/mm/aaaa` | Conversão para `datetime` com formato explícito |
| Unidade escrita de dois jeitos (`R$ / m3` e `R$ / m³`) | Padronização para `R$ / m³` |
| `Valor de Compra` 100% vazio | Coluna removida (a ANP só publicou esse campo até 2020) |

**Validações aplicadas:** sem nulos em campos obrigatórios, nenhum preço menor ou igual a zero, período completo de 01/01/2024 a 31/12/2025, uma única unidade por produto e distribuição de preços sem outliers absurdos.

## Principais insights

### 1. O Norte paga a gasolina mais cara do país

![Gasolina por UF](figuras/01_gasolina_por_uf.png)

Em 2025, o Acre teve a gasolina mais cara (R$ 7,67) e o Piauí a mais barata (R$ 5,93): diferença de R$ 1,74 por litro. O Amapá é a exceção da região Norte, entre os mais baratos.

### 2. A gasolina subiu 10,6% em dois anos, em saltos

![Evolução mensal](figuras/02_evolucao_mensal.png)

O preço médio foi de R$ 5,61 (jan/2024) para R$ 6,20 (dez/2025). As maiores altas ficaram concentradas em fev/2024, jul/2024 e fev/2025, perto de 3% cada.

### 3. O etanol só compensa em 4 estados

![Etanol x gasolina](figuras/03_etanol_vs_gasolina.png)

Pela regra dos 70%, o etanol só valeu a pena em MS, MT, SP e PR, todos grandes produtores de cana ou milho. No Amapá, o etanol custou quase 90% do preço da gasolina.

### 4. Bandeira branca é a mais barata

![Bandeiras](figuras/04_bandeiras.png)

Postos sem bandeira cobraram em média R$ 5,95 pela gasolina, contra R$ 6,19 da Vibra. Ressalva: parte da diferença pode vir da distribuição geográfica dos postos, e não só da bandeira. Uma comparação mais rigorosa seria feita dentro de cada UF.

## Tecnologias

- **Python** (requests, zipfile, re, glob)
- **Pandas** para limpeza e validação
- **Parquet** para a camada silver e o dataset publicado
- **DuckDB** para a modelagem estrela e as consultas
- **SQL** com CTEs, window functions (`LAG`), `CASE WHEN` para pivot e `HAVING`
- **Matplotlib** para os gráficos
- **Kaggle** para execução e publicação

## Como reproduzir

1. Abra o [notebook no Kaggle](https://www.kaggle.com/code/andeklekkdk/brazil-fuel-data-pipeline) e clique em **Copy & Edit**.
2. Ative **Internet** nas opções da sessão.
3. Rode todas as células. Os dados são baixados direto da ANP.

Ou rode localmente o arquivo [`notebooks/brazil-fuel-data-pipeline.ipynb`](notebooks/brazil-fuel-data-pipeline.ipynb), ajustando os caminhos `/kaggle/working/` para uma pasta local.

## Fonte dos dados

[Série Histórica de Preços de Combustíveis, ANP](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/serie-historica-de-precos-de-combustiveis), Levantamento de Preços de Combustíveis (LPC).

## Autor

**André Quintino**, estudante de Engenharia de Software na UMC.

[LinkedIn](https://www.linkedin.com/in/andre-quintino-dev) · [GitHub](https://github.com/andredx12) · [Kaggle](https://www.kaggle.com/andeklekkdk)
