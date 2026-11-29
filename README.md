# Inteligencia-Artificial

**Repositório da Disciplina:** Inteligência Artificial

Este repositório contém todos os notebooks, códigos e atividades desenvolvidos durante a disciplina de Inteligência Artificial.

---

## 📁 Estrutura de Arquivos

### 1. `Exercícios_Python_NathanCarvalho_6B_Noturno.ipynb`
Notebook desenvolvido no Google Colab contendo a solução individual de **50 exercícios de fixação em Python**. O arquivo inclui desde conceitos básicos até manipulação de estruturas de dados e tratamento de exceções, com comentários explicativos para cada solução.
* **Acesse aqui:**
  * **Arquivo GitHub:** [Exercícios_Python_NathanCarvalho_6B_Noturno.ipynb](Exercícios_Python_NathanCarvalho_6B_Noturno.ipynb)
  * **Link do Colab:** [Abrir no Google Colab](https://colab.research.google.com/drive/1RYubUzWtKtlPShJ1gQ_JNKxqMJpU_AzY?usp=sharing)

### 2. `Exercícios_Python_Ciencia_de_dados.ipynb`
Notebook desenvolvido no Google Colab contendo a resolução integral de **80 exercícios práticos** voltados à computação científica, álgebra linear, análise de dados e visualização gráfica para Inteligência Artificial, divididos em 4 módulos fundamentais:
* **NumPy (20 exercícios):** Manipulação de matrizes e vetores multidimensionais, fatiamento, remodelagem (`reshape`), cálculos estatísticos e álgebra linear.
* **SciPy (20 exercícios):** Computação científica aplicada, integrais numéricas (simples e duplas), equações diferenciais ordinárias (EDOs), otimização, interpolações e Transformadas de Fourier (FFT).
* **Pandas (20 exercícios):** Estruturação e manipulação de dados tabulares em `DataFrames`, leitura/escrita de arquivos (CSV e Excel), filtros condicionais, agrupamentos (`groupby`), tabelas dinâmicas e tratamento de dados ausentes.
* **Matplotlib (20 exercícios):** Construção e estilização de gráficos 2D e 3D (linhas, dispersão, histogramas, barras empilhadas, pizza, painéis com subplots e exportação em PDF).
* **Acesse aqui:**
  * **Arquivo GitHub:** [Exercícios_Python_Ciencia_de_dados.ipynb](Exercícios_Python_Ciencia_de__dados.ipynb)
  * **Link do Colab:** [Abrir no Google Colab](https://colab.research.google.com/drive/1tqksj7M1Ezl80_GhYZ1BxhgxI-QoIg6i?usp=sharing)

### 3. `Dataset Iris SVM`
Avaliação do dataset Iris com SVM no Kaggle. Utilizando o dataset Iris fornecido pelo Professor, é realizada uma análise exploratória dos dados e, em seguida, o desenvolvimento de um modelo de classificação utilizando o algoritmo Support Vector Machine (SVM) para identificar 3 espécies de flores, sendo elas:
_Setosa_, _Versicolor_, _Virginica_.
* **Acesse aqui:**
  * Arquivo GitHub: [Dataset Iris SVM](Dataset_Iris_SVM.ipynb)
  * **Link do Kaggle:** [Abrir no Kaggle](https://www.kaggle.com/code/nathancarvalho125/dataset-iris-svm)

### 4. `Nathan_Carvalho_relatorio`
Relatório técnico desenvolvido para a disciplina. O objetivo deste trabalho é desenvolver um modelo capaz de prever o preço de imóveis a partir das características presentes no banco de dados.
* **Acesse aqui:**
  * Arquivo GitHub: [Nathan_Carvalho_relatorio](Nathan_Carvalho_Relatorio.ipynb)
  * **Link do Kaggle:** [Abrir no Kaggle](https://www.kaggle.com/code/nathancarvalho125/nathan-carvalho-relatorio)

### 5. `Atividade dataset Iris`
O objetivo desta atividade é rodar os modelos de SVM, Árvore de Decisão, Floresta Aleatória e Boosting para o dataset IRIS. A análise consiste em verificar qual dos modelos apresenta melhor sensibilidade e acurácia, executando os modelos com e sem o uso de GridSearchCV.
* **Acesse aqui:**
  * Arquivo GitHub: [Atividade dataset Iris](Atividade_dataset_Iris.ipynb)
  * **Link do Kaggle:** [Abrir no Kaggle](https://www.kaggle.com/code/nathancarvalho125/atividade-dataset-iris)

### 6. `Fishmorph_Dataset.ipynb`
Notebook focado na classificação taxonômica de peixes de água doce utilizando o dataset Fishmorph. O projeto abrange a importação dos dados morfológicos (10 características), tratamento de classes (filtragem para manter apenas famílias taxonômicas com 10 ou mais registros) e a aplicação de técnicas avançadas de Machine Learning. Foi desenvolvido um `Pipeline` integrando padronização de dados (`StandardScaler`) e um classificador SVM (`SVC`), além da otimização de hiperparâmetros (C, gamma e kernel) utilizando validação cruzada com `GridSearchCV`. O modelo final alcançou uma acurácia de 68,62% na classificação de 90 famílias diferentes.
* **Acesse aqui:**
  * Arquivo GitHub: [Fishmorph_Dataset.ipynb](Fishmorph_Dataset.ipynb)
  * **Link do Google Colab:** [Abrir no Google Colab](https://colab.research.google.com/drive/1JU-8IZkwCSgwnMqH2FG_rxX5J-iz3-NN?usp=sharing)

### 7. `KMeans_Iris_Aula_Guiada_Completa_Colab.ipynb`
Atividade de Aprendizado de Máquina Não Supervisionado desenvolvida no Google Colab. O notebook explora uma das principais técnicas da área, o Clustering, utilizando o algoritmo K-Means, a biblioteca Scikit-learn e o conjunto de dados Iris. O objetivo é compreender como algoritmos de Machine Learning conseguem identificar padrões e formar agrupamentos em conjuntos de dados sem conhecer previamente as classes dos exemplos: as espécies reais (target) não entram no treinamento e são usadas apenas na interpretação externa dos resultados.
* **Acesse aqui:**
  * Arquivo GitHub: [KMeans_Iris_Aula_Guiada_Completa_Colab.ipynb](KMeans_Iris_Aula_Guiada_Completa_Colab.ipynb)
  * **Link do Google Colab:** [Abrir no Google Colab](https://colab.research.google.com/drive/1wCw71HTFuDvtrP0M-bGNgkltjHtVnGep?usp=sharing)

### 8. `EdgeImpulse_NathanCarvalho`
O objetivo desta atividade é desenvolver um sistema de reconhecimento de movimentos utilizando técnicas de Machine Learning por meio da plataforma Edge Impulse. Durante a atividade foram realizadas a coleta de dados de sensores (acelerômetro), a organização de um conjunto de dados, o desenvolvimento de um modelo de classificação, o treinamento de uma rede neural, a avaliação dos resultados e a experimentação da identificação de movimentos desconhecidos por meio de detecção de anomalias.
* **Acesse aqui:**
  * Arquivo GitHub: [EdgeImpulse_NathanCarvalho](https://studio.edgeimpulse.com/public/1172969/live/)
  * **Link do Edge Impulse:** [Abrir no Edge Impulse](https://studio.edgeimpulse.com/public/1172969/live/)

---

## 🚀 Releases

Conforme as regras da disciplina, cada nova entrega de atividade gera um novo Release neste repositório com a data exata da entrega, garantindo o versionamento correto dos trabalhos submetidos para avaliação:

* **Release 1 (50 Questões):** Fundamentos de Python, estruturas de repetição, funções, coleções e tratamento de exceções.
* **Release 2 (80 Questões):** Aplicação prática das bibliotecas NumPy, SciPy, Pandas e Matplotlib em Ciência de Dados e Inteligência Artificial.
* **Release 3:** Aplicação de SVM no Dataset Iris.
* **Release 4:** Relatório técnico de previsão de preço de imóveis.
* **Release 5:** Avaliação de múltiplos modelos e GridSearchCV com Dataset Iris.
* **Release 6:** Processamento, Pipeline SVM e Otimização com o Fishmorph Dataset.
* **Release 7:** Aprendizado não supervisionado com K-Means no Dataset Iris: padronização, PCA, método do cotovelo, Silhouette Score e ARI.
