# Questão 10 — SVM, kernels e parâmetro C

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) C

C controla a penalização de erros de classificação (regularização): C maior busca reduzir erros de treino e pode estreitar a margem. Em poly, C=0,1 teve treino 0,833/validação 0,800 e 66 vetores; C=10/100 teve 0,989/0,967 e 20/12 vetores.

## b) Kernel RBF

RBF representa fronteiras não lineares e se ajustou melhor às luas (0,933 contra 0,856 do linear). Isso não prova superioridade nas íris, pois a geometria e distribuição dos dados são diferentes.

## c) Comparação conclusiva

Uma única divisão tem variabilidade amostral; diferenças pequenas podem decorrer da partição. Usar validação cruzada (preferencialmente repetida/estratificada) e comparar médias e dispersões.

## d) Fluxo Wine

Separar treino e teste; ajustar pré-processamento e selecionar modelo/hiperparâmetros somente no treino/validação; congelar a escolha; avaliar uma única vez no teste. O 0,972 é estimativa final mais confiável porque o teste fica isolado de seleção e ajuste. O baseline foi 0,389.

## Visualização da questão

![Gráfico da questão 10](../../graficos/questao_10.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
