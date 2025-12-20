
# Full Stack Web Application on AWS

This repository contains a **full-stack web application** deployed using **AWS cloud services**.
The project demonstrates how to build a **scalable, cost-effective, and serverless backend architecture**
while hosting the frontend on a virtual server.

---

## 📌 Project Overview

The application allows users to **store and retrieve student data** through a web interface.
It follows a modern cloud-native approach using AWS-managed services.

### Key Features
- Frontend hosted on EC2
- Backend powered by AWS Lambda
- REST APIs exposed using API Gateway
- Data stored in DynamoDB
- Fully serverless backend logic
- Scalable and highly available architecture

---

## 🏗️ Architecture

### Components

**EC2 (Frontend)**
- Hosts HTML, CSS, and JavaScript files
- Runs an Nginx web server
- Publicly accessible via EC2 public IP/DNS

**AWS Lambda (Backend)**
- Handles application logic
- Written in Python
- Supports:
  - GET requests → Fetch student data
  - POST requests → Insert student data

**API Gateway**
- Exposes REST API endpoints
- Connects frontend with Lambda functions
- Handles request routing and CORS

**DynamoDB**
- NoSQL database
- Stores student records
- High performance and fully managed

---

## 🔄 Application Workflow

1. User accesses the web application via EC2 public URL
2. Frontend sends HTTP requests to API Gateway
3. API Gateway invokes the appropriate Lambda function
4. Lambda interacts with DynamoDB
5. Response flows back to frontend through API Gateway

---

## ⚙️ Setup Instructions

### 1️⃣ Create DynamoDB Table
- Table name: studentdata
- Partition key: studentid
- Sort key: Optional

### 2️⃣ Create Lambda Functions
- Runtime: Python 3.9
- insertstudent → Insert data into DynamoDB
- getstudent → Retrieve all student data

### 3️⃣ Create API Gateway
- Create REST API
- GET /items → getstudent Lambda
- POST /items → insertstudent Lambda
- Enable CORS
- Deploy and copy Invoke URL

### 4️⃣ Launch EC2 Instance
- OS: Ubuntu
- Allow inbound ports 80 and 443

Install Nginx:
  ```
  sudo apt update
  sudo apt install nginx -y
  sudo systemctl start nginx
  ```
Deploy frontend files to:
```
/var/www/html
```
Update scripts.js with API Gateway Invoke URL.

---

## 🖥️ Frontend

### index.html
- Student form
- Save and View buttons
- Data displayed in table

### scripts.js
- AJAX POST and GET requests
- Connects frontend to API Gateway

---

## 🧠 Backend

### insertdata.py
- Inserts student records into DynamoDB

### getdata.py
- Fetches all student records from DynamoDB

---

## 🛠️ Technologies Used

- HTML, CSS, JavaScript
- Python 3.9
- AWS EC2
- AWS Lambda
- API Gateway
- DynamoDB
- Nginx

---

## 🏁 Conclusion

This project demonstrates a modern AWS full-stack architecture combining EC2 and serverless services.
It offers scalability, low operational overhead, and cost efficiency.

---

THANK YOU
