# 🧾 AWS Core Services Assignment – ITCS 6190  
**Name:** Sai Harsha Vunnava
**Student ID:** 801418991

---

## 🧠 Objective  
The goal of this project was to design and implement an end-to-end AWS data pipeline using **Amazon S3**, **AWS Lambda**, **AWS Glue**, **Amazon Athena**, and **EC2**, to automate ETL (Extract-Transform-Load) processing and visualize Athena query results through a webpage hosted on an EC2 instance.

---

## ⚙️ Workflow Overview  
| AWS Service | Description |
|--------------|--------------|
| **Amazon S3** | Stores raw, processed, and enriched datasets. |
| **AWS Lambda** | Automatically processes new uploads in the `raw/` folder. |
| **AWS Glue Crawler** | Catalogs processed data for Athena queries. |
| **Amazon Athena** | Executes SQL queries on Glue-cataloged data. |
| **Amazon EC2 (Flask)** | Hosts the interactive web dashboard for query results. |

---

## 🪣 1️⃣ Amazon S3 Bucket Structure  
**Bucket Name:** `sai-6190-data` 
```
sai-6190-data/
├── raw/ ← Upload Orders.csv here (Triggers Lambda)
├── processed/ ← Lambda outputs filtered data
└── enriched/ ← Athena saves query results here
```
<img width="1140" height="375" alt="image" src="https://github.com/user-attachments/assets/71148e58-75b1-449d-99ed-c5cecfe8d4f6" />


---

## 🔐 2️⃣ IAM Roles and Permissions  
| Role Name | Attached Policies | Purpose |
|------------|------------------|----------|
| **Lambda-S3-Processing-Role** | `AmazonS3FullAccess`, `AWSLambdaBasicExecutionRole` | Allows Lambda to read/write S3 and log to CloudWatch. |
| **Glue-S3-Crawler-Role** | `AmazonS3FullAccess`, `AWSGlueServiceRole`, `AWSGlueConsoleFullAccess` | Lets Glue Crawler read S3 and update the Data Catalog. |
| **EC2-Athena-Dashboard-Role** | `AmazonAthenaFullAccess`, `AmazonS3FullAccess` | Enables EC2 Flask app to query Athena and access S3. |

<img width="666" height="510" alt="image" src="https://github.com/user-attachments/assets/c254a8d4-cbd9-4ecc-86e2-8f653198ab68" />

---

## ⚡ 3️⃣ AWS Lambda Function – `FilterAndProcessOrders`  
**Runtime:** Python 3.9  
**Trigger:** S3 object-created event in `raw/`  
**Execution Role:** `Lambda-S3-Processing-Role` 
<img width="680" height="317" alt="image" src="https://github.com/user-attachments/assets/01e573cc-49e0-4856-beca-c72f15f2ace7" />


**Function Summary:**  
- Reads uploaded `Orders.csv`  
- Cleans and filters invalid rows  
- Saves processed output to `processed/`

---
## 🔔 4️⃣ S3 Trigger Configuration  

| Event | Source Folder | Target Function |
|--------|---------------|-----------------|
| Object Created (All) | `raw/` | `FilterAndProcessOrders` |

After upload → Lambda processes file → output saved to `processed/`.
<img width="671" height="406" alt="image" src="https://github.com/user-attachments/assets/f6ca7fb5-91a8-49db-8799-e6e50653aab5" />


---

## 🧮 5️⃣ Processed File Verification  
Once `Orders.csv` is uploaded, you’ll find the processed output in `processed/`.  

| orderid | customer | amount | status | orderdate |
|----------|-----------|---------|---------|------------|
| 101 | Alice | 250 | Shipped | 2025-01-20 |

<img width="680" height="492" alt="image" src="https://github.com/user-attachments/assets/e07e971c-db38-45e4-a922-bcc6c069493c" />


---

## 🕸️ 6️⃣ AWS Glue Crawler  
**Crawler Name:** `orders_processed_crawler`  
**Database:** `orders_db`  
**Table:** `processed`  

The crawler scans the S3 `processed/` folder and creates a Glue Data Catalog table for Athena queries.
<img width="655" height="535" alt="image" src="https://github.com/user-attachments/assets/78ec8132-fb47-43f8-8cd6-37a473bce8db" />

---

## 🔍 7️⃣ Amazon Athena Queries  
**Database:** `orders_db`  
**Table:** `processed`

