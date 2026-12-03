# Questão 13 — Overfitting e regularização

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Diagnóstico

Profundidade 1: treino−validação=0,633−0,617=0,016; desempenho baixo nos dois → underfitting. Profundidade 6: 0,890−0,725=0,165; gap alto → overfitting.

## b) Lasso e ruído

Lasso penaliza coeficientes e pode zerar variáveis irrelevantes; aqui reteve 9 coeficientes e validou R²=0,962, contra 0,941 da regressão linear e 0,888 do Ridge. Isso é uma demonstração artificial com ruído; não prova superioridade universal no projeto real.

## c) Regra de um desvio

Melhor média SVM=0,972 com desvio 0,026; limite de um desvio abaixo=0,946. Logística 0,958 está dentro desse limite (diferença 0,014) e é mais simples (complexidade 1), justificando a escolha parcimoniosa.

## d) Teste final

Margem sobre a meta=0,933−0,930=0,003 (0,3 ponto percentual). O teste deve ser aberto uma vez para preservar sua independência; reutilizá-lo para ajustes transforma-o indiretamente em validação e gera estimativa otimista.

## Visualização da questão

![Gráfico da questão 13](../../graficos/questao_13.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
