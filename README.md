# PySpark-Car-Power-Analysis
PySpark data transformation project demonstrating schema definition, column renaming, constant column creation, and derived column calculations using Apache Spark

## Overview
This project demonstrates a simple data transformation workflow using PySpark.  
The goal is to transform raw car data according to the given metadata and requirements.

## Problem Statement
As a data engineer, the task is to transform the provided car dataset and apply the following changes:

1. Fix the misspelled column name `carr` → `car`
2. Add a new column `AvgWeight` with a constant value of `200`
3. Create a new column `kilowatt_power` which is calculated as:

## Input Data

| carr | horsepower | weight | origin |
|-----|-----|-----|-----|
| Ford Torino | 140 | 3449 | US |
| Chevrolet Monte Carlo | 150 | 3761 | US |
| BMW 2002 | 113 | 2234 | Europe |

## Metadata (Schema)

- carr : String
- horsepower : Integer
- weight : Integer
- origin : String

## Transformations Performed

### 1. Create DataFrame with Schema
Define the schema and load the data into a Spark DataFrame.

### 2. Rename Column

### 3. Add Constant Column

### 4. Create Derived Columna: New column created from existing column(s) using a calculation or rule i.e. kilowatt_power = horsepower * 1000

## Final Output

| car | horsepower | weight | origin | AvgWeight | kilowatt_power |
|-----|------------|--------|--------|-----------|---------------|
| Ford Torino | 140 | 3449 | US | 200 | 140000 |
| Chevrolet Monte Carlo | 150 | 3761 | US | 200 | 150000 |
| BMW 2002 | 113 | 2234 | Europe | 200 | 113000 |

## Technologies Used

- Python
- PySpark
- Apache Spark
- GitHub

## How to Run
spark-submit Car.py
