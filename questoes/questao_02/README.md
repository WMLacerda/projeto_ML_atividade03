# Questão 02 — Canvas, vazamento de dados e critérios de sucesso

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) codigo_etiqueta

A coluna é artificial e codifica indiretamente o alvo; não estará disponível de forma legítima no campo e provoca vazamento. Pergunta de verificação: “Esta informação estaria disponível no momento real da previsão, sem conhecer a resposta?”

## b) Colunas candidatas

larg_petala e comp_sepala são medidas legítimas disponíveis antes da classificação. especie_confirmada_pelo_botanico é vazamento, pois contém a resposta/uma confirmação posterior.

## c) Erros máximos

Acurácia ≥0,93 em 30 exige pelo menos ceil(27,9)=28 acertos; portanto, no máximo 2 erros. Recall ≥0,90 em cada espécie com 10 flores permite no máximo 1 erro por espécie.

## d) Critério mensurável

No conjunto de teste reservado de 30 flores: acurácia ≥0,93, recall ≥0,90 para cada espécie e, para a tarefa de regressão, R² ≥0,90; comparar também com baseline de classificação 0,333.

## Visualização da questão

![Gráfico da questão 02](../../graficos/questao_02.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
