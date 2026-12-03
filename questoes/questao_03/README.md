# Questão 03 — Dicionário de dados e exploração (EDA)

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Separação da setosa

comp_petala separa melhor: a média da setosa é 1,46 cm, contra 4,26 e 5,55 cm nas demais; as diferenças (2,80 e 4,09 cm) são muito maiores que os desvios informados (0,17; 0,47; 0,55). larg_petala também separa, mas a diferença média é menor.

## b) Correlação não é causalidade

Correlação 0,96 indica associação linear, não prova causa. Parte da associação pode surgir porque as espécies têm médias diferentes nas duas medidas; a composição por espécie influencia a correlação global.

## c) Linhas diferentes

O PDF informa duas linhas divergentes (36 e 39) em relação à cópia do scikit-learn. A diferença deve ser investigada/documentada; registrar origem, versão, transformação e decisão sobre qual fonte foi usada. O enunciado não detalha a conclusão específica do notebook sobre essas linhas.

## d) Sobreposição

O par versicolor–virginica apresenta maior sobreposição, especialmente nas medidas de pétala. Isso antecipa mais confusões entre essas duas classes do que com setosa.

## Visualização da questão

![Gráfico da questão 03](../../graficos/questao_03.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
