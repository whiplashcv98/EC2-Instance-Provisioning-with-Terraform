# EC2-Instance-Provisioning-with-Terraform
This project demonstrates the provisioning and management of an AWS EC2 instance using Terraform, a popular Infrastructure as Code (IaC) tool. The process covered the entire lifecycle of a cloud resource, from initial configuration to deployment and final termination.
Key Achievements
Successfully provisioned a t3.micro EC2 instance on AWS.

Gained practical experience with the core Terraform workflow (init, validate, plan, apply, and destroy).

Configured and utilized Terraform files (main.tf and terraform.tfvars) to define infrastructure.

Verified the successful launch and functionality of the EC2 instance.

Confirmed Terraform's ability to manage resources by listing and ultimately terminating the provisioned instance.

Tools and Technologies Used
Terraform: An open-source IaC tool used for defining and provisioning cloud infrastructure in a declarative manner.

AWS (Amazon Web Services): The cloud platform where the EC2 instance was deployed.

AWS IAM: Used to set up the necessary permissions for Terraform to interact with AWS services.

Terraform Workflow
The project followed the standard Terraform workflow for resource management:

terraform init: Initializes the working directory and downloads necessary provider plugins.

terraform validate: Checks the configuration files for syntax errors.

terraform plan: Creates an execution plan, showing what actions Terraform will take without making any changes to the infrastructure.

terraform apply: Executes the planned actions to create, update, or delete resources.

terraform destroy: Destroys all the resources managed by the current Terraform configuration.

Learnings
This project provided valuable hands-on experience and a deeper understanding of:

Infrastructure as Code (IaC): The importance of using tools like Terraform for consistent, repeatable, and version-controlled infrastructure deployments.

Declarative vs. Imperative: Appreciating how Terraform's declarative approach simplifies resource management by focusing on the desired end state.

State Management: Understanding the critical role of the Terraform state file in tracking managed resources.
