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
