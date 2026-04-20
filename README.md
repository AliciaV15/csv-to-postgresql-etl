# CSV to PostgreSQL ETL Pipeline

This project demonstrates a simple ETL (Extract, Transform, Load) pipeline using Python. It reads data from a CSV file and stores it into a PostgreSQL database using Pandas and SQLAlchemy.

## 🚀 Features

- Read data from a CSV file
- Connect to a PostgreSQL database
- Insert data into a database table
- Query data from PostgreSQL

## 🛠️ Technologies Used

- Python
- Pandas
- SQLAlchemy
- PostgreSQL
- psycopg2

## ⚙️ Setup

1. Install dependencies:

      `pip install pandas sqlalchemy psycopg2`

2. Make sure PostgreSQL is running.
   
3. Create a database:
   
    `CREATE DATABASE sampledb;`
  
4. Update connection string in the notebook:
   
    `postgresql+psycopg2://username:password@localhost:5432/sampledb`
