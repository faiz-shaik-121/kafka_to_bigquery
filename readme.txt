Real Time Sales Analytics Pipeline
Kafka to BigQuery to Looker Studio

Project Overview

This project demonstrates a real time data analytics pipeline that simulates live sales transactions, streams them through Apache Kafka, stores them in Google BigQuery, and visualizes them in Looker Studio.

The goal of this project is to show how real world companies build live dashboards from streaming data.

Pipeline Architecture

Python Sales Generator
        ↓
Apache Kafka (Docker)
        ↓
BigQuery (Cloud Data Warehouse)
        ↓
Looker Studio (Live Dashboard)

Technology Stack

Python – Generates live sales data  
Apache Kafka – Handles real time streaming  
Docker – Runs Kafka and Zookeeper  
Google BigQuery – Stores and processes data  
Looker Studio – Builds real time dashboards  
VS Code – Development environment  

Data Flow

1. Python continuously generates sales orders
2. Each order is sent to Kafka topic
3. Kafka consumer reads the data
4. Data is written into a CSV buffer
5. Data is batch loaded into BigQuery
6. Looker Studio reads BigQuery table live
7. Dashboard updates automatically

Kafka Setup

Start Zookeeper
docker run -d --name zookeeper -p 2181:2181 confluentinc/cp-zookeeper

Start Kafka
docker run -d --name kafka -p 9092:9092 \
-e KAFKA_ZOOKEEPER_CONNECT=host.docker.internal:2181 \
-e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
confluentinc/cp-kafka

Create Topic
docker exec -it kafka kafka-topics --create \
--topic sales_topic \
--bootstrap-server localhost:9092 \
--partitions 1 --replication-factor 1

Python Sales Generator

The script generates random sales data every 2 seconds and sends it to Kafka.

Fields
order_id  
product  
category  
quantity  
price  
order_time  

Kafka to BigQuery Consumer

Because BigQuery free tier does not allow streaming inserts, the data is first written to a CSV file and then uploaded in batches to BigQuery.

Flow  
Kafka → buffer.csv → BigQuery load job

BigQuery Table

Dataset: sales_streaming  
Table: sales_data  

Columns  
order_id  
product  
category  
quantity  
price  
order_time  

Looker Studio Dashboard

The dashboard is connected directly to the BigQuery table and updates automatically when new data arrives.

Dashboard Metrics and Formulas

Revenue  
Formula  
price * quantity  

Total Revenue  
SUM(Revenue)  

Total Orders  
COUNT(order_id)  

Total Quantity Sold  
SUM(quantity)  

Average Order Value  
SUM(Revenue) / COUNT(order_id)  

Category Revenue Share  
Dimension: category  
Metric: SUM(Revenue)  

Product Performance  
Dimension: product  
Metric: SUM(quantity)  

Revenue Over Time  
Dimension: order_time  
Metric: SUM(Revenue)  

These calculations allow the dashboard to show business insights such as best selling products, revenue distribution, and live sales trends.

How to Run

1. Start Kafka and Zookeeper using Docker  
2. Run the Python sales generator  
3. Run the Kafka consumer to BigQuery  
4. Open Looker Studio dashboard  

How to Stop Everything

Stop Python  
CTRL + C  

Stop Kafka and Zookeeper  
docker stop kafka zookeeper  

Optional remove containers  
docker rm kafka zookeeper  

Project Outcome

This project demonstrates how real companies build real time analytics systems using Kafka, cloud data warehouses, and BI dashboards. It shows skills in data engineering, streaming, cloud platforms, and business intelligence.

