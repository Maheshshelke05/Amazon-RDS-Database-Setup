# 🚀 Amazon RDS Database Setup and Management using AWS Console

This project demonstrates how to **create, configure, connect, and manage an Amazon RDS database** (MySQL engine) using the **AWS Management Console**, **EC2**, and **AWS Systems Manager (SSM)** — step-by-step in a practical, beginner-friendly workflow.

---

## 🎯 Project Overview

This project walks through the **complete lifecycle of an RDS instance**, from setup to deletion.  
You’ll learn how to:
- Create and manage **RDS subnet groups**
- Configure **security groups** for controlled database access
- Connect to your **RDS instance from EC2**
- Create and manage **MySQL tables**
- Safely **delete** the RDS instance

---

## 🧠 Project Purpose

The main goal is to gain **hands-on AWS experience** by integrating multiple services—RDS, EC2, and Systems Manager—to deploy and manage a relational database in a secure and scalable way.

---

## 🛠️ AWS Services Used

| Service | Purpose |
|----------|----------|
| **Amazon RDS** | Host and manage a relational database |
| **Amazon EC2** | Connect and run SQL queries on the RDS instance |
| **AWS Systems Manager (SSM)** | Secure shell access without using SSH keys or public IPs |

---

## 🧩 Skills & Tools You’ll Use

- AWS Management Console  
- Amazon RDS (MySQL)  
- VPC & Security Groups  
- EC2 Instances  
- AWS Systems Manager (Session Manager)  
- MySQL Client Commands  
- Cloud Networking Concepts  

---

## 🪜 Step-by-Step Implementation

### **Step 1: Login to AWS Console**
Login to the [AWS Management Console](https://aws.amazon.com/console/) using your credentials.

---

### **Step 2: Create an RDS Subnet Group**
When launching a DB instance in a VPC, a **DB Subnet Group** is required. It defines which subnets and AZs your RDS instance can use.

1. Navigate to **RDS → Subnet Groups → Create DB Subnet Group**  
2. Fill in details:
   - **Name:** `Demoproject`  
   - **Description:** `rds-project`  
   - **VPC ID:** Select your available VPC  
3. Select **all available AZs** and **subnets**  
4. Click **Create**

✅ You’ve successfully created a DB Subnet Group.

---

### **Step 3: Configure Security Group Rules**
To allow the EC2 instance to communicate with your RDS instance:

1. Go to **VPC → Security Groups → Create Security Group**  
2. Details:
   - **Name:** `rds-demo-sg`
   - **Description:** `Security group for RDS`
3. Add an **Inbound Rule**:
   - **Type:** MySQL/Aurora  
   - **Protocol:** TCP  
   - **Port:** 3306  
   - **Source:** `172.31.0.0/16` (VPC CIDR)
4. Click **Create Security Group**

✅ The RDS instance can now safely accept requests from EC2.

---

### **Step 4: Create the RDS Database**

1. Go to **RDS → Databases → Create Database**  
2. Choose:
   - **Creation method:** Standard Create  
   - **Engine:** MySQL  
   - **Template:** Free Tier  
3. Under **Settings:**
   - **DB Instance Identifier:** `rds-project`
   - **Master Username:** `admin`
   - **Master Password:** `myStrongRDSpwd!`
4. **Instance Configuration:**
   - **Class:** `db.t2.micro`
5. **Storage:**
   - **Allocated:** 20 GiB  
   - Disable **Storage Autoscaling**
6. **Connectivity:**
   - **VPC Security Group:** Select `rds-demo-sg`
   - Remove default VPC SG
7. **Monitoring:** Uncheck **Enhanced Monitoring**
8. **Additional Configurations:**
   - **Initial DB Name:** `rdsdemodb`
   - Disable **Automatic Backups**
   - Disable **Deletion Protection**
9. Click **Create Database**

✅ Your MySQL RDS instance is now being created.

---

### **Step 5: Start a Session via AWS Systems Manager**

To connect securely without SSH keys:

1. Go to **Systems Manager → Session Manager → Start Session**
2. Select your **EC2 instance** (e.g., `web`) as the target
3. Click **Start Session**

✅ You now have a secure browser-based Linux shell session.

---

### **Step 6: Connect to RDS and Create a Table**

1. Switch to the default Linux user:
   ```bash
   sudo -i -u ec2-user
   ```
2. Install the MySQL client:
   ```bash
   sudo yum -y install mysql
   ```
3. Get your **RDS Endpoint** from the RDS dashboard.
4. Connect to the RDS instance:
   ```bash
   mysql -h <your.endpoint> -u admin -p rdsdemodb
   ```
5. Enter the password:  
   `myStrongRDSpwd!`

6. Create a new table:
   ```sql
   CREATE TABLE laboratory (id INT, name VARCHAR(100));
   ```

7. Verify:
   ```sql
   DESC laboratory;
   ```

8. Exit MySQL:
   ```bash
   quit;
   ```

✅ Successfully created and verified the table inside your RDS instance.

---

### **Step 7: Delete the RDS Database**
To avoid charges and clean up resources:

1. Navigate to **RDS → Databases → Select your DB**
2. Go to **Actions → Delete**
3. Uncheck:
   - **Create final snapshot?**
   - Check acknowledgment box
   - Type `delete me`
4. Click **Delete**

✅ Your RDS instance will now be deleted.

---

## 💡 Key Learnings

- How to create and configure Amazon RDS securely inside a VPC  
- How to connect to RDS without using SSH keys (via SSM Session Manager)  
- How to manage MySQL tables in a cloud-hosted database  
- End-to-end AWS networking and access management workflow  

---

## 🧾 Summary

| Component | Description |
|------------|--------------|
| **Database Engine** | MySQL (Free Tier) |
| **Instance Type** | db.t2.micro |
| **Storage** | 20 GiB |
| **Access Method** | AWS Systems Manager Session Manager |
| **Security** | VPC + Custom Security Group |
| **Connection Tool** | MySQL CLI |

---

## 🌐 Connect With Me
If you like this project, check out my **GitHub** for more DevOps & Cloud projects, or follow my upcoming blogs on **Medium** for detailed tutorials.

**GitHub:** [@MaheshShelke](https://github.com/Maheshshelke05)  
**LinkedIn:** [Mahesh Shelke](https://www.linkedin.com/in/mahesh-shelke-7497a7315/)  
**Medium Blog:** *Coming Soon!*

---

> ✨ *"Learn by Building — Every Click Teaches You Cloud."* ☁️  
> #AWS #DevOps #CloudProject #RDS #MySQL #EC2 #SystemManager
