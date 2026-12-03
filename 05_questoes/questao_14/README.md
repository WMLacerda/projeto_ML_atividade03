# Questão 14 — K-Means por dentro

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Passos

Definir k e inicializar centróides; atribuir cada observação ao centróide mais próximo; recalcular cada centróide como média dos pontos atribuídos; repetir atribuição e atualização até estabilizar/convergir.

## b) Inércia e escala

Inércia é a soma das distâncias quadráticas dos pontos aos centróides de seus grupos. Padronizar evita que medidas com maior escala numérica dominem as distâncias.

## c) Inicialização

Inicializações aleatórias diferentes começam em posições distintas e podem convergir para mínimos locais diferentes; por isso a inércia máxima random foi 192,037 e a mínima 140,966. Preferir k-means++ e executar múltiplas inicializações, selecionando a menor inércia.

## d) ARI

Adjusted Rand Index compara agrupamentos com rótulos de referência, ajustando concordância ao acaso; 1 indica concordância perfeita e valores próximos de 0 indicam concordância semelhante ao acaso (pode ser negativo). A espécie fica oculta para manter o agrupamento não supervisionado e só é usada na avaliação posterior.

## Visualização da questão

![Gráfico da questão 14](../../graficos/questao_14.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
