

\# Terraform Execution Logs



\## 1. Terraform Initialization

Command: terraform init



Result: Successfully initialized.



\## 2. Terraform Validation

Command: terraform validate



Result: Configuration is valid.



\## 3. Terraform Plan

Command: terraform plan



Result: Plan: 2 to add, 0 to change, 0 to destroy.



\## 4. Terraform Apply

Command: terraform apply



Result: 2 resources added.



\## 5. Docker Container Verification

Command: docker ps



Result: Nginx container terraform-nginx was running successfully.



Port Mapping: 8081:80



\## 6. Terraform State Verification

Command: terraform state list



Result: Both Terraform-managed resources were verified.



\## 7. Terraform Destroy

Command: terraform destroy



Result: Destroy complete! Resources: 2 destroyed.



\## Final Result

Successfully created, verified and destroyed

a Docker container using Terraform.