### 🧩 Query 1 – Total Sales by Customer  
```sql
SELECT customer, SUM(amount) AS total_sales
FROM processed
GROUP BY customer
ORDER BY total_sales DESC;
```
<img width="1028" height="352" alt="image" src="https://github.com/user-attachments/assets/9bafefd1-e83c-4942-9d9e-d3ab75650fbf" />

### Query 2 – Monthly Order Volume and Revenue
```sql
SELECT date_format(orderdate, '%Y-%m') AS month,
       COUNT(orderid) AS total_orders,
       SUM(amount) AS total_revenue
FROM processed
GROUP BY month
ORDER BY month;
```
<img width="1030" height="323" alt="image" src="https://github.com/user-attachments/assets/264fe9d8-cd56-4ece-a09f-1ceaeb601fa7" />

### Query 3 – Order Status Summary
```sql
SELECT status, COUNT(*) AS total_orders
FROM processed
GROUP BY status;
```
<img width="1032" height="307" alt="image" src="https://github.com/user-attachments/assets/5803b42a-48f1-46f6-9f17-d642eb01138d" />

### Query 4 – Average Order Value (AOV)
```sql
SELECT customer, AVG(amount) AS avg_order_value
FROM processed
GROUP BY customer;
```
<img width="1036" height="355" alt="image" src="https://github.com/user-attachments/assets/db662a2a-58a7-424a-b88f-e92ba66387b2" />

### Query 5 – Top 10 Largest Orders (Feb 2025)
```sql
SELECT orderid, customer, amount
FROM processed
WHERE date_format(orderdate, '%Y-%m') = '2025-02'
ORDER BY amount DESC
LIMIT 10;
```
<img width="1030" height="494" alt="image" src="https://github.com/user-attachments/assets/4bec0dae-c250-45df-a655-0f8cff18646e" />

### Athena Results Saved to S3
All query outputs are exported automatically to the enriched/ folder:
```
s3://sai-6190-data/enriched/
```
<img width="1339" height="560" alt="image" src="https://github.com/user-attachments/assets/218bb0e4-116c-4080-9908-ebc3e6ea045b" />

## 💻 9️⃣ EC2 Flask Web Application  

**Instance Type:** `t2.micro`  
**AMI:** Amazon Linux 2023  
**IAM Role:** `EC2-Athena-Dashboard-Role`  

---
<img width="1086" height="478" alt="image" src="https://github.com/user-attachments/assets/4bbe41ab-6637-4cfb-9c1f-5ad09f76a6ed" />


### 🔐 SSH Connection  
Connect to your EC2 instance using your key pair:  

```bash
ssh -i "ec2-athena-key.pem" ec2-user@18.217.92.216
```

## 🧩 Environment Setup  

Once connected to your **EC2 instance**, follow these steps to set up the Python environment and install necessary dependencies:  

```bash
sudo yum install python3-pip -y
pip3 install flask boto3
```
## Create and Run Flask Application
Now create your Flask application file, paste your code, and run it in the background:
```bash
nano app.py   # Paste your Flask dashboard code here
nohup python3 app.py > flask.log 2>&1 &
```
✅ nohup ensures the Flask app continues running even after you close the SSH session.
You can verify it’s running using:
```bash
ps aux | grep app.py
```
<img width="1344" height="526" alt="image" src="https://github.com/user-attachments/assets/4c410dce-30ce-4a77-85fa-ba11eb69c445" />

### 🧭 Dashboard Features
<img width="940" height="273" alt="image" src="https://github.com/user-attachments/assets/8a32a975-fcda-4d30-8d7b-20ce5e8e4afd" />
<img width="940" height="329" alt="image" src="https://github.com/user-attachments/assets/b668e963-b196-41e2-9349-cfd931841e92" />
<img width="940" height="225" alt="image" src="https://github.com/user-attachments/assets/1cedfcd0-b06a-4599-8f0a-7207b0344171" />
<img width="940" height="368" alt="image" src="https://github.com/user-attachments/assets/3bc2b7a0-1370-4c45-b00d-00291aac0e8a" />

📊 Displays Athena Query Results dynamically as formatted HTML tables

🔄 Fetches data directly from the orders_db.processed table in Amazon Athena

☁️ Hosted entirely on Amazon EC2 using Flask and Boto3 integration

🔐 Secure, server-based execution — no manual query running required














