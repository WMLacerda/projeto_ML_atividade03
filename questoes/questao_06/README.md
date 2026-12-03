# Questão 06 — Regressão linear: comprimento da pétala

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Previsões

ŷ=1,0657+2,2450x. Para largura 1,0 cm: 3,3107 cm. Para 2,0 cm: 5,5557 cm. b1 indica aumento médio previsto de 2,245 cm no comprimento da pétala para cada 1 cm adicional de largura, no modelo simples.

## b) Queda do MAE e metas

Queda do modelo 1 para 3: (0,431−0,174)/0,431×100≈59,63%. Todos superam o baseline (R² −0,002; MAE 1,559). Os três modelos têm R² acima de 0,90 (0,907; 0,974; 0,982), logo atingem a meta de R².

## c) Resíduos

Média 0,060 próxima de zero sugere pouco viés sistemático médio. Padrão curvo nos resíduos indicaria relação não linear não capturada pelo modelo.

## d) Coeficiente da espécie

O coeficiente 1,886 para especie_virginica representa diferença prevista de 1,886 cm em relação à categoria de referência, mantendo as demais variáveis constantes, conforme a codificação do modelo.

## Visualização da questão

![Gráfico da questão 06](../../graficos/questao_06.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
