# Avaliação AV03 — Machine Learning Aplicado

| Campo | Informação |
|---|---|
| **Instituição** | CETAM — Centro de Educação Tecnológica do Amazonas (Manaus - AM) |
| **Curso** | Técnico de Nível Médio em Inteligência Artificial |
| **Componente Curricular** | Machine Learning Aplicado — 60h |
| **Professora** | Priscila Gonçalves |
| **Aluno 1** |Wemerson Morais  |
| **Aluno 2** |Afranio Lázaro  |
| **Aluno 3** |Evaldo Batista  |
| **Turma / Turno** | 2026/1 — Noturno |
| **Avaliação** | AV03 — Caderno de 20 Questões + Notebook Colab + Entrega Técnica GitHub |
| **Semente de Reprodutibilidade** | `SEED = 42` |

## Apresentação

Repositório organizado para estudo e apresentação das 20 questões da avaliação AV03, com respostas comentadas, cálculos e uma visualização numerada por questão. A avaliação utiliza a base Iris (150 flores, três espécies), e os números informados no caderno foram obtidos com semente 42. Cada questão vale 10 pontos; total de 200 pontos; nota final = pontos ÷ 20.

## Navegação rápida

| Questão | Tema | Arquivo |
|---|---|---|
| 01 | Programação tradicional × aprendizado de máquina | [README](questoes/questao_01/README.md) · [Gráfico](graficos/questao_01.png) |
| 02 | Canvas, vazamento de dados e critérios de sucesso | [README](questoes/questao_02/README.md) · [Gráfico](graficos/questao_02.png) |
| 03 | Dicionário de dados e exploração (EDA) | [README](questoes/questao_03/README.md) · [Gráfico](graficos/questao_03.png) |
| 04 | Qualidade dos dados: faltantes, duplicadas e outliers | [README](questoes/questao_04/README.md) · [Gráfico](graficos/questao_04.png) |
| 05 | Escala, codificação, divisão e pipeline | [README](questoes/questao_05/README.md) · [Gráfico](graficos/questao_05.png) |
| 06 | Regressão linear: comprimento da pétala | [README](questoes/questao_06/README.md) · [Gráfico](graficos/questao_06.png) |
| 07 | Regressão logística: probabilidade, odds e limiar | [README](questoes/questao_07/README.md) · [Gráfico](graficos/questao_07.png) |
| 08 | k-NN e árvore de decisão | [README](questoes/questao_08/README.md) · [Gráfico](graficos/questao_08.png) |
| 09 | Random Forest | [README](questoes/questao_09/README.md) · [Gráfico](graficos/questao_09.png) |
| 10 | SVM, kernels e parâmetro C | [README](questoes/questao_10/README.md) · [Gráfico](graficos/questao_10.png) |
| 11 | Métricas de classificação: matriz de confusão, AUC e custo | [README](questoes/questao_11/README.md) · [Gráfico](graficos/questao_11.png) |
| 12 | Métricas de regressão e validação cruzada | [README](questoes/questao_12/README.md) · [Gráfico](graficos/questao_12.png) |
| 13 | Overfitting e regularização | [README](questoes/questao_13/README.md) · [Gráfico](graficos/questao_13.png) |
| 14 | K-Means por dentro | [README](questoes/questao_14/README.md) · [Gráfico](graficos/questao_14.png) |
| 15 | Escolha de k e interpretação dos clusters | [README](questoes/questao_15/README.md) · [Gráfico](graficos/questao_15.png) |
| 16 | Hierárquico, DBSCAN e comparação de métodos | [README](questoes/questao_16/README.md) · [Gráfico](graficos/questao_16.png) |
| 17 | Redução de dimensionalidade: PCA e t-SNE | [README](questoes/questao_17/README.md) · [Gráfico](graficos/questao_17.png) |
| 18 | Reprodutibilidade, interpretabilidade e análise de erros | [README](questoes/questao_18/README.md) · [Gráfico](graficos/questao_18.png) |
| 19 | Comunicação de resultados: confiança | [README](questoes/questao_19/README.md) · [Gráfico](graficos/questao_19.png) |
| 20 | Apresentação final e Canvas previsto × realizado | [README](questoes/questao_20/README.md) · [Gráfico](graficos/questao_20.png) |

## Estrutura do repositório

```text
AV03_GitHub/
├── README.md
├── questoes/
│   ├── questao_01/README.md
│   ├── ...
│   └── questao_20/README.md
├── graficos/
│   ├── questao_01.png
│   ├── ...
│   └── questao_20.png
├── requirements.txt
└── .gitignore
```

## Referências e execução

- Documento-base: `01 - AVALIAÇÃO AV03.pdf` (fornecido na conversa; não incluído nesta compactação).
- Notebook indicado no enunciado: [Google Colab — projeto Iris, aulas 1 a 20](https://colab.research.google.com/drive/1cOlTtEAa14pevUSvl4GZi8qA0xlQw-kV?usp=sharing).
- O link do Colab exige autenticação e não disponibilizou o conteúdo do notebook nesta sessão. Assim, as respostas foram construídas com base no PDF AV03; detalhes que o próprio PDF não enumera estão identificados como pendentes de conferência no notebook.
- Os gráficos PNG foram reconstruídos a partir dos valores expressamente apresentados no enunciado; não representam exportações originais do Colab.

Para reproduzir/editar os gráficos, instale `matplotlib` e `numpy`. As respostas são arquivos Markdown e podem ser visualizadas diretamente pelo GitHub.

## Rubrica avaliativa

A rubrica dos 10 critérios foi mantida fora da resolução, conforme orientação de que o item 4 não precisava ser executado.

## Aviso acadêmico

Material de apoio para conferência e apresentação. Revise os cálculos, complete os dados de identificação e valide com o notebook/professora antes da entrega.
