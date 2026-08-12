# Dicionário de Dados — Tabela Final

Este documento descreve os campos presentes no arquivo `Tabela final.csv`.

## Estrutura geral

O arquivo contém dados de qualidade do ar referentes aos anos de **2024 e 2025**, organizados por município, poluente e estação de monitoramento.

Os municípios identificados no arquivo são:

- Santos
- Guarujá
- Cubatão

Os poluentes identificados são:

- Ozônio (O₃)
- Dióxido de Nitrogênio (NO₂)
- MP₁₀

### Linhas de agrupamento

Além das linhas de dados, o arquivo possui linhas usadas apenas para organizar visualmente os registros. Nessas linhas, somente a primeira coluna (`Column1`) é preenchida, contendo o nome do município ou do poluente.

Exemplos:

- `SANTOS`
- `Ozônio (O₃)`
- `GUARUJÁ`
- `MP₁₀`
- `CUBATÃO`
- `Dióxido de Nitrogênio (NO₂)`

### Valores decimais

Os valores decimais foram mantidos exatamente no padrão do arquivo original, utilizando **vírgula como separador decimal**.

### Campos de classificação

Existem várias colunas com nomes como `Boa`, `Moderada`, `Ruim`, `Muito Ruim` e `Péssima`. Elas representam faixas diferentes de classificação e não são necessariamente preenchidas para todos os poluentes. A faixa usada depende do indicador/poluente representado na linha.

## Campos

| Campo | Tipo sugerido | Descrição | Exemplos | Observações |
|---|---|---|---|---|
| Column1 | Texto | Identifica linhas de agrupamento da tabela, como município e poluente. Nas linhas de dados normalmente fica vazia. | SANTOS; Ozônio (O₃); CUBATÃO | Campo estrutural; não representa uma medição. |
| Ano | Inteiro | Ano de referência da medição ou estatística. | 2024; 2025 | Preenchido nas linhas de dados. |
| Estação | Texto | Nome da estação ou local de monitoramento da qualidade do ar. | Santos; Santos-Ponta da Praia; Cubatão-Centro | Pode conter o nome do município e o local específico da estação. |
| Boa 0 - 100 | Decimal | Proporção/frequência relativa de registros classificados na faixa 'Boa' de 0 a 100, quando essa escala se aplica ao poluente. | 0,997 | Decimal com vírgula; valores observados entre 0 e 1. |
| Moderada >100 - 130 | Decimal | Proporção/frequência relativa de registros classificados na faixa 'Moderada' acima de 100 até 130, quando essa escala se aplica. | 0,003 | Usada nas linhas em que essa faixa de classificação é aplicável. |
| Ruim >130 - 160 | Decimal | Proporção/frequência relativa de registros classificados na faixa 'Ruim' acima de 130 até 160, quando essa escala se aplica. | 0,006 | Usada nas linhas em que essa faixa de classificação é aplicável. |
| NU | Inteiro | Número de ultrapassagens do padrão de curto prazo registrado no período. | 0; 1; 2; 5 | Interpretação compatível com a estrutura da tabela e os padrões informados. |
| Padrão NU | Numérico | Valor do padrão de qualidade do ar usado como referência para contabilizar ultrapassagens de curto prazo. | 40; 50; 100; 130; 240 | O valor aplicável varia conforme o poluente/indicador. |
| Média anual | Numérico | Média anual da concentração do poluente para a estação e ano indicados. | 24; 28; 37; 251 | Pode ficar '-' ou vazio quando não se aplica ou não está disponível. |
| Padrão anual | Numérico | Valor de referência do padrão anual de qualidade do ar para comparação com a média anual. | 17; 30; 35; 50; 80 | Varia conforme o poluente. |
| Excede? | Categórico | Indica se o valor observado excede o padrão correspondente. | SIM; NÃO; - | Campo categórico. |
| Boa 0 - 50 | Decimal | Proporção/frequência relativa na faixa 'Boa' de 0 a 50, quando essa escala se aplica. | 0,933 | Decimal com vírgula. |
| Moderada >50 - 100 | Decimal | Proporção/frequência relativa na faixa 'Moderada' acima de 50 até 100. | 0,067 | Decimal com vírgula. |
| Ruim >100 - 150 | Decimal | Proporção/frequência relativa na faixa 'Ruim' acima de 100 até 150. | 0 | Decimal com vírgula. |
| Muito Ruim >150 - 250 | Decimal | Proporção/frequência relativa na faixa 'Muito Ruim' acima de 150 até 250. | 0 | Decimal com vírgula. |
| Péssima >250 | Decimal | Proporção/frequência relativa na faixa 'Péssima' acima de 250. | 0 | Decimal com vírgula. |
| Boa 0 - 25 | Decimal | Proporção/frequência relativa na faixa 'Boa' de 0 a 25, quando essa escala se aplica. | 0,94 | Decimal com vírgula. |
| Moderada >25 - 50 | Decimal | Proporção/frequência relativa na faixa 'Moderada' acima de 25 até 50. | 0,06 | Decimal com vírgula. |
| Boa 0 - 200 | Decimal | Proporção/frequência relativa na faixa 'Boa' de 0 a 200, quando essa escala se aplica. | 1; 0,997 | Decimal com vírgula. |
| Moderada >200 - 240 | Decimal | Proporção/frequência relativa na faixa 'Moderada' acima de 200 até 240. | 0; 0,003 | Decimal com vírgula. |
| Boa 0 - 20 | Decimal | Proporção/frequência relativa na faixa 'Boa' de 0 a 20, quando essa escala se aplica. | 0,99; 1 | Decimal com vírgula. |
| Moderada >20 - 40 | Decimal | Proporção/frequência relativa na faixa 'Moderada' acima de 20 até 40. | 0,01; 0,037 | Decimal com vírgula. |
| Ruim >40 - 365 | Decimal | Proporção/frequência relativa na faixa 'Ruim' acima de 40 até 365. | 0; 0,014 | Decimal com vírgula. |
| N amostras | Inteiro | Número de amostras consideradas no cálculo/estatística. | 46; 52; 54; 59 | Aparece principalmente nas linhas com monitoramento por amostras. |
| Repres. | Categórico | Indica se o conjunto de dados atende ao critério de representatividade. | S | S = representativo. Campo pode ficar vazio quando não se aplica. |

## Observações sobre valores ausentes

O arquivo utiliza diferentes formas para representar ausência ou não aplicabilidade de dados:

- célula vazia;
- `-`.

Esses valores foram preservados como aparecem na tabela original e não devem ser automaticamente interpretados como zero.

## Observação metodológica

As descrições deste dicionário foram construídas a partir dos nomes das colunas e da estrutura dos registros presentes na própria tabela. Para uma definição metodológica oficial das métricas e dos padrões de qualidade do ar, deve-se consultar a documentação da fonte original dos dados.
