# Questão 19 — Comunicação de resultados: confiança

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Total e acurácia

Total=3+25+44+48=120 flores. Acertos=1+22+44+48=115; erros=5; acurácia=115/120=0,9583 (95,83%). Erros: 2 na faixa 0,60–0,80 e 2? Recontagem: 25−22=3; faixa <0,60: 3−1=2; faixas superiores: zero. Total de erros=5, sendo 2 abaixo de 0,60 e 3 entre 0,60 e 0,80.

## b) Encaminhamento

Confiança <0,80: 3+25=28 flores, 28/120=23,33%. Erros capturados=2+3=5, ou seja, todos os erros da tabela. Custo operacional exato não foi fornecido; a regra implica revisar 28 casos (custo = 28×custo unitário de revisão).

## c) Resumo para gestor

No teste, o sistema classificou corretamente 93,3% das flores. A estimativa tem intervalo de confiança de 83% a 100%, portanto há incerteza devido ao tamanho limitado da amostra. A base possui 150 flores, distribuídas entre três espécies. O resultado atingiu a meta de acurácia de 93%, mas deve ser acompanhado em novas amostras antes de uso operacional.

## d) Rubrica do ensaio

Pesos iguais não foram informados explicitamente; assumindo quatro critérios com peso igual, nota=(4+3+3+4)/16×10=8,75/10. Se os pesos forem diferentes, é necessário usar os pesos definidos pelo professor; o enunciado só especifica escala 1 a 4.

## Visualização da questão

![Gráfico da questão 19](../../graficos/questao_19.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
