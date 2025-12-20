Full Stack Web Application on AWS

  This repository contains a full-stack web application deployed using AWS cloud services.
The project demonstrates how to build a scalable, cost-effective, and serverless backend architecture while hosting the frontend on a virtual server.

FULL STACK WEB

📌 Project Overview

  The application allows users to store and retrieve student data through a web interface.
It follows a modern cloud-native approach using AWS-managed services.

##Key Features

Frontend hosted on EC2

Backend powered by AWS Lambda

REST APIs exposed using API Gateway

Data stored in DynamoDB

Fully serverless backend logic

Scalable and highly available architecture

🏗️ Architecture  Components

EC2 (Frontend)

  Hosts HTML, CSS, and JavaScript files

  Runs an Nginx web server

  Publicly accessible via EC2 public IP/DNS

AWS Lambda (Backend)

  Handles application logic

  Written in Python

Supports:

    GET requests → Fetch student data

    POST requests → Insert student data

API Gateway

  Exposes REST API endpoints

  Connects frontend with Lambda functions

  Handles request routing and CORS

DynamoDB

  NoSQL database

  Stores student records

  High performance and fully managed

🔄 Application Workflow

  1. User accesses the web application via EC2 public URL

  2. Frontend sends HTTP requests to API Gateway

  3. API Gateway invokes the appropriate Lambda function

  4. Lambda interacts with DynamoDB

  5. Response flows back to frontend through API Gateway

⚙️ Setup Instructions

1️⃣ Create DynamoDB Table

  Table name: studentdata (example)
  
  Partition key: studentid
  
  Sort key: Optional

2️⃣ Create Lambda Functions (Backend)

  Create two Lambda functions using Python 3.9 runtime:
  
  Insert Data (insertstudent)
  
   Inserts student data into DynamoDB
  
  Get Data (getstudent)
  
   Retrieves all student records from DynamoDB
  
  Deploy the respective Python scripts after updating:
  
   DynamoDB table name
  
   AWS region (if required)

3️⃣ Create API Gateway

  Create a REST API
  
  Add resources and methods:
  
    GET /items → Get Lambda
  
    POST /items → Insert Lambda
  
  Enable CORS

  Deploy API and copy the Invoke URL

4️⃣ Launch EC2 Instance (Frontend)

  OS: Ubuntu
  
  Open inbound ports:
  
  80 (HTTP)
  
  443 (HTTPS)

  Install Nginx
  ```
      sudo apt update
      sudo apt install nginx -y
      sudo systemctl start nginx
  ```
  Deploy Frontend
  
  Copy frontend files to:
  ```
      /var/www/html
  ```

  Paste API Gateway Invoke URL inside scripts.js

🖥️ Frontend Structure
index.html

  Form to input student details
  
  Buttons to save and fetch data
  
  Displays student data in a table

scripts.js

  Handles AJAX requests
  
  Sends POST and GET requests to API Gateway
```
  var API_ENDPOINT = "YOUR_API_GATEWAY_URL";
```
🧠 Backend (Lambda Functions)
insertdata.py

  Inserts student data into DynamoDB
  
  Uses boto3

getdata.py

  Scans DynamoDB table
  
  Returns all student records

🛠️ Technologies Used
Frontend

  HTML
  
  CSS
  
  JavaScript
  
  jQuery

Backend

  Python 3.9
  
  AWS Lambda
  
  API Gateway

Database

  DynamoDB

Infrastructure

  AWS EC2
  
  Nginx
  
  AWS Cloud Services

✅ Output

  Student data can be added via the web UI
  
  All stored students can be viewed instantly
  
  Real-time interaction between frontend and backend

🏁 Conclusion

  This project demonstrates a modern AWS-based full-stack architecture combining both server-based and serverless components.
