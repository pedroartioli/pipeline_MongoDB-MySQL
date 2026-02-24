# Data Pipeline: E-Commerce ETL (MongoDB to MySQL)

This project demonstrates a complete End-to-End ETL (Extract, Transform, Load) pipeline built with Python. It automates the process of ingesting raw JSON-like data from a NoSQL source, applying business logic and data cleaning, and loading it into a structured SQL environment for BI analysis.

🚀 Project Architecture
The pipeline is divided into three distinct stages to ensure modularity and scalability:

Extract: Ingesting raw data from an API and storing it in a MongoDB Atlas (NoSQL) cluster.

Transform: Processing the raw documents using Pandas, handling date formatting, renaming coordinates, and filtering specific business categories.

Load: Structuring the final schema and inserting the cleaned data into a MySQL (Relational) database.

🛠️ Tech Stack
Language: Python 3.x

Source DB: MongoDB Atlas (NoSQL)

Target DB: MySQL (Relational)

Libraries: pymongo, pandas, mysql-connector-python, requests

📂 Pipeline Overview
Phase 1: Extraction (Extract.ipynb)
Established a secure connection to MongoDB Atlas.

Consumed raw product data from a REST API.

Persistent storage of over 9,000+ records into a collection named produtos.

Key Skill: Handling NoSQL document insertion and API integration.

Phase 2: Transformation (Transform.ipynb)
Queried the MongoDB collection and converted the cursor into a Pandas DataFrame.

Data Cleaning: Renamed geographical fields (lat to Latitude, lon to Longitude) for better readability.

Business Logic: Applied a filter to extract only the "Books" category as per stakeholder requirements.

Standardization: Converted date strings into ISO format (YYYY-MM-DD).

Key Skill: Data wrangling and applying schema-on-read logic.

Phase 3: Loading (Load.ipynb)
Designed a relational schema in MySQL with specific constraints (Data types, Nullability).

Batch-inserted the transformed CSV data into the tb_livros table.

Performed data validation queries to ensure integrity between source and destination.

Key Skill: Database modeling and SQL integration with Python.
