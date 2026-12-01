# 🚀 Host a Static Website on AWS S3 Using Terraform

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-S3-FF9900?logo=amazonaws)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

## 📌 Project Overview

This project demonstrates how to host a static website on **Amazon S3 using Terraform (Infrastructure as Code)**.

Instead of manually creating AWS resources through the AWS Management Console, Terraform automates the provisioning and configuration of the required infrastructure.

The project creates an S3 bucket, enables static website hosting, configures public read access, and uploads website files automatically.

## 🏗️ Architecture

```text
              User / Browser
                    |
                    |
                    v
             AWS S3 Bucket
                    |
          +---------+---------+
          |                   |
          v                   v
      index.html          error.html
          |                   |
          +---------+---------+
                    |
                    v
            Static Website
```

Terraform manages the AWS infrastructure and automates the deployment process.

## 🛠️ Technologies Used

- **Terraform:** Infrastructure as Code (IaC).
- **AWS S3:** Static website hosting and file storage.
- **AWS CLI:** AWS authentication and configuration.
- **HCL:** Terraform configuration language.
- **Ubuntu Linux:** Development environment.
- **HTML & CSS:** Website development.

## 📂 Project Structure

```text
terraform-s3-static-website/
│
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── .gitignore
├── .terraform.lock.hcl
│
└── website/
    ├── index.html
    └── error.html
```

## ⚙️ AWS Resources Created

Terraform provisions the following resources:

| AWS Resource | Purpose |
|---|---|
| S3 Bucket | Stores website files |
| S3 Public Access Block | Configures public access settings |
| S3 Website Configuration | Enables static website hosting |
| S3 Bucket Policy | Allows public read access |
| S3 Object | Uploads index.html |
| S3 Object | Uploads error.html |

## 🚀 Deployment Steps

### 1. Prerequisites

- AWS Account
- Ubuntu Linux
- Terraform installed
- AWS CLI installed
- IAM user with the required AWS permissions

### 2. Configure AWS CLI

```bash
aws configure
```

Provide your AWS Access Key, Secret Access Key, region, and output format.

Verify authentication:

```bash
aws sts get-caller-identity
```

### 3. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/terraform-s3-static-website.git

cd terraform-s3-static-website
```

### 4. Initialize Terraform

```bash
terraform init
```

### 5. Format and Validate

```bash
terraform fmt
terraform validate
```

### 6. Preview Infrastructure

```bash
terraform plan
```

### 7. Deploy AWS Infrastructure

```bash
terraform apply
```

Review the execution plan and type `yes` to confirm.

### 8. Access Your Website

Get the website endpoint:

```bash
terraform output website_endpoint
```

Open the generated URL in your browser to access your static website.

## 🔄 Updating Website Content

To update your website, modify:

```text
website/index.html
```

Then execute:

```bash
terraform plan
terraform apply
```

Terraform detects the file changes using the `filemd5()` function and uploads the updated website file to S3.

## 🧹 Destroy AWS Infrastructure

After completing the practical, remove the AWS resources to avoid unnecessary charges.

```bash
terraform destroy
```

Type `yes` to confirm.

Terraform removes the resources it manages while keeping your local project files intact.

## 📖 Hands-on Practical Guide

Want to build this project from scratch?

I've documented the complete hands-on practical guide, including:

- AWS CLI configuration
- Terraform installation and setup
- Creating Terraform configuration files
- Provisioning an S3 bucket
- Hosting a static website
- Deploying and updating website content
- Destroying AWS infrastructure

👉 **Read the complete hands-on practical article here:**

[Add Your Article Link Here](https://builder.aws.com/content/3MrzWzxniF7HuG1ygXfCEXTflZm/host-a-static-website-on-aws-s3-using-terraform-a-beginner-friendly-hands-on-project)

## 🎯 Key Learning Outcomes

Through this project, I learned:

- Understanding Infrastructure as Code (IaC).
- Provisioning AWS resources using Terraform.
- Configuring AWS S3 static website hosting.
- Managing AWS infrastructure through HCL.
- Using Terraform variables and outputs.
- Automating website deployment.
- Managing the infrastructure lifecycle using Terraform.

## 🔐 Security Note

This is a beginner learning project. The S3 bucket is configured for public read access, and its static website endpoint uses HTTP.

Do not store sensitive information in the bucket. For production deployments, consider using Amazon CloudFront with Origin Access Control and HTTPS.

Never upload AWS credentials, Terraform state files, or sensitive configuration files to GitHub.

## 👨‍💻 Author

**Dhairya Panchal**

Cloud & DevOps Enthusiast | RHCSA Certified | AWS | Terraform | Linux | Docker

If you find this project useful, feel free to ⭐ the repository!

---

**Built with ❤️ using Terraform and AWS.**
