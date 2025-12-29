# EC2–S3 File Backup and Restore Workflow

## 📌 Project Overview

This project demonstrates how to separate **compute** and **storage** in a cloud environment using AWS.  
An EC2 instance is used to create and process files, while Amazon S3 is used as persistent storage to ensure data durability beyond the lifecycle of the server.

The project simulates a real-world DevOps scenario where files are backed up to cloud storage and restored when needed.

---

## 🎯 Objectives

- Understand the role of Amazon S3 as persistent storage
- Demonstrate secure file transfer between local machine and EC2
- Prove that EC2 instance storage is temporary
- Practice real-world DevOps file backup and recovery workflows

---

## 🧰 Tools & Services Used

- AWS EC2 (Red Hat Linux)
- Amazon S3
- SSH & SCP
- PuTTY / PuTTYgen (Windows)
- AWS Management Console

---

## 🏗️ Architecture

Local Machine (Windows)
|
| SCP (SSH)
v
EC2 Instance (Red Hat Linux)
|
| Upload / Download
v
Amazon S3 Bucket


---

## 🛠️ Implementation Steps

### 1. EC2 Setup
- Launched a Red Hat EC2 instance
- Connected using SSH with key-based authentication
- Verified Linux access and permissions

---

### 2. File Creation on EC2
- Created a test file on the EC2 instance to simulate application data
- Verified file existence using Linux commands

---

### 3. Upload File to S3
- Created an S3 bucket in the same AWS region as EC2
- Uploaded the file to the S3 bucket using the AWS Console
- Confirmed the file was stored successfully

---

### 4. Simulate Data Loss
- Deleted the file from the EC2 instance
- Verified the file no longer existed locally
- Simulated accidental deletion or server failure

---

### 5. Restore File from S3
- Downloaded the file from S3 to the local machine
- Converted PuTTY `.ppk` key to OpenSSH `.pem` format
- Uploaded the file back to EC2 using SCP
- Verified file integrity and contents on EC2

---

## 🔐 Security Practices

- Used SSH key-based authentication (no passwords)
- Kept S3 bucket private
- Used SCP for secure file transfer
- Followed basic least-access principles

---

## ✅ Results

- Successfully backed up files from EC2 to S3
- Restored deleted files without data loss
- Demonstrated separation of compute and storage
- Completed secure file transfers using proper key management

---

## 🧠 Key Learnings

- EC2 instance storage should not be used for long-term data
- Amazon S3 provides durable and scalable object storage
- DevOps workflows separate application runtime and data storage
- Understanding `.ppk` vs `.pem` key formats is critical
- SCP is a reliable method for secure file transfer

---

## 📄 Resume Description

> Implemented an EC2–S3 file backup and restore workflow to demonstrate separation of compute and storage in AWS. Used secure SSH/SCP access with key-based authentication to transfer files between local systems, EC2 instances, and Amazon S3, ensuring data durability and recovery.

---

## 🚀 Future Enhancements

- Automate uploads using AWS CLI
- Use IAM roles instead of manual access
- Store application logs or build artifacts in S3
- Integrate S3 with CI/CD pipelines
- Manage infrastructure using Terraform

