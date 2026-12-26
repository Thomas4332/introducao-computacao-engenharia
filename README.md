# Introdução à Computação e Programação para Engenharia

Portfólio acadêmico de **Roberto Thomás Siqueira dos Santos** — EH013, Universidade Federal de Pernambuco (UFPE), 2026.1.

## Trabalhos

| Trabalho | Conteúdo |
|---|---|
| [APS 1](atividades-praticas/aps-01.pdf) | Entradas, processamento, saídas, fluxogramas e pseudocódigo; cálculo de vazão e volume de reservatório. |
| [APS 2](atividades-praticas/aps-02.pdf) | Lógica condicional, perímetro, área, descontos, consumo e velocidade média. |
| [Exercícios de lógica em Python](notebooks/exercicios-logica-python.ipynb) | Listas, matrizes, laços, funções, temperatura e precipitação. |
| [Análise de precipitação em Belo Jardim](notebooks/analise-precipitacao-belo-jardim.ipynb) | Estatística descritiva, eventos de chuva, gráficos temporais, mensais e anuais com Pandas, NumPy e Matplotlib. |

As APS 1 e 2 foram desenvolvidas por Roberto Thomás Siqueira dos Santos e Anderson Viana Patriota, em coautoria; os créditos foram preservados nas digitalizações. Os notebooks foram organizados para o portfólio, sem identificar docentes, sem copiar o tutorial padrão do Colab e sem resultados armazenados. O código das soluções foi preservado.

## Como executar

- Abra os notebooks no Jupyter ou Google Colab.
- O projeto de precipitação usa Google Colab para carregar o CSV. O arquivo precisa conter `Data` (AAAA-MM-DD) e `Precipitacao_mm`, com dados de todos os meses. O conjunto original não acompanha o repositório; use dados devidamente autorizados.
- Dependências do projeto de precipitação: Pandas, NumPy e Matplotlib.

As classificações e conclusões são exercícios acadêmicos, não alertas ambientais operacionais.

## Objetivos e metodologia

### APS 1 — Fundamentos de algoritmos
**Objetivo:** representar problemas de engenharia como algoritmos antes da implementação.
**Método:** identificar entradas, processamento e saídas; desenhar fluxogramas e formular pseudocódigo para geometria, vazão de canal (área da seção transversal × velocidade) e volume de reservatório cilíndrico.
**Aprendizado:** decomposição de problemas, expressões matemáticas e validação de entradas. Material manuscrito, em coautoria.

### APS 2 — Estruturas condicionais
**Objetivo:** desenvolver algoritmos capazes de calcular valores e tomar decisões a partir de dados de entrada.
**Método:** calcular perímetro e área de terrenos e classificá-los com limites definidos; calcular o valor de compra com descontos progressivos; calcular consumo de combustível e velocidade média; classificar os resultados com `if`, `elif` e `else`.
**Aprendizado:** tipos numéricos, operações aritméticas, entradas e saídas formatadas e estruturas de decisão. Material manuscrito, em coautoria.

### Exercícios de lógica em Python
**Objetivo:** aplicar listas, matrizes, funções e laços em exemplos ambientais e de engenharia.
**Método:** calcular estatísticas simples de uma série semanal de temperaturas; percorrer uma matriz para somar valores, contar zeros e sinalizar limites; implementar função que conta dias sem chuva; classificar a precipitação acumulada com condicionais.
**Resultado:** no conjunto do exercício, média de 34 °C, dois dias acima de 35 °C, total acumulado da matriz 130, três dias sem chuva e precipitação acumulada de 80 mm. Os quatro trechos foram executados e conferidos em Python.
**Tecnologias:** Python e Jupyter/Google Colab.

### Análise de precipitação diária — Belo Jardim (PE)
**Objetivo:** caracterizar a variabilidade temporal da precipitação em Belo Jardim, com ferramentas computacionais e estatística descritiva.
**Método:** importar um CSV, inspecionar os registros, calcular média, mediana, valores extremos, desvio padrão, coeficiente de variação e acumulado; comparar dias acima e abaixo da média; identificar os maiores eventos; agrupar os dados por mês e ano para visualização.
**Resultado registrado na entrega original:** 10.957 registros diários de 1994 a 2023, média de 1,76 mm, mediana de 0,05 mm e máximo de 87,29 mm. A análise sugere concentração e variabilidade das chuvas. Esses números são os resultados salvos no trabalho original, não uma nova validação independente da base.
**Tecnologias:** Python, Google Colab, Pandas, NumPy e Matplotlib. O código foi verificado quanto à sintaxe; a reprodução dos resultados depende da base de dados.
