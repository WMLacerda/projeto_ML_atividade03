# Questão 18 — Reprodutibilidade, interpretabilidade e análise de erros

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Semente

Sem semente: aparecem dois valores distintos (0,933 e 0,900). Com semente 42: um único valor (0,933). Fixar a semente controla aleatoriedade de divisões/bootstraps e permite reproduzir a execução.

## b) Seis arquivos

O enunciado apenas informa que a pasta de entrega contém seis arquivos, mas não enumera seus nomes. Estrutura recomendada: README.md (visão geral); notebook .ipynb (execução); requirements.txt (dependências); dados/iris.csv (base e origem documentada); modelo.joblib (pipeline treinado); relatorio.pdf (resultados). .gitignore deve excluir caches/ambientes e artefatos temporários; credenciais/tokens/dados pessoais nunca devem ir ao GitHub. Confirmar os seis nomes reais no notebook.

## c) Importâncias

As medidas de pétala são mais importantes em geral. Logística: larg_petala 1,622 e comp_petala 1,081; floresta: 0,440 e 0,419; permutação: quedas 0,202 e 0,186. Há concordância no destaque das pétalas, mas diferenças nas sépalas. Métodos medem coisas diferentes e variáveis correlacionadas repartem importância. Importância preditiva não demonstra causalidade.

## d) Métricas e erros

Acurácia global=(40+38+37)/120=115/120=0,9583 (95,8%). Recall: setosa=40/40=1,00; versicolor=38/40=0,95; virginica=37/40=0,925. Erros: 2 versicolor e 3 virginica; investigar exemplos/confusões, registrar padrões e encaminhar casos incertos para revisão, sem ocultar erros.

## Visualização da questão

![Gráfico da questão 18](../../graficos/questao_18.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
