# Questão 05 — Escala, codificação, divisão e pipeline

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Estratificação

A divisão preserva a proporção das classes em treino, validação e teste. Como há 50 flores por espécie, cada subconjunto mantém representação equilibrada: 30 por espécie no treino e 10 por espécie na validação e no teste.

## b) Cálculos

z-score=(6,7−5,837)/0,861≈1,003. Min-Max=(4,0−1,10)/(6,90−1,10)=2,90/5,80=0,50.

## c) Evitar vazamento

Média, desvio, mínimo e máximo são ajustados apenas no treino; usar validação/teste antecipa informação sobre esses conjuntos. Pipeline ajusta os transformadores no treino e aplica os parâmetros aprendidos aos demais conjuntos.

## d) One-hot

Com três categorias e drop="first", são geradas duas colunas. Codificar como 0,1,2 cria uma ordem/distância numérica artificial entre espécies, que são categorias nominais.

## Visualização da questão

![Gráfico da questão 05](../../graficos/questao_05.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
