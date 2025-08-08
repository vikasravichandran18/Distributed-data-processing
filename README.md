# Distributed-data-processing

*COMPANY:CODTECH IT SOLUTIONS*

*NAME:VIKAS R*

*INTERN ID:CT06DH742*

*DOMAIN:BIG DATA*

*DURATION:6 WEEKS*

*MENTOR:NEELA SANTHOSH*

📌 Overview
This project demonstrates how to load, clean, and transform the Iris dataset using PySpark. The Iris dataset is one of the most popular datasets in machine learning, containing measurements of flower features (sepal length, sepal width, petal length, petal width) along with their corresponding species labels.

The main goal of this project is to:

Load the built-in Iris dataset from scikit-learn

Clean the data to ensure compatibility with PySpark

Map numeric target values to human-readable species names

Save the cleaned dataset into a CSV file for further analysis

This project is a great starting point for learning PySpark-based data preprocessing and ETL pipelines.

📂 Dataset Description
The Iris dataset consists of 150 samples from three species of iris flowers:

Setosa

Versicolor

Virginica

Each sample contains:

Feature	Description	Unit
Sepal length (cm)	Length of the sepal	cm
Sepal width (cm)	Width of the sepal	cm
Petal length (cm)	Length of the petal	cm
Petal width (cm)	Width of the petal	cm
Species	Flower species name	—

🛠 Technologies Used
Python 3.x

PySpark (for distributed data processing)

Scikit-learn (for loading the dataset)

Pandas (for initial data handling)

📜 Steps Performed
Load Dataset

Imported the built-in Iris dataset from sklearn.datasets.

Convert Data Types

Converted numerical columns (float64 and int64) to native Python float and int.

Map Target Values to Species Names

Used the mapping from the Iris dataset to replace numeric targets (0, 1, 2) with species names (setosa, versicolor, virginica).

Ensure Compatibility with PySpark

Converted all NumPy string types (numpy.str_) to pure Python str to prevent schema inference errors.

Create PySpark DataFrame

Loaded the cleaned Pandas DataFrame into PySpark.

Save as CSV

Wrote the cleaned dataset to CSV format with headers enabled.


