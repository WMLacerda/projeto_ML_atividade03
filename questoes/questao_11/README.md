# Questão 11 — Métricas de classificação: matriz de confusão, AUC e custo

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Classe versicolor

VP=9; FN=1; FP=1 (uma setosa/virginica prevista como versicolor? Na matriz fornecida, FP=1 vindo de virginica); VN=19. Precisão=9/(9+1)=0,90; recall=9/(9+1)=0,90; F1=0,90.

## b) Acurácia e médias

Acertos=10+9+9=28 de 30; acurácia=28/30=0,9333. Macro calcula a média simples das métricas por classe; ponderada usa o suporte de cada classe como peso. Nesta validação equilibrada, os pesos são iguais.

## c) AUC

AUC mede a capacidade de ranquear positivos acima de negativos ao longo de todos os limiares (área sob a curva ROC). Não depende de um limiar único porque integra o desempenho em toda a faixa de limiares.

## d) Custo

Limiar 0,50: 2×5+1×1=11. Limiar 0,70: 6×5+0×1=30. A fórmula indicada no enunciado FP/(FP+FN), usando custos 1 e 5, resulta 1/(1+5)=0,167 (aprox.); é um ponto teórico simplificado, não substitui a validação operacional.

## Visualização da questão

![Gráfico da questão 11](../../graficos/questao_11.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
