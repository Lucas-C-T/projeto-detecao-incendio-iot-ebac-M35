<details>
<summary>🇬🇧 English Version (click to expand)</summary>

# Fire Detection Project (IoT) - EBAC

## 🎯 Objective
This project is part of EBAC's Data Science course and aims to apply cross-validation techniques to evaluate the performance of classification models in predicting fire occurrences using an environmental sensor dataset.

## 🛠️ Technologies Used
- Python 3.9+  
- Pandas, NumPy  
- Scikit-learn  
- Models: RandomForestClassifier, LogisticRegression  

## 📊 Methodology
1. **Data Exploration:** Loading the dataset, checking data types, and handling missing values (none found).  
2. **Preprocessing:** Removal of non-predictive variables (timestamps and indices) and standardization of data for the logistic regression model.  
3. **Modeling:** Comparison between the Random Forest algorithm and Logistic Regression.  
4. **Validation:** Implementation of *K-Fold* and *Stratified K-Fold* (with 5 splits) to ensure robust evaluation.  
5. **Results:** The *Random Forest* model achieved superior accuracy (~99.99%) compared to *Logistic Regression* (~89.62%), demonstrating greater effectiveness in capturing non-linear relationships from sensor data.  

---
*Project developed as part of EBAC's Data Science course.*
</details>

---


# Projeto: Detecção de Incêndio (IoT) - EBAC

## 🎯 Objetivo
Este projeto faz parte do curso de Data Science da EBAC e tem como objetivo aplicar técnicas de validação cruzada (Cross-Validation) para avaliar a performance de modelos de classificação na predição de ocorrência de incêndios, utilizando uma base de dados de sensores ambientais.

## 🛠️ Tecnologias Utilizadas
- Python 3.9+
- Pandas, NumPy
- Scikit-learn
- Modelos: RandomForestClassifier, LogisticRegression

## 📊 Metodologia
1. **Exploração dos dados**: Carregamento da base, verificação de tipos de dados e tratamento de valores nulos (verificado inexistência).
2. **Pré-processamento**: Remoção de variáveis não preditivas (timestamps e índices) e padronização dos dados para o modelo de regressão logística.
3. **Modelagem**: Comparação entre o algoritmo Random Forest e a Regressão Logística.
4. **Validação**: Implementação de *K-Fold* e *Stratified K-Fold* (com 5 splits) para garantir a robustez da avaliação.
5. **Resultado**: O modelo *Random Forest* apresentou uma acurácia superior (aprox. 99,99%) em comparação à *Regressão Logística* (aprox. 89,62%), demonstrando maior eficácia em capturar as relações não-lineares dos sensores.
