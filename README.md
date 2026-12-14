

\# Task 3: Infrastructure as Code (IaC) with Terraform



\## Objective

Provision a local Docker container using Terraform.



\## Tools Used

\- Terraform

\- Docker Desktop

\- Nginx

\- Git and GitHub



\## Project Description

In this task, I used Terraform to automate the creation of a Docker container.



I configured the Docker provider in Terraform and used the docker\_image and docker\_container resources to download the Nginx image and create a local Docker container.



\## Implementation Steps

1\. Installed and verified Terraform.

2\. Verified Docker Desktop.

3\. Created the main.tf configuration.

4\. Initialized Terraform using terraform init.

5\. Validated the configuration using terraform validate.

6\. Checked the execution plan using terraform plan.

7\. Created infrastructure using terraform apply.

8\. Verified the container using docker ps.

9\. Checked resources using terraform state list.

10\. Removed infrastructure using terraform destroy.



\## Container Details

\- Container Name: terraform-nginx

\- Docker Image: nginx:latest

\- Internal Port: 80

\- External Port: 8081

\- Application: Nginx



\## Result

Successfully provisioned a local Docker container using Terraform.



Verified the Nginx application through http://localhost:8081.



Successfully checked Terraform state and destroyed the managed infrastructure.



\## Key Learnings

\- Understanding Infrastructure as Code.

\- Using Terraform providers and resources.

\- Initializing Terraform configurations.

\- Planning and applying infrastructure changes.

\- Managing Terraform state.

\- Destroying infrastructure using Terraform.



