# 📌 Project-1  
## 🚀 Production Deployment Using AWS Elastic Beanstalk with Secure RDS Integration

---

## 🎯 Objective  
Deploy an application using AWS Elastic Beanstalk, automatically provision an Amazon RDS database, and securely access it from an EC2 instance within the same VPC.

---

## 🛠 Technologies Used  
- AWS Elastic Beanstalk  
- Amazon RDS (MySQL)  
- Amazon EC2  
- VPC & Security Groups  
- SSH & MySQL Client  

---

## 🏗 Architecture Diagram  

![WhatsApp Image 2026-03-26 at 3 14 06 PM](https://github.com/user-attachments/assets/7d390e8a-4567-4fcc-9a03-b5f621a6c3ec)


---

## 🔑 Key Workflow  

- Deploy app using AWS Elastic Beanstalk  
- Enable automatic RDS creation  
- Keep Beanstalk + RDS in same VPC  
- Configure Security Groups  
- Launch EC2 instance  
- SSH into EC2  
- Install MySQL client  
- Connect to RDS  
- Run SQL queries  

---

## 📋 Prerequisites  

- EC2 instance with SSH access  
- RDS MySQL instance  
- Security Group allowing:  
  - Port 22 (SSH)  
  - Port 3306 (MySQL)  
- RDS endpoint, username, password  

---

## (1) 🗄 RDS Setup via Elastic Beanstalk  

- RDS automatically created during environment setup  
- Same VPC deployment  
- Endpoint & credentials auto-generated  

---

## (2) 💻 EC2 Access to RDS  

- EC2 launched in same VPC  
- SSH connection using key pair  
- MySQL client installed  
- Secure DB connection using endpoint  

---

# ✅ Step-by-Step Setup Guide  

---

## 🔹 STEP 1: Elastic Beanstalk Environment  

<img width="889" height="480" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/078bd59b-acbe-4c4c-9b02-8ecfeba22ea6" />

<img width="888" height="440" alt="Screenshot (93)" src="https://github.com/user-attachments/assets/75197f97-16d2-46c1-bbe5-0c56228c4915" />


---

## 🔹 STEP 2: Application Running  

<img width="923" height="511" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/0d95fb6c-2bd9-4f82-988a-fd4b6f515d1a" />


---

## 🔹 STEP 3: RDS Database Created  

<img width="931" height="477" alt="Screenshot (94)" src="https://github.com/user-attachments/assets/2cc97a11-8592-4ed9-80d8-a6620124fb8e" />


---

## 🔹 STEP 4: RDS Endpoint Details  

<img width="884" height="476" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/c16de80f-e6a0-47be-adc9-4ccd8a8b0ec8" />


---

## 🔹 STEP 5: Security Groups Configuration  

<img width="935" height="461" alt="Screenshot (96)" src="https://github.com/user-attachments/assets/ae5c386b-60f9-4234-bea4-ebde98b892f6" />


---

## 🔹 STEP 6: EC2 Instance Running  

<img width="895" height="447" alt="Screenshot (97)" src="https://github.com/user-attachments/assets/431ebf17-9fc8-43d9-87a2-6d040a689071" />


---
## 🔹 STEP 7: SSH Connection  
```bash
ssh -i key.pem ec2-user@your-ip
```
<img width="927" height="460" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/a5e91cf4-37df-476b-9394-80182d76a181" />

---

## 🔹 STEP 8: Install MySQL Client  
```bash
sudo yum update -y
sudo yum install mysql -y
sudo yum install mariadb105-server -y
mysql --version
```
<img width="931" height="496" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/87fa4336-a94a-41b0-9c0f-4844c9d9ff8b" />
<img width="929" height="446" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/87dede72-d292-456d-b3e4-ba83a9beae4c" />

---

## 🔹 STEP 9: Connect to RDS  
```bash
mysql -h <endpoint> -u <username> -p --ssl
```
<img width="934" height="493" alt="Screenshot (102)" src="https://github.com/user-attachments/assets/f1257efb-e147-4068-bae0-3650a32edd8d" />

---

## 🔹 STEP 10: Database Query Output  
```sql
CREATE DATABASE Student_db;
SHOW DATABASES;
USE Student_db;

CREATE TABLE user (
  id INT,
  name VARCHAR(10),
  city VARCHAR(10)
);

INSERT INTO user VALUES (1, "uttam", "Sangli");

SELECT * FROM user;
```
<img width="930" height="433" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/45dab252-134d-402c-82b4-9ea9ca954b34" />

---

## 📊 Output  
- RDS instance created automatically  
- Successfully connected EC2 to RDS  
- Database created and data inserted  
- Verified output using SQL queries  

---

## 🧾 Conclusion  
This project demonstrates how AWS Elastic Beanstalk can automatically provision an RDS database and how an EC2 instance can securely connect to it within the same VPC.
