# Titanic

## Objetivo: desenvolver um modelo preditivo capaz de estimar a probabilidade de sobrevivência de um passageiro no desastre do Titanic

## Base de dados: composta por dados reais de passageiros do Titanic

## Variáveis:
- PassengerId: o número de identificação do passageiro;<br>
- Survived: indica se o passageiro sobreviveu (1) ou não (0);<br>
- Class: classificação do ticket, sendo 1 = 1º, 2 = 2º, 3 = 3º;<br>
- Name: nome do passageiro;<br>
- Sex: sexo do passageiro;<br>
- Age: idade do passageiro;<br>
- SibSp: número de irmãos/cônjuges a bordo;<br>
- Parch: número de pais/filhos a bordo;<br>
- Ticket: ticket do passageiro;<br>
- Fare: tarifa do passageiro;<br>
- Cabin: cabine do passageiro;<br>
- Embarked: o porto de embarcação, sendo: C = Cherbourg, Q = Queenstown, S = Southampton.

## Modelo escolhido: XGBoost com e sem ajuste de hiperparâmetros

## Etapas

### 1. Visualização e tratamento de dados:<br>
- Verificação dos tipos de dados;<br>
- Verificação da distribuição dos dados;<br>
- Tratamento de dados ausentes;<br>
- Tratamento de variáveis categóricas.

### 2. Separação entre x_train, y_train e x_test

### 3. Balanceamento dos dados de treino, utilizando o SMOTE

### 4. Padronização de x_train e x_test, utilizando o StandardScaler

### 5. Modelo 1:
- No modelo 1 foi aplicado o XGBoost sem ajuste de hiperparâmetros;<br>
- Ao submeter os resultados no Kaggle foi possível obter um score de 0.75119.<br>

### 6. Modelo 2:
- Nesse modelo foi aplicado o XGBoost, com ajuste de hiperparâmetros;<br>
- Foi utilizado o GridSearch para encontrar os melhores parâmetros;<br>
- Melhores parâmetros encontrados:<br>
- colsample_bylevel: 0.8;<br>
- colsample_bytree: 0.8;<br>
- gamma: 0;<br>
- learning_rate: 0.1;<br>
- max_depth: 9;<br>
- min_child_weight: 3;<br>
- n_estimators: 200;<br>
- reg_alpha: 0;<br>
- reg_lambda: 1;<br>
- scale_pos_weight: 1;<br>
- subsample: 0.6;<br>

### 7. Resultados:
O modelo 2, com o ajuste de hiperparâmetros, obteve uma melhora no score, de 0.75119 para 0.75837. Demonstrando maior capacidade de generalização e redução de overfitting em relação ao modelo inicial.

## Conclusão:
O modelo XGBoost mostrou-se eficaz e robusto para o problema de classificação de sobrevivência no Titanic.<br>
Após o ajuste de hiperparâmetros, o desempenho foi aprimorado, refletindo uma melhor capacidade de aprendizado e generalização.<br>
Portanto, o Modelo 2 representa uma versão mais otimizada e confiável, evidenciando o potencial do XGBoost em tarefas de predição baseadas em dados estruturados.
