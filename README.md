# Terraform Kubernetes Demo

Terraform project that manages a Kubernetes namespace as code.

## What it does

- Connects to a local or remote Kubernetes cluster using kubeconfig
- Creates a namespace named `terraform-demo`
- Applies labels to identify Terraform-managed resources

## Why this project exists

This project demonstrates the basics of Infrastructure as Code with Terraform:
- providers
- resources
- plan / apply / destroy workflow

## Usage

```bash
terraform init
terraform plan
terraform apply
```

## Delete resources:
```bash
terraform destroy
```

## Requirements  

• Terraform installed  
• Working kubeconfig at ~/.kube/config  
• Access to a Kubernetes cluster  
