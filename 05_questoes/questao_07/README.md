# Questão 07 — Regressão logística: probabilidade, odds e limiar

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Sigmoide

p=1/(1+e^(−z)): z=0 → 0,500; z=2 → 1/(1+e⁻²)≈0,881; z=−2 → 1/(1+e²)=1/8,389≈0,119 (usando e²≈7,389).

## b) Odds ratio

OR=17,107 para larg_petala significa que, mantendo as outras variáveis constantes, um aumento de uma unidade na variável padronizada multiplica as odds de ser virginica por aproximadamente 17,107; não significa multiplicar a probabilidade por esse valor.

## c) Verdadeiros positivos

Há 10 virginicas reais. Recall 1,00 no limiar 0,20 → 10 encontradas; recall 0,90 em 0,50 → 9; recall 0,60 em 0,80 → 6. Limiar menor aumenta recall e tende a reduzir precisão; limiar maior faz o oposto.

## d) Limiar para triagem

Preferir 0,20 quando deixar passar uma virginica é mais grave, pois recupera as 10 (recall 1,00), aceitando mais falsos alarmes. O limiar deve ser definido com responsáveis pelo uso do sistema, considerando custos e consequências, não apenas pelo algoritmo.

## Visualização da questão

![Gráfico da questão 07](../../graficos/questao_07.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
