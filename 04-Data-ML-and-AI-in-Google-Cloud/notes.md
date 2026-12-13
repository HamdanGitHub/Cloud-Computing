# Data, ML, and AI in Google Cloud – Notes

## 1. Big Data Fundamentals

Big Data refers to extremely large and complex datasets that require specialised technologies to store, process and analyse.

Common characteristics:

- **Volume:** Amount of data.
- **Velocity:** Speed at which data is generated.
- **Variety:** Different types and formats of data.

Cloud computing provides scalable resources for processing large datasets.

## 2. Dataproc

Dataproc is a managed Google Cloud service for running open-source data processing tools.

It supports technologies such as:

- Apache Spark
- Apache Hadoop
- Apache Hive
- Apache Pig
- MapReduce

Benefits:

- Managed clusters.
- Scalable data processing.
- Integration with other Google Cloud services.
- Reduced infrastructure management.

## 3. Apache Spark

Apache Spark is a distributed data processing engine used to process large datasets.

Common uses:

- Data transformation.
- Data analysis.
- Batch processing.
- Machine learning workloads.

## 4. BigQuery

BigQuery is a fully managed, serverless data warehouse used for storing and analysing large datasets.

Features:

- SQL-based queries.
- Large-scale data analytics.
- Scalable storage and processing.
- Integration with machine learning.

Example SQL:

```sql
-- Select all records
SELECT *
FROM `project.dataset.table`;

-- Count the number of records
SELECT COUNT(*)
FROM `project.dataset.table`;

-- Group records by category
SELECT category, COUNT(*) AS total
FROM `project.dataset.table`
GROUP BY category;
```

## 5. Machine Learning Fundamentals

Machine Learning allows computers to learn patterns from data and make predictions or decisions.

Main types:

- **Supervised Learning:** Learns from labelled data.
- **Unsupervised Learning:** Finds patterns in unlabelled data.
- **Reinforcement Learning:** Learns through rewards and penalties.

Common applications:

- Classification.
- Regression.
- Clustering.
- Recommendation systems.
- Anomaly detection.

## 6. Vertex AI

Vertex AI is a Google Cloud platform for developing, training, deploying and managing machine learning models.

Main uses:

- Model training.
- Model deployment.
- Model evaluation.
- Machine learning pipelines.
- Generative AI development.

## 7. AutoML

AutoML helps users build machine learning models with less manual model development.

It simplifies parts of the model development process and makes machine learning more accessible.

## 8. Pre-trained Machine Learning APIs

Google Cloud provides pre-trained APIs that allow developers to use AI capabilities without building models from scratch.

Examples:

| API | Purpose |
|---|---|
| Cloud Natural Language API | Analyses text and language |
| Speech-to-Text API | Converts speech into text |
| Video Intelligence API | Analyses video content |

## 9. Important Concepts

- Big Data is used to handle large and complex datasets.
- Dataproc supports managed data processing.
- Apache Spark processes data across distributed systems.
- BigQuery provides large-scale data analytics.
- Vertex AI supports machine learning development.
- AutoML simplifies model development.
- Pre-trained APIs provide ready-to-use AI capabilities.

## Key Takeaways

Google Cloud provides different services throughout the data and machine learning lifecycle, from storing and processing data to building, training and deploying machine learning models.

