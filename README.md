# Detecção de Fraude em Transações de Cartão de Crédito

Projeto de classificação binária para identificação de fraudes em transações financeiras reais, com foco em métricas adequadas para bases altamente desbalanceadas, ajuste de limiar de decisão e explicabilidade com SHAP.
 
## 1. O Problema e o Impacto do Desbalanceamento
A base utilizada contém transações de cartão de crédito em que apenas **0,17%** dos registros correspondem a fraudes (`Class = 1`), enquanto **99,83%** são transações legítimas (`Class = 0`).

Nesse cenário, a **acurácia global engana**: um modelo trivial que classifique todas as transações como normais atinge **99,83% de acurácia**, mas falha em detectar 100% das fraudes. Além disso, os erros têm pesos distintos no negócio:
* **Falso Negativo (FN):** uma fraude real que passa despercebida, gerando prejuízo financeiro direto.
* **Falso Positivo (FP):** uma compra legítima bloqueada indevidamente, causando atrito com o cliente e custo operacional.
Por isso, a avaliação foi direcionada especificamente para a **classe de fraude (`1`)**, priorizando **Recall** (quantas fraudes reais o modelo captura), **Precisão** (quantos alertas são realmente fraude), **F1-Score** (equilíbrio entre ambos) e a **curva Precision-Recall**.

Melhor limiar por F1:
 Limiar        0.150000
Recall        0.716216
Precisão      0.768116
F1-Score      0.741259
TP          106.000000
FN           42.000000
FP           32.000000

## 2. Preparação dos Dados
Os dados são carregados diretamente pela URL oficial da base (mantendo o arquivo `.csv` fora do repositório por ultrapassar o limite de 100 MB do GitHub). As etapas aplicadas foram:

* **Transformação logarítmica (`np.log1p`):** aplicada na variável `Amount` para reduzir a assimetria causada por transações de valores muito altos.
* **Padronização (`StandardScaler`):** ajustada exclusivamente nos dados de treino e aplicada no teste para colocar as variáveis na mesma escala e evitar vazamento de dados (*data leakage*).
* **Divisão estratificada (`stratify=y`):** separação entre treino e teste preservando exatamente a proporção original de 0,17% de fraudes em ambos os conjuntos.
Nenhum limiar atingiu Recall de pelo menos 80%.
Melhor alternativa (Maior Recall disponível):
 Limiar        0.100000
Recall        0.716216
Precisão      0.741259
F1-Score      0.728522
TP          106.000000
FN           42.000000
FP           37.000000
## 3. Comparação entre os Modelos
Foram treinados e avaliados diferentes algoritmos usando um `Pipeline` integrado, comparando o desempenho na **classe de fraude (`1`)
**Análise dos resultados:**
* A **Regressão Logística** serviu como referência inicial, apresentando 
Nenhum limiar atingiu Recall de pelo menos 80%.





* O **Random Forest** com ajuste de peso e o **XGBoost** melhoraram a separação da classe minoritária, com o modelo F1- Score apresentando o melhor equilíbrio entre captura de fraudes e controle de falsos positivos.

Comparativo: Padrão vs. Melhor Equilíbrio (F1-Score)
Métrica	Limiar Padrão (0.50)	Melhor Equilíbrio (0.15)
F1-Score	0.7137	0.7413
Recall	0.6149 (61,5%)	0.7162 (71,6%)
Precisão	0.8505 (85,1%)	0.7681 (76,8%)
Fraudes Pegadas (TP)	91	106 (+15 fraudes)
Fraudes Perdidas (FN)	57	42 (-15 fraudes)
Alarmes Falsos (FP)	16	32 (+16 bloqueios)

## 4. Limiar de Decisão e Explicabilidade com SHAP
### Escolha do Limiar de Decisão
O melhor limiar de decisão encontrado na análise do seu notebook é 0.15 (célula [21]), pois é onde o modelo atinge o maior F1-Score (0.7413), equilibrando a captura de fraudes com o controle de alarmes falsos.
No entanto, o limiar "ideal" depende do objetivo principal do negócio. Veja os cenários calculados nas células [20] a [23]:
1. Melhor Equilíbrio Geral: Limiar 0.15 (Recomendado)
•	Métricas: F1-Score de 0.7413 | Recall de 71,62% | Precisão de 76,81%.
•	Impacto prático: Captura 106 das 148 fraudes reais, deixando passar 42 e gerando apenas 32 alarmes falsos em mais de 85 mil transações legítimas. É o ponto ótimo da curva.

### O que o SHAP revelou
Ele mede a importância global absoluta de cada variável no seu modelo de Regressão Logística (ou seja, o quanto cada feature desloca a previsão em média, independentemente de puxar para fraude ou para transação legítima).
•	Destaque absoluto: V4 lidera com folga a importância global no modelo.
•	Segundo bloco mais relevante: V10, seguido de perto por V14, V22 e V13.
•	Demais variáveis visíveis: V9, V16 e V20 aparecem na sequência, com impacto médio menor que os líderes do topo.
O que ainda falta para ler direção e casos de erro
O gráfico de barras da célula [31] mostra apenas o tamanho médio do impacto, sem revelar:
1.	Direção (fraude vs. legítimo): valores altos/baixos de V4, V10 ou V14 aumentam ou reduzem a chance de fraude? (Para isso, vale rodar o beeswarm da célula [26], onde o gráfico de barras apareceu na saída da [31]).
2.	Casos individuais (Falsos Negativos / Falsos Positivos): a célula [29] ainda não mostra saída de gráfico/resultado na tela atual, então ainda não dá para ver o waterfall de uma fraude que escapou ou de um bloqueio indevido.

## 5. O que foi mudado em relação à abordagem da Expert

O ranking de importância global continua praticamente o mesmo (liderado por V4, V10, V14, V22 e V13), mas usar X_train_scaled como background deixa a referência estatística ancorada nos dados de treino, e guardar o resultado como Explanation (explainer(...)) facilita reutilizar o objeto em gráficos como beeswarm ou waterfall sem recalcular tudo do zero.

## Estrutura do Repositório
desafio_fraude.ipynb: Notebook completo com análise exploratória, pré-processamento, treinamento, avaliação comparativa, ajuste de limiar e gráficos SHAP com todas as saídas salvas.
* `README.md`: Documentação técnica do projeto e justificativa das decisões.
