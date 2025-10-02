## **Análise Exploratória de Dados**

O trabalho foi iniciado com a **preparação do ambiente**, onde foram importadas as bibliotecas necessárias para manipulação e análise dos dados. Foram utilizadas ferramentas como **Pandas** para organização em DataFrames, **Matplotlib e Seaborn** para geração de gráficos e visualizações, além de funções do **Scikit-learn** voltadas para pré-processamento e análise estatística. Esse conjunto garantiu tanto a manipulação eficiente dos dados quanto a possibilidade de aplicar técnicas analíticas e de aprendizado de máquina posteriormente.

Em seguida, realizou-se o **carregamento do dataset** a partir de um repositório armazenado em uma instância no **S3 da AWS**. O arquivo continha informações relacionadas a **perfis de viajantes**, incluindo variáveis como **idade, custo desejado para a viagem, preferências de atividades** (praia, natureza, cultura, festas, gastronomia e compras), além de **dados categóricos** como cidade de origem e cidade de destino. Após o carregamento, foi feita a **verificação da estrutura do dataset** e da **presença de valores nulos**.

Na etapa de **preparação e limpeza**, algumas colunas numéricas foram **convertidas para o tipo adequado**, evitando problemas em cálculos estatísticos. Em seguida, **valores ausentes foram removidos**, assegurando consistência, e **registros duplicados foram verificados** para que não interferissem na análise.

Um ponto importante do processamento realizado foi o **agrupamento de categorias pouco representativas**. Para simplificar a análise, todas as cidades de destino com **menos de 100 registros** foram reunidas em uma categoria chamada **"Outras cidades"**. Essa estratégia **reduziu a dispersão das categorias**, permitindo uma análise mais clara e facilitando o uso em modelos preditivos, já que variáveis categóricas muito fragmentadas podem prejudicar a performance.

Na **análise exploratória dos dados (EDA)**, diferentes métodos gráficos foram aplicados para melhor compreensão. Os **histogramas** mostraram a distribuição de variáveis como idade e custo desejado, permitindo identificar padrões, como concentrações em determinadas faixas etárias ou preferências de gastos.

<img width="859" height="470" alt="image" src="https://github.com/user-attachments/assets/2488d189-36b3-4e04-a64e-edd23ce4e719" />

**Imagem 01 - Histograma de Distribuição de Idade**

Os **boxplots** complementaram essa visão, destacando **valores extremos (outliers)** que podem indicar casos atípicos. Já os **gráficos de barras** foram aplicados em variáveis categóricas, como cidades de origem e de destino, ajudando a visualizar quais locais apareceram com maior frequência no conjunto.

<img width="799" height="470" alt="image" src="https://github.com/user-attachments/assets/3bd6cbbf-43f3-4a37-ae06-af279093689c" />

**Imagem 02 - Boxplot Destacando Valores Extremos**

Após a fase de exploração inicial, o notebook avançou para a **análise de relevância das variáveis** em relação ao destino da viagem. Para isso, primeiramente foi necessário **preparar os dados**. A coluna **Cidade_Origem**, de natureza categórica, foi convertida em valores numéricos por meio do **LabelEncoder**, permitindo que os algoritmos estatísticos conseguissem processar essa informação.

Em seguida, foi feita a **separação entre variáveis independentes (X) e a variável alvo (y)**. Todas as colunas do dataset, exceto a de Cidade_Destino, foram consideradas **atributos preditores**. Já o **destino da viagem (variável alvo)** também foi convertido de texto para números com o **LabelEncoder**, de modo que cada cidade fosse representada por um **código inteiro**.