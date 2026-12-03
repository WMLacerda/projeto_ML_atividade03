# Questão 17 — Redução de dimensionalidade: PCA e t-SNE

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Componentes

São necessários 3 componentes para manter ≥99% da variância (99,48%). Com 2 componentes preserva-se 95,80%; perde-se 4,20% da variância e parte da informação contida nas medidas originais.

## b) Componentes principais

PC1 (72,77%) tem cargas positivas em comp_sepala (0,522), comp_petala (0,581) e larg_petala (0,566), com contribuição negativa de larg_sepala (−0,263): eixo geral de tamanho das pétalas/medidas. PC2 (23,03%) é dominado por larg_sepala (0,926), com contribuições menores de comp_sepala (0,372).

## c) Cuidados t-SNE

Padronizar/selecionar adequadamente as variáveis; testar diferentes perplexities e sementes; interpretar distâncias entre grupos/ilhas com cautela, pois t-SNE preserva sobretudo vizinhanças locais e a geometria global pode distorcer. Trustworthiness maior isoladamente não basta; avaliar estabilidade e objetivo.

## d) Maldição da dimensionalidade

A razão entre distância máxima e mínima se aproxima de 0,158 em 1.000 dimensões: distâncias relativas ficam mais parecidas. Métodos baseados em distância perdem contraste para distinguir vizinhos e podem exigir seleção/redução de atributos.

## Visualização da questão

![Gráfico da questão 17](../../graficos/questao_17.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
