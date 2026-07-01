# Automated AWS Resource Management via Bash Scripting
An automated, end-to-end DevOps workflow designed to dynamically ‘provision, list, audit, and clean up’ core AWS infrastructures using modular Bash scripts and the AWS CLI. The repository is optimized for infrastructure management and fully tracked using Git version control.

##  Features & Architecture

The workflow consists of three specialized Bash scripts adhering to standard POSIX scripting best practices (e.g., set -eo pipefail configuration to halt execution upon encountering unhandled errors).

1. aws_create_resources.sh (Provisioning)

    Spins up an ‘Amazon EC2 instance’ utilizing a pre-configured AMI and a instance type (e.g., t2.micro or similar).

   Creates an ‘Amazon S3 bucket’ for cloud object storage.

    Provisions a secure ‘AWS IAM user’ alongside programmatically generated access credentials.

   Provisions a managed ‘Amazon RDS MySQL database instance’ for relational data persistence.

2. aws_list_resources.sh (Auditing & Discovery)

   Runs programmatic queries using AWS CLI components to fetch active resource status reports.

   Queries running EC2 instances, newly configured S3 bucket properties, active IAM configurations and active RDS database instances.

3. aws_delete_resources.sh (Teardown & Clean-up)

    Prevents accidental cost runaways by targeting resource configurations (such as specific running EC2 Instance IDs) and purging all elements built during initialization.

 Prerequisites
Ensure your host terminal or local machine possesses the following baseline specifications:

Operating System: Linux / Unix / macOS or an active Bash-supported subsystem (WSL).

AWS CLI Installed & Configured: Run aws configure to define your deployment environment credentials (Access Keys, Secret Keys, Default Region).

IAM Permissions: The configured identity must possess administrative or policy-driven permissions to instantiate EC2, S3, IAM, and RDS components.

Project Structure
bash

├── aws_create_resources.sh   # Provisions EC2, S3, IAM, and RDS resources

├── aws_list_resources.sh     # Queries and displays existing AWS infrastructure

└── aws_delete_resources.sh   # Automates the execution of resource teardown



Git Version Control Workflow

To maintain clean project states, scripts are staged, recorded, and published upstream to a centralized GitHub workspace:



# Initialize a local Git workspace

git init

# Track modifications

git add .

# Log snapshots locally

git commit -m "Feat: Implement automated AWS create, list and delete resource lifecycles"

# Define the target upstream tracking tree

git branch -M main

git remote add origin [https://github.com/](https://github.com/)<your-username>/create-list-delete-resources.git

# Synchronize local structures to GitHub

git push -u origin main
