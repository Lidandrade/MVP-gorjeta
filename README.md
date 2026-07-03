# MVP - Análise de Gorjetas & Machine Learning 🍽️💰

**Aluna:** Lidiane Andrade de Sousa de Aragão  
**Matrícula:** 4052025002357  
**Instituição:** PUC-Rio 
📊 Dataset: https://urldefense.com/v3/__https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv__;!!DQ-nSvxKDYET!cIoFvjrgH4toxbMr016_Argv_jWLwV1GvB1bNrO4JLnze8wxVwaGYrcB7yE1TcgvL7kdHK2-

---

## 📌 Visão Geral do Projeto
Este projeto de MVP foi desenvolvido em duas fases complementares, utilizando dados de atendimento de um restaurante para entender e prever o comportamento de consumo através do valor das gorjetas deixadas pelos clientes. O objetivo prático é apoiar a gestão do estabelecimento no planejamento de escalas, previsão de faturamento e incentivos para a equipe.

---

## 📊 Fase 1: Análise Exploratória de Dados (EDA)
Na primeira fase do projeto, o foco foi a compreensão dos dados históricos através de estatísticas descritivas e visualizações gráficas.
* **Principais Descobertas:**
  * A maior parte das contas está concentrada em valores moderados, com uma distribuição assimétrica.
  * Identificou-se uma forte relação linear e positiva entre o valor total da conta e o valor da gorjeta (quanto maior a conta, maior tende a ser a gorjeta).
  * Variáveis categóricas, como o sexo de quem paga a conta, apresentaram pouca variação no impacto direto do valor médio das gorjetas.

---

## 🤖 Fase 2: Modelagem Preditiva (Machine Learning)
Na segunda fase, o projeto avançou para o desenvolvimento de modelos de **Machine Learning Supervisionado (Regressão)** para prever o valor financeiro exato da gorjeta com base nas características da mesa (valor da conta, tamanho do grupo, dia, horário, se há fumantes, etc.).

* **Destaques Técnico-Científicos da Solução:**
  * **Prevenção de Data Leakage:** Todo o tratamento de dados (padronização com `StandardScaler` e codificação com `OneHotEncoder`) foi estruturado de forma robusta e isolada utilizando `Pipeline` e `ColumnTransformer`.
  * **Modelos Avaliados:** Foram testados modelos como *Ridge Regression* e algoritmos baseados em árvores como *Random Forest Regressor*, comparados contra um modelo de referência (*Baseline* baseado na média/mediana).
  * **Otimização:** Foi aplicado o `RandomizedSearchCV` para o ajuste fino dos hiperparâmetros, garantindo a escolha da melhor configuração dos algoritmos para redução do erro médio de previsão.

---

## 🚀 Como Executar o Projeto

Os códigos e relatórios completos estão divididos nos arquivos do repositório. Você pode abrir e executar as soluções diretamente no ambiente Google Colab através dos links abaixo:

* 📈 **[Abrir o Notebook do MVP de Machine Learning (Fase 2)](https://colab.research.google.com/github/Lidandrade/MVP-gorjeta/blob/main/MVP_Machine_Learning.ipynb)** — *Contém todo o pipeline de dados, treinamento dos modelos, otimização de hiperparâmetros e conclusões preditivas.*
* 📄 **[Abrir a Análise Descritiva Original (Fase 1)](https://colab.research.google.com/github/Lidandrade/MVP-gorjeta/blob/main/MVP_Lidiane_.ipynb)** — *Contém o estudo descritivo inicial e os gráficos do dataset.*

buncZSgMBN7F3KSgEF35vMHC5ZfLKOc$

