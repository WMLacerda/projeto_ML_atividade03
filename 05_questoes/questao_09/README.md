# Questão 09 — Random Forest

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Construção

A floresta treina várias árvores com amostras bootstrap diferentes e subconjuntos aleatórios de atributos em cada divisão. A agregação reduz a variância: árvores individuais tiveram média 0,911 (pior 0,767; melhor 0,967), enquanto a floresta alcançou 0,933 na validação.

## b) OOB

Acurácia out-of-bag avalia cada árvore nas observações que ficaram fora de sua amostra bootstrap. É uma estimativa interna sem reservar um conjunto adicional. Aproximadamente 36,8% das observações ficam fora de cada bootstrap (e^−1).

## c) Regressão

A diferença entre floresta (R² 0,983) e linear (0,982) é mínima. Escolheria a regressão linear pela simplicidade e interpretabilidade, salvo evidência adicional de benefício da floresta. Árvores/florestas de regressão não extrapolam bem além da faixa dos valores observados: previsões ficam limitadas aos valores/folhas aprendidos.

## d) Desvio da importância

Desvio 0,356, alto em relação à média 0,440, mostra que a importância de larg_petala varia bastante entre árvores; sua contribuição não é estável/igual em todos os subconjuntos.

## Visualização da questão

![Gráfico da questão 09](../../graficos/questao_09.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
