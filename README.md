# Amazon Sales Data Analysis 📊

Este projeto realiza uma análise exploratória e limpeza de dados (EDA) de um conjunto de dados com mais de 1.000 produtos da Amazon, focando em avaliações, ratings e métricas de preços.

## 📋 Descrição do Projeto
O notebook analisa o "Amazon Sales Dataset", extraindo insights sobre o comportamento dos consumidores, a distribuição de preços e a popularidade das categorias de produtos. O objetivo principal é limpar os dados brutos e visualizar as relações entre descontos, classificações (ratings) e volume de vendas.

## 🎯 Objetivo
- Realizar a limpeza de tipos de dados (conversão de strings de preços/porcentagens para numéricos).
- Tratar valores ausentes (imputação pela mediana em `rating_count`).
- Analisar a distribuição de preços e descontos.
- Identificar correlações entre métricas de avaliação e contagem de ratings.

## 🚀 Fluxo de Trabalho
1.  **Input**: Download e extração do dataset via Kaggle API.
2.  **Data Preparation**: Carregamento dos dados e análise inicial de tipos/nulos.
3.  **Data Cleaning**: 
    - Remoção de símbolos de moeda (₹) e vírgulas.
    - Conversão de `discounted_price`, `actual_price`, `discount_percentage` e `rating` para tipos float.
    - Tratamento de nulos na coluna `rating_count`.
4.  **EDA (Análise Exploratória)**:
    - Estatísticas descritivas.
    - Visualização da distribuição de preços com Histogramas e KDE.
    - Análise de dispersão e correlação.

## 🛠️ Técnicas e Bibliotecas Utilizadas
- **Python**: Linguagem principal.
- **Pandas**: Manipulação e tratamento de dados estruturados.
- **Matplotlib/Seaborn**: Visualização de dados e plotagem de gráficos estatísticos.
- **Zipfile/OS**: Gerenciamento de arquivos do sistema.

## 📈 Principais Resultados
- **Distribuição de Preços**: O conjunto de dados apresenta uma distribuição assimétrica à direita (right-skewed), onde a maioria dos produtos custa menos de ₹1.000, mas existem outliers que chegam a ₹77.990.
- **Qualidade dos Dados**: Identificou-se a necessidade de limpeza rigorosa em colunas que misturavam caracteres especiais com valores numéricos.
- **Ratings**: A maioria dos produtos possui classificações acima de 4.0, indicando um viés de catálogo para produtos bem avaliados.

## 💻 Como executar o notebook
1.  Certifique-se de ter o Python instalado.
2.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
3.  Coloque suas credenciais do Kaggle (`kaggle.json`) para permitir o download automático dos dados ou baixe manualmente o [Amazon Sales Dataset](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset).
4.  Abra o arquivo `amazon-sales-data-analysis.ipynb` em um ambiente Jupyter ou VS Code e execute as células sequencialmente.