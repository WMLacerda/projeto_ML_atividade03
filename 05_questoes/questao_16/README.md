# Questão 16 — Hierárquico, DBSCAN e comparação de métodos

**Avaliação AV03 | Machine Learning Aplicado | 10 pontos**

> Resolução orientativa elaborada a partir dos dados numéricos e enunciados do PDF AV03. Desenvolva os cálculos e adapte a redação com suas próprias palavras.

## a) Single linkage

Single pode criar encadeamentos longos: grupos alongados/um ponto isolado podem elevar a silhueta sem representar uma partição útil. O dendrograma mostra as fusões e grandes saltos de distância; a distribuição 100/49/1 denuncia um cluster unitário.

## b) DBSCAN

eps é o raio de vizinhança; min_samples é o número mínimo de pontos na vizinhança para formar região densa. eps=0,3 foi rejeitado: 120/150=80% ruído. eps=0,7 teve 8/150=5,33% ruído e 2 grupos, satisfazendo ≥2 grupos e ≤10% ruído.

## c) Formas não convexas

K-Means usa centróides e fronteiras aproximadamente convexas, inadequadas para círculos/luas entrelaçados. DBSCAN detecta regiões densas de formas arbitrárias e separa ruído, obtendo ARI=1,000 nos exemplos artificiais.

## d) Recomendação

Para descrever três espécies, usar método que produza três grupos interpretáveis (hierárquico Ward/K-Means, conforme tabela completa do notebook). Para estrutura natural, preferir método guiado por densidade/hierárquico, sem forçar três grupos. A Tabela 16.4 não está integralmente reproduzida no PDF visível; recomendação específica deve ser conferida no notebook.

## Visualização da questão

![Gráfico da questão 16](../../graficos/questao_16.png)

## Observação de rastreabilidade

Os valores dos gráficos foram transcritos dos dados apresentados no enunciado. Eles são visualizações auxiliares, não capturas dos gráficos originais do Colab.
