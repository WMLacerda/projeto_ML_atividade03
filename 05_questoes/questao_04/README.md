# Questão 04 — Qualidade dos dados: faltantes, duplicadas e outliers

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Limites IQR

Q1=2,80; Q3=3,30; IQR=0,50. Limite inferior=2,80−1,5×0,50=2,05 cm; superior=3,30+1,5×0,50=4,05 cm. 4,4 cm é candidato a outlier; 2,0 cm também fica abaixo do limite inferior (2,05), portanto é candidato.

## b) Manter outliers e duplicadas

Manter evita excluir observações legítimas sem evidência de erro. Outliers podem representar variação biológica real; duplicatas podem ser observações legítimas repetidas. A decisão deve ser documentada e a análise de sensibilidade considerada.

## c) Estratégias de imputação

Ordem do menor para o maior RMSE: k-NN (0,211), regressão iterativa (0,261), média por espécie (0,322), média da coluna (0,946), mediana da coluna (1,010). Métodos que consideram relações entre medidas/espécies recuperam melhor os valores. Estatísticas/vizinhos devem ser calculados só no treino para impedir vazamento.

## d) 14 células ausentes

Além das 12 células apagadas, o sinal trocado e a vírgula deslocada produziram valores impossíveis/inválidos; ao convertê-los para ausentes, totalizam-se 14.

## Visualização da questão

![Gráfico da questão 04](../../graficos/questao_04.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
