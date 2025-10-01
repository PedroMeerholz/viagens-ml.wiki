## Análise Exploratória de Dados

### O trabalho foi iniciado com a preparação do ambiente, onde são importadas as bibliotecas necessárias para manipulação e análise dos dados. Foram utilizadas ferramentas como Pandas para organização em DataFrames, Matplotlib e Seaborn para geração de gráficos e visualizações, além de funções do Scikit-learn voltadas para pré-processamento e análise estatística. Esse conjunto nos garantiu tanto a manipulação eficiente dos dados quanto a possibilidade de aplicar técnicas analíticas e de aprendizado de máquina posteriormente.

### Em seguida, é realizado o carregamento do dataset a partir de um repositório armazenado em uma instancia no S3 da AWS. O arquivo contém informações relacionadas a perfis de viajantes, incluindo variáveis como idade, custo desejado para a viagem, preferências de atividades (praia, natureza, cultura, festas, gastronomia e compras), além de dados categóricos como cidade de origem e cidade de destino. Após o carregamento, realizamos a verificação da estrutura do dataset e a presença de valores nulos. 

### Na etapa de preparação e limpeza, fizemos a conversão de algumas colunas numéricas, convertendo elas para que sejam convertidas para o tipo correto, evitando problemas em cálculos estatísticos. Em seguida removemos os valores ausentes, assegurando consistência, e registros duplicados são verificados para que não interfiram na análise. 

### Um ponto importante do processamento que realizamos foi o agrupamento de categorias pouco representativas. Para simplificar a análise, todas as cidades destino com menos de 100 registros foram reunidas em uma categoria chamada “Outras cidades”. Essa estratégia reduz a dispersão das categorias, permitindo uma análise mais clara e facilitando o uso em modelos preditivos, já que variáveis categóricas muito fragmentadas podem prejudicar a performance.

### Na análise exploratória dos dados (EDA), diferentes métodos gráficos são aplicados para melhor compreensão. 

<img width="859" height="470" alt="image" src="https://github.com/user-attachments/assets/2488d189-36b3-4e04-a64e-edd23ce4e719" />


Os histogramas mostram a distribuição de variáveis como idade e custo desejado, permitindo identificar padrões, como concentrações em determinadas faixas etárias ou preferências de gastos. Os boxplots complementam essa visão, destacando valores extremos (outliers) que podem indicar casos atípicos. Já os gráficos de barras são aplicados em variáveis categóricas, como cidades de origem e de destino, ajudando a visualizar quais locais aparecem com maior frequência no conjunto.

### Até esse ponto, o trabalho estabelece um pipeline de análise bem estruturado: o dataset é carregado, limpo, transformado e explorado visualmente. Isso cria a base necessária para avançar em análises mais complexas, como correlações entre variáveis, seleção de atributos mais relevantes e até a construção de modelos preditivos para entender o perfil dos viajantes e prever destinos prováveis.