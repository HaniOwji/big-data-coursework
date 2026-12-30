# Big Data Analytics with PySpark – Retail Transactions

University coursework for a Big Data module. The project analyses **1,000,000 retail transactions** with Apache Spark, from loading and cleaning the data through Spark SQL analysis and charts to a Spark ML classification model.

## What the notebook does
1. **Spark setup**: a local `SparkSession` started with `findspark`.
2. **Loading and data quality**: reads the CSV with an inferred schema, counts nulls per column and checks summary statistics. The data had no missing values.
3. **Feature engineering**: adds a discount flag (Yes/No → 1/0) and the average price per item.
4. **Spark SQL analysis**:
   - revenue by store type;
   - transactions by payment method;
   - average price per item by customer category;
   - top 10 cities by number of transactions.
5. **Visualisation**: revenue by payment method, revenue by customer category and payment method, and top cities (Matplotlib).
6. **Machine learning (Spark ML)**: a pipeline of `StringIndexer`, `OneHotEncoder` and `VectorAssembler`, then logistic regression to predict the customer category, with an 80/20 split, accuracy, F1 and a confusion matrix.

## Key findings
- Revenue is almost identical across the 5 store types (about 8.7 M each), and transactions are split evenly across the 4 payment methods (about 250,000 each).
- The classifier reached **12.5% accuracy over 8 customer categories, which is the same as random guessing (1/8)**. This is a real result, not a bug: payment method, basket size and spend carry no signal about the customer category. Together with the very even distributions above, it suggests the dataset is synthetic and uniformly generated. It shows why a model should always be checked against a random baseline.

## How to run
The notebook was run in the Docker environment from [docker-compose-templates](https://github.com/HaniOwji/docker-compose-templates), which provides JupyterLab, Spark and Kafka.
1. Start that environment.
2. Put `Retail_Transactions_Dataset.csv` in its `workspace/` folder. The notebook reads `/home/jovyan/work/Retail_Transactions_Dataset.csv`.
3. Open `big-data-coursework.ipynb` and run all cells.

The dataset is not included in this repository.

## Tech
PySpark (SQL, DataFrame API, MLlib) · Matplotlib · scikit-learn (confusion matrix) · Docker

## License
MIT
