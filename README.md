# Engenharia e Ciência de Dados

Projetos práticos de dados em Python e SQL: orquestração de pipelines, data warehouse, SQL analítico, estatística e machine learning. Cada pasta é independente.

Por [Davi Oliveira](https://davioliveira.tech), Engenharia de Dados e IA Aplicada, para negócios.

---

## Engenharia de Dados

| Projeto | O que faz | Stack |
|---|---|---|
| [Pipeline ETL com Airflow](workflow_automate_pipeline_airflow) | Coleta agendada do clima de 10 cidades brasileiras pela API do OpenWeatherMap, com retentativas, transformação em Python e carga em banco. | Airflow, Docker, SQLite |
| [Data warehouse de e-commerce](cases_studies_business_analytics_machine_learning/ecommerce_analytics_model) | Modelo estrela com uma tabela fato e quatro dimensões, carregado por funções PL/pgSQL com dados simulados. | PostgreSQL, PL/pgSQL, Docker |
| [Relatórios sobre o data warehouse](cases_studies_business_analytics_machine_learning/extracting_reports_data_warehouse) | Consultas analíticas, view materializada e auditoria de alterações por trigger. | PostgreSQL, SQL |
| [Análise geoespacial](geospatial_duckdb_analytics) | SQL espacial sobre 6,4 milhões de edifícios do Ceará e 3,1 milhões do Uruguai, lidos de GeoParquet no S3. | DuckDB, GeoPandas |

## Análise e Machine Learning

| Projeto | O que faz |
|---|---|
| [Manutenção preditiva](predictive_maintenance_ml_template) | Prevê a necessidade de manutenção em máquinas a partir de 178 sensores IoT. |
| [Segmentação RFM](rfm_customer_segmentation) | Segmenta clientes de um e-commerce brasileiro, com dashboard interativo. |
| [Análise de sentimento](sentiment_analysis_template) | Classifica avaliações de usuários com NLP e Naive Bayes. |
| [Teste A/B geoespacial](geo_marketing_ab_test) | Compara a conversão de dois grupos com testes estatísticos. |
| [Expectativa de vida](socioeconomic_life_expectancy_statistical_modeling) | Modela a relação entre indicadores socioeconômicos e expectativa de vida. |
| [Codificação de variáveis categóricas](categorical_encoding_comparative_study) | Compara técnicas de encoding e o efeito delas nos modelos. |

## Fundamentos

[Distribuição normal](business_analytics_normal_distribution) · [PCA](pca_eigenvalues_eigenvectors) · [Espaço vetorial](py_vector_space) · [Matrizes em deep learning](deep-learning-matrices) · [Exercícios de estatística](mathematical_exercises_statistics)

---

## Como executar

```bash
git clone https://github.com/davilimaoliveira7/data_science_projects.git
cd data_science_projects/<projeto>
```

O README de cada projeto traz os pré-requisitos e os passos. A maioria dos notebooks tem um `requirements.txt` próprio; o pipeline e o data warehouse sobem com Docker Compose.

---

Veja também: [projetos de backend em Python](https://github.com/davilimaoliveira7/python-projects) · [portfólio](https://davioliveira.tech) · [LinkedIn](https://www.linkedin.com/in/davilimaoliveira7)
