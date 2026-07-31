# OpenTelemetry Demo — DevOps / Terraform / EKS / GitOps

Cloud-native deployment of the OpenTelemetry demo app on AWS EKS using Terraform, Kubernetes manifests, and GitHub Actions CI.

## Architecture overview

![OpenTelemetry Demo AWS EKS Architecture Diagram](./architecture.png)

### Infrastructure (Terraform):
- VPC with public and private subnets, Ineternet and NAT gateways.
- EKS cluster with node groups, IAM roles for cluster & nodes.
- AWS Load Balancer Controller IAM role & Helm release.
- Terraform remote state stored in S3 with DynamoDB for locks.
- Pod Identity for pod permissions
- Using Moduler Appraoch so Prod, Dev and QA environments can be managed
### Platform (Kubernetes on EKS):
- Service account for pods
- Deployment + Service manifest file for each Microservice
- Frontend Proxy service expose ingress using AWS ALB controller
### CI/CD & GitOps:
- 3 CI Files
- kubernetes CI for manifest validation using yamllint and kubeconform
- Terraform CI for formatting, linting, validating and planning
- Service CI for building, testing, linting, building & pushing docker image and updating relevant kubernetes manifests files
Repository layout (selected)

### How to deploy (quick-start)
#### Prerequisites
- AWS credentials with permissions to create VPC/EKS/IAM/S3/DynamoDB
- Terraform >= 1.4, AWS CLI configured, kubectl, helm
- Docker Hub account and credentials for image pushes (if using CI)
- Optional: GitHub Actions secrets: DOCKER_USERNAME, DOCKER_PASSWORD, GITHUB_TOKEN
- Bootstrap Terraform backend (optional)
- The terraform/backend module creates the S3 bucket and DynamoDB table. You can run terraform apply in terraform/backend first:
```bash
cd terraform/backend
terraform init
terraform apply
```
Or create the backend resources separately, then configure backend in terraform/environments/prod.
- Provision infra (example)
```bash
cd terraform/environments/prod
terraform init
terraform plan
terraform apply
Configure kubeconfig
Use aws eks update-kubeconfig --name <cluster_name> --region <region>
```
Deploy manifests
```bash
 kubectl apply -f kubernetes/complete-deploy.yaml
 ```
- Use CI pipelines
Push code and open PRs; CI will validate. On merge, the service CI (if configured) will build images and update manifests.
Secrets and configuration
- GitHub Actions uses secrets for Docker Hub credentials and token-based pushes.
- AWS credentials must be available to local operators or actions that interact with AWS.
- Terraform variables are in terraform/environments/prod/variables.tf — override using tfvars or environment variables as needed.

### Notes, best practices & recommendations

- Terraform: keep apply operations gated and run them from a controlled environment (CI/CD runner with appropriate secrets), not from arbitrary GitHub Actions without approval.
- GitOps operator: install ArgoCD on the cluster and point it to this repository to realize a full automated deployment loop. The repo already follows a commit-based manifest update pattern.
- Image tagging: current CI uses github.run_id; consider stable tags (semantic versioning) for production.
- Sensitive data: never commit secrets; use GitHub Secrets, SSM Parameter Store, or Secrets Manager for runtime credentials.
- Security: lock down S3/Dynamo backend bucket ACLs and enable encryption (Terraform backend config uses encrypt = true).
- The service_ci,yaml is a demo file just to show what a ci process looks like for a microservices. In production the ci for microservices goes in the source code repo and not in the gitops repo