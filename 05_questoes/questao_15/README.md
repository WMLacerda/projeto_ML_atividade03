# Questão 15 — Escolha de k e interpretação dos clusters

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Escolha de k

A silhueta aponta k=2 (0,580). O notebook escolheu k=3 para obter três grupos compatíveis com a finalidade descritiva/espécies, mesmo com silhueta menor (0,459). A escolha de k combina métricas e objetivo; não deve ser automática por um único índice.

## b) Pureza

Maiorias: G1=50 setosa; G2=39 versicolor; G3=36 virginica. Acertos majoritários=50+39+36=125 de 150; pureza=125/150=0,833 (83,3%).

## c) Queda da inércia

k=2→3: 223,732−140,966=82,766. k=3→4: 140,966−114,618=26,348. A inércia sempre tende a cair ao aumentar k; sozinha favoreceria muitos grupos e não mede utilidade/qualidade global.

## d) Padronização piorou

No resultado informado, sem padronização ARI=0,730 e silhueta=0,553; com padronização 0,620 e 0,459. Isso mostra que a escala relativa das medidas altera a geometria dos grupos e que padronizar não garante melhora. Testar escalonamentos e justificar com domínio e métricas.

## Visualização da questão

![Gráfico da questão 15](../../graficos/questao_15.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
