# 📊 MVP - Análise Exploratória e Pré-processamento de Dados

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![License](https://img.shields.io/badge/License-Educational-lightgrey)

---

## 📌 Descrição

Este projeto tem como objetivo realizar a **análise exploratória (EDA)** e o **pré-processamento de dados** de um dataset de risco de crédito, identificando padrões, inconsistências e preparando os dados para uso futuro em modelos de machine learning.

O trabalho foi desenvolvido como parte de um MVP, seguindo boas práticas de análise de dados e documentação.

---

## 🎯 Objetivo

Compreender os fatores relacionados ao risco de crédito e garantir a qualidade dos dados por meio de:

* limpeza de dados
* tratamento de valores faltantes
* identificação e análise de outliers
* transformação de variáveis

---

## 📁 Dataset

O dataset utilizado foi obtido no Kaggle:

* **Nome:** Credit Risk Dataset
* **Fonte:** https://www.kaggle.com/datasets/laotse/credit-risk-dataset

### 📊 Descrição dos dados

O conjunto contém informações sobre clientes e empréstimos, incluindo:

* Idade (`person_age`)
* Renda (`person_income`)
* Tempo de emprego (`person_emp_length`)
* Valor do empréstimo (`loan_amnt`)
* Taxa de juros (`loan_int_rate`)
* Percentual da renda comprometida (`loan_percent_income`)
* Histórico de crédito
* Status do empréstimo (`loan_status`)

A variável alvo é:
👉 **`loan_status` (risco de crédito)**

---

## ⚙️ Tecnologias utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📌 Etapas realizadas

### 🔹 1. Definição do problema

* Problema de **classificação supervisionada**
* Objetivo: prever risco de crédito

### 🔹 2. Análise exploratória (EDA)

* Estatísticas descritivas
* Identificação de valores faltantes
* Análise de distribuição
* Visualizações (histogramas, boxplots, heatmap)
* Análise de correlação

### 🔹 3. Tratamento de dados

* Imputação de valores faltantes (mediana)
* Criação de variáveis indicadoras (flags)
* Tratamento de outliers com limites plausíveis
* Transformação logarítmica

### 🔹 4. Transformações

* One-hot encoding para variáveis categóricas
* Conversão de variável ordinal (`loan_grade`)
* Codificação binária

### 🔹 5. Validação

* Reanálise após tratamento
* Verificação de consistência dos dados

---

## 📈 Principais insights

* Clientes com maior **percentual de renda comprometida** apresentam maior risco
* **Taxas de juros mais altas** estão associadas a clientes mais arriscados
* A variável alvo apresenta **desbalanceamento de classes**
* A transformação logarítmica melhorou a distribuição da renda

---

## 🚀 Resultado

O dataset foi:

* limpo
* tratado
* enriquecido com novas variáveis

👉 Agora está preparado para:

* modelagem preditiva
* análise avançada
* aplicação em modelos de machine learning

---

## ▶️ Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/MoacyrZ/MVP---Analise-de-Dados.git
```

2. Acesse a pasta do projeto:

```bash
cd MVP---Analise-de-Dados
```

3. Instale as dependências:

```bash
pip install pandas numpy matplotlib seaborn
```

4. Execute o notebook no Google Colab ou Jupyter Notebook

---

## 📂 Estrutura do projeto

```bash
├── credit_risk_dataset.csv
├── Untitled2.ipynb
├── README.md
```

---

## 🔮 Próximos passos

* Construção de modelos de machine learning
* Avaliação com métricas (accuracy, precision, recall, F1-score)
* Tratamento de desbalanceamento de classes
* Otimização de hiperparâmetros

---

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais como parte de um MVP em análise de dados.
