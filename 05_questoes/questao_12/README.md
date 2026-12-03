# Questão 12 — Métricas de regressão e validação cruzada

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) MAE e RMSE

Erros: −0,161; 0,001; 0,028; −0,274; 0,012. MAE=(0,161+0,001+0,028+0,274+0,012)/5=0,0952. RMSE=√[(0,161²+0,001²+0,028²+0,274²+0,012²)/5]≈0,138. RMSE é maior porque eleva os erros ao quadrado e penaliza mais os erros grandes.

## b) R²

R²=0,982 significa que o modelo explica aproximadamente 98,2% da variabilidade observada em relação à previsão pela média. R²=1−SQ_res/SQ_tot.

## c) Variação em flores

0,833×30≈25 acertos e 1,000×30=30; diferença de 5 flores. Uma única divisão pode alterar bastante o resultado; por isso é importante avaliar em várias partições.

## d) 5 dobras

120/5=24 flores por dobra (cada validação). A logística teve média 0,958, superior ao k-NN 0,925; o k-NN 0,967 em uma validação única era uma estimativa otimista/particular. A validação cruzada dá avaliação mais estável.

## Visualização da questão

![Gráfico da questão 12](../../graficos/questao_12.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
