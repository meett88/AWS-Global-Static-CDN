# Global Static Content Delivery Network 

## 📌 Objective
To deploy a secure, low-latency static portfolio website using a global Content Delivery Network (CDN) while strictly restricting direct public access to the underlying storage bucket.

## ⚙️ Technology Stack
* **Storage:** Amazon S3
* **Content Delivery:** Amazon CloudFront
* **Security:** Origin Access Control (OAC), S3 Bucket Policies

## 🏗️ Architecture & Implementation
1. **S3 Static Hosting:** Provisioned a private Amazon S3 bucket to host HTML/CSS assets. Ensured "Block all public access" remained enabled.
2. **CloudFront CDN Deployment:** Created a CloudFront web distribution to cache content at edge locations globally, reducing latency for end users.
3. **Origin Access Control (OAC):** Implemented OAC as a modern, secure alternative to OAI. Configured the CloudFront distribution to authenticate requests to the S3 bucket.
4. **Enforcing Least Privilege:** Applied a strict S3 Bucket Policy that denies all `s3:GetObject` requests unless they originate directly from the specific CloudFront distribution ARN.

## 📸 Proof of Concept

### 1. Granular S3 Bucket Policy (OAC Enforced)
<img width="1531" height="742" alt="2 1" src="https://github.com/user-attachments/assets/d2e647a4-97d1-4ec9-88eb-071d5ad7fc58" />


### 2. Live Global Deployment via CloudFront
*The static asset is successfully served over HTTPS via the CloudFront edge location, while direct S3 access remains entirely blocked.*
<img width="1920" height="979" alt="2 2" src="https://github.com/user-attachments/assets/491f6ea1-a25b-4a72-bbe2-2ba43b087501" />

