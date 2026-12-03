# Questão 08 — k-NN e árvore de decisão

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Generalização e escala

k=1 memoriza pontos de treino (acurácia 1,000), mas generaliza pior (0,900 na validação), sinal de sobreajuste. k-NN usa distâncias e exige padronização para que medidas em escalas maiores não dominem. Árvores dividem por limiares e não dependem da escala monotônica das variáveis.

## b) Gini

Raiz: 1−3×(1/3)²=2/3≈0,667. Filho esquerdo (30 setosas puras): Gini=0. Filho direito (30/60 de cada classe): Gini=1−0,5²−0,5²=0,5. Gini ponderado=(30/90)×0+(60/90)×0,5=0,333.

## c) Classificação pela árvore

X: comp_petala 4,0 (>2,45), larg_petala 1,3 (≤1,65), comp_petala ≤5,00 → versicolor. Y: 5,2 (>2,45), largura 1,5 (≤1,65), comprimento >5,00 e comp_sepala 6,5 >6,15 → virginica. Z: 5,0 (>2,45), largura 1,9 >1,65 → virginica.

## d) Importâncias

comp_petala (0,516) e larg_petala (0,468) concentram quase toda a importância. comp_sepala (0,017) contribui pouco e larg_sepala (0,000) praticamente não participa dos cortes dessa árvore.

## Visualização da questão

![Gráfico da questão 08](../../graficos/questao_08.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
