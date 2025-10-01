## Análise Exploratória de Dados

### O trabalho foi iniciado com a preparação do ambiente, onde são importadas as bibliotecas necessárias para manipulação e análise dos dados. Foram utilizadas ferramentas como Pandas para organização em DataFrames, Matplotlib e Seaborn para geração de gráficos e visualizações, além de funções do Scikit-learn voltadas para pré-processamento e análise estatística. Esse conjunto nos garantiu tanto a manipulação eficiente dos dados quanto a possibilidade de aplicar técnicas analíticas e de aprendizado de máquina posteriormente.

### Em seguida, é realizado o carregamento do dataset a partir de um repositório armazenado em uma instancia no S3 da AWS. O arquivo contém informações relacionadas a perfis de viajantes, incluindo variáveis como idade, custo desejado para a viagem, preferências de atividades (praia, natureza, cultura, festas, gastronomia e compras), além de dados categóricos como cidade de origem e cidade de destino. Após o carregamento, realizamos a verificação da estrutura do dataset e a presença de valores nulos. 

### Na etapa de preparação e limpeza, fizemos a conversão de algumas colunas numéricas, convertendo elas para que sejam convertidas para o tipo correto, evitando problemas em cálculos estatísticos. Em seguida removemos os valores ausentes, assegurando consistência, e registros duplicados são verificados para que não interfiram na análise. 

### Um ponto importante do processamento que realizamos foi o agrupamento de categorias pouco representativas. Para simplificar a análise, todas as cidades destino com menos de 100 registros foram reunidas em uma categoria chamada “Outras cidades”. Essa estratégia reduz a dispersão das categorias, permitindo uma análise mais clara e facilitando o uso em modelos preditivos, já que variáveis categóricas muito fragmentadas podem prejudicar a performance.

### Na análise exploratória dos dados (EDA), diferentes métodos gráficos são aplicados para melhor compreensão. Os histogramas mostram a distribuição de variáveis como idade e custo desejado, permitindo identificar padrões, como concentrações em determinadas faixas etárias ou preferências de gastos. 

<img width="859" height="470" alt="image" src="https://github.com/user-attachments/assets/2488d189-36b3-4e04-a64e-edd23ce4e719" />

Os boxplots complementam essa visão, destacando valores extremos (outliers) que podem indicar casos atípicos. Já os gráficos de barras são aplicados em variáveis categóricas, como cidades de origem e de destino, ajudando a visualizar quais locais aparecem com maior frequência no conjunto.

<img width="799" height="470" alt="image" src="https://github.com/user-attachments/assets/3bd6cbbf-43f3-4a37-ae06-af279093689c" />

Após a fase de exploração inicial, o notebook avança para a análise de relevância das variáveis em relação ao destino da viagem. Para isso, primeiramente é necessário preparar os dados. A coluna Cidade_Origem, que é categórica, é convertida em valores numéricos por meio do LabelEncoder, permitindo que os algoritmos estatísticos consigam processar essa informação.

### Em seguida, ocorre a separação entre variáveis independentes (X) e a variável alvo (y). Todas as colunas do dataset, exceto a de Cidade_Destino, são consideradas atributos preditores. Já o destino da viagem (variável alvo) também é convertido de texto para números com o LabelEncoder, de modo que cada cidade seja representada por um código inteiro.


> > >                Feature     F-Score        P-Value  Mutual Information
> > > 0        Prefere_Praia  361.505261   0.000000e+00            0.119622
> > > 1      Prefere_Cultura  222.333098   0.000000e+00            0.063091
> > > 2      Prefere_Compras  139.099216  1.185933e-307            0.050401
> > > 3       Prefere_Festas   78.032706  1.739482e-172            0.024985
> > > 4  Prefere_Gastronomia   76.687317  1.850074e-169            0.021514
> > > 5     Prefere_Natureza   56.894175  1.028023e-124            0.020993
> > > 6                Idade    2.088640   1.787411e-02            0.000000
> > > 7       Custo_Desejado    1.635162   8.199963e-02            0.064190
> > > 8        Cidade_Origem    0.944701   4.955718e-01            0.002284