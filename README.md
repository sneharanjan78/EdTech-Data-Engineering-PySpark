# EdTech-Data-Engineering-PySpark
Medium-level EdTech Data Engineering project using Python, PySpark, Spark SQL, Delta Lake and Databricks Free Edition. Implements Bronze, Silver and Gold Medallion Architecture with data quality checks and pipeline logging.
# EdTech Data Engineering Project using PySpark and Databricks

## 1. Project Overview

This project implements a medium-level Data Engineering pipeline for an EdTech platform using Python, PySpark, Spark SQL, Delta Lake and Databricks Free Edition.



The project processes educational data such as students, courses, instructors, enrollments, assessments and student activities.



The main objective is to transform raw educational data into clean, structured and analytics-ready datasets using the Medallion Architecture.

## 2. Technology Stack

- Python
- PySpark
- Spark SQL
- Databricks Free Edition
- Delta Lake
- Git and GitHub

**Cost:** Developed using free development tools. AWS services are not integrated into this version.

## 3. Project Architecture

The project follows the Medallion Architecture:

### Bronze Layer – Raw Data

Stores the original source datasets.



Datasets:

- Students
- Courses
- Instructors
- Enrollments
- Student Activity
- Assessments

### Silver Layer – Cleaned Data

Performs data cleaning and preparation.



Operations:

- Duplicate removal
- NULL handling and filtering
- Data validation
- Column transformations
- Data preparation

### Gold Layer – Business Analytics

Creates analytical datasets for business requirements.



Examples:

- Student performance analysis
- Course performance analysis
- Course enrollment analysis
- Instructor performance
- Student engagement
- Monthly enrollment analysis
- Student completion analysis
- Course category fee analysis

## 4. Pipeline Implementation

The project includes:

1. Bronze data ingestion.
2. Silver data transformations.
3. Gold analytical transformations.
4. Automated batch processing into separate `_auto` tables.
5. Pipeline execution logging.
6. Table-level row-count validation.
7. Delta Lake MERGE demonstration.
8. Incremental loading demonstration.

## 5. Data Quality Checks

The project includes checks for:

- Duplicate student IDs
- Missing student IDs
- Duplicate enrollment IDs
- Invalid assessment scores
- Pipeline execution status
- Table row counts

## 6. PySpark Concepts Practised

- DataFrame operations
- Filtering and selecting
- Joins
- GroupBy and aggregations
- Window functions
- Union and distinct
- NULL handling
- Date and string functions
- Broadcast joins
- Partitioning
- Caching and unpersisting
- Spark SQL
- Delta Lake MERGE

## 7. Project Structure
```
EdTech-Data-Engineering/
│
├── notebooks/
│   └── 01_Bronze_Ingestion
│
├── datasets/
│   ├── students.csv
│   ├── courses.csv
│   ├── instructors.csv
│   ├── enrollments.csv
│   ├── student_activity.csv
│   └── assessments.csv
│
├── README.md
└── screenshots/
```

*Adjust the folder and file names to match your actual GitHub repository.*

## 8. Tools and Environment

- Databricks Free Edition
- Serverless compute
- Python notebooks
- Delta tables
- Workspace catalog: `workspace`
- Schema: `edtech`

## 9. Learning Outcomes

Through this project, I practised:

- Building a Medallion Architecture pipeline.
- Transforming datasets using PySpark.
- Working with Delta Lake tables.
- Performing analytical aggregations.
- Implementing incremental loading concepts.
- Logging pipeline execution results.
- Validating data quality.

## 10. Future Improvements

- Add robust exception handling and retry mechanisms.
- Implement scheduled pipeline execution.
- Improve incremental processing using Delta Lake MERGE.
- Extend the project with cloud data engineering services.

## 11. Project Status

Core Bronze, Silver and Gold processing has been implemented. A separate automated batch pipeline and execution logging have also been tested.



This is a learning and portfolio project developed using free tools.
