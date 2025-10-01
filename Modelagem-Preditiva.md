# **Modelagem Preditiva**

Após a etapa de **Análise e Pré-processamento dos Dados**, a fase de modelagem foi iniciada com o objetivo de **treinar, avaliar e otimizar** múltiplos algoritmos de **Machine Learning** para prever o destino de viagem dos usuários. A abordagem foi dividida em duas etapas principais: o **treinamento de modelos baseline** e a **otimização de hiperparâmetros** dos modelos mais promissores.

## **📊 Modelos Baseline**

Para estabelecer uma base de comparação de performance, foi selecionado um conjunto **diversificado de algoritmos de classificação**. Cada um desses modelos foi treinado com suas **configurações padrão** (ou com pequenos ajustes pré-definidos, como `random_state=42` para garantir a **reprodutibilidade**).

### **🌳 Modelos de Árvore e Ensembles**

- **`DecisionTreeClassifier`**: Cria um modelo de classificação baseado em **regras de decisão simples**, aprendidas a partir dos dados, semelhantes a um fluxograma.

- **`RandomForestClassifier`**: Um modelo de **ensemble** que constrói várias árvores de decisão durante o treinamento e combina seus resultados para obter uma previsão mais **precisa e robusta**, reduzindo o **sobreajuste (overfitting)**.

- **`GradientBoostingClassifier`**: Constrói árvores de forma **sequencial**, onde cada nova árvore corrige os erros da anterior. É um método **poderoso** que geralmente oferece **alta performance**.

- **`AdaBoostClassifier`**: Um dos primeiros algoritmos de **boosting**, que treina classificadores de forma sequencial, dando **mais peso** aos exemplos classificados incorretamente na iteração anterior.

- **`ExtraTreesClassifier` (Extremely Randomized Trees)**: Semelhante ao Random Forest, mas introduz **mais aleatoriedade** na forma como os pontos de corte são selecionados, o que pode **aumentar a velocidade** e **reduzir a variância**.

- **`ExtraTreeClassifier`**: Representa uma **única árvore de decisão extremamente randomizada**, sendo o bloco de construção do ExtraTreesClassifier.

- **`XGBClassifier` (Extreme Gradient Boosting)**: Uma implementação **otimizada e de alta performance** do Gradient Boosting, conhecida por sua **velocidade e precisão** em competições de Machine Learning.

### **📈 Modelos Lineares**

- **`LogisticRegression`**: Um algoritmo **estatístico** usado para classificação que modela a **probabilidade** de uma determinada classe ou evento existir.

- **`RidgeClassifier`**: Um classificador linear que adiciona uma **regularização L2** para evitar que os coeficientes do modelo se tornem muito grandes, tornando-o **mais robusto**.

- **`SGDClassifier` (Stochastic Gradient Descent)**: Um classificador linear otimizado através do **gradiente descendente estocástico**, eficiente para trabalhar com **grandes volumes de dados**.

- **`PassiveAggressiveClassifier`**: Um algoritmo de **aprendizado online** que permanece "passivo" em amostras corretamente classificadas e se torna "agressivo" ao atualizar seus pesos quando encontra um erro.

- **`Perceptron`**: Um dos algoritmos **mais simples** de classificação, que serve como a base para **redes neurais**. Ele aprende um **separador linear** para os dados.

### **🎯 Máquinas de Vetores de Suporte (SVM)**

- **`SVC` (Support Vector Classifier)**: Encontra o **hiperplano** que melhor separa as classes no espaço de características, sendo muito **eficaz em espaços de alta dimensão**.

- **`LinearSVC`**: Uma versão do SVM específica para **classificação linear**, otimizada para ser **mais rápida** em grandes conjuntos de dados.

- **`NuSVC`**: Uma variação do SVC que permite **controlar o número de vetores de suporte**, oferecendo uma forma alternativa de **regularização**.

### **📊 Modelos de Naive Bayes**

- **`GaussianNB` (Gaussian Naive Bayes)**: Uma variação do Naive Bayes que assume que as características seguem uma **distribuição gaussiana (normal)**.

- **`BernoulliNB`**: Uma versão do Naive Bayes projetada para **características binárias** (que assumem valores como verdadeiro/falso ou 0/1).

### **🧠 Redes Neurais**

- **`MLPClassifier` (Multi-layer Perceptron)**: Um modelo de **rede neural artificial** que consiste em **múltiplas camadas de neurônios**, capaz de aprender **padrões complexos e não-lineares** nos dados.

### **📐 Análise Discriminante**

- **`LinearDiscriminantAnalysis` (LDA)**: Um classificador que aprende um **limite de decisão linear** entre as classes, projetando os dados em um **espaço de menor dimensão**.

- **`QuadraticDiscriminantAnalysis` (QDA)**: Semelhante ao LDA, mas capaz de aprender um **limite de decisão quadrático**, sendo **mais flexível**.

---

Cada modelo foi treinado e avaliado com métricas como **acurácia, precisão, recall e F1-score**. Os **resultados, parâmetros e artefatos** de cada treinamento foram registrados e versionados utilizando **MLflow**, garantindo o **rastreamento de cada experimento**.

## **⚙️ Otimização de Hiperparâmetros**

Após a avaliação dos **modelos baseline**, os **10 modelos com o melhor desempenho de acurácia** no conjunto de teste foram selecionados para uma etapa de **otimização**.

Para esta fase, foi utilizada a técnica de **Grid Search com Validação Cruzada (`GridSearchCV`)**. Para cada um dos modelos selecionados, um **grid de diferentes combinações de hiperparâmetros** foi definido no arquivo `models_config.py`. O **`GridSearchCV`** testou **exaustivamente todas as combinações possíveis**, utilizando **validação cruzada (`cv=5`)** para encontrar os parâmetros que **maximizavam a acurácia** do modelo.

O **melhor estimador** encontrado pelo Grid Search foi então treinado novamente com **todo o conjunto de dados de treino** e utilizado para a **avaliação final**, gerando **métricas de performance, relatórios de classificação e matrizes de confusão**. Este processo assegurou que os **modelos finais** fossem não apenas **performáticos**, mas também **robustos e generalizáveis**.