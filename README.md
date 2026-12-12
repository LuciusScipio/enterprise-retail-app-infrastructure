# Architecture Overview
**Infrastructure provisioning (CI/CD)** and **runtime network traffic** to deliver a secure, production-grade deployment of the **Retail Store Sample App** on AWS.


## High-level CI/CD provisioning view
![Architecture](docs/high-level_CICD_provisioning_view.webp)

This diagram illustrates the **Infrastructure as Code (IaC) ownership tree**—how code changes flow from version control into live AWS and Kubernetes resources.

* **CI/CD Automation (`GitHub` → `GitHub Actions` → `Terraform`):**
  * **Pull Requests** trigger `terraform plan` and post the execution plan as a PR comment for review.
  * **Merges to `main`** trigger `terraform apply` using GitHub repository secrets and remote state stored securely in **Amazon S3**.
* **AWS Networking Layer (`project-bedrock-vpc`):**
  * **Public Subnets:** Host the internet-facing **Application Load Balancer (ALB)** across multiple Availability Zones.
  * **Private Subnets:** Isolate backend data stores (**Amazon RDS** for MySQL & PostgreSQL) and compute nodes from direct internet access.
* **Kubernetes Layer (`project-bedrock-cluster`):**
  * Provisions an Amazon EKS cluster running the `retail-app` namespace.
  * Deploys the core **Microservices** (plus in-cluster **RabbitMQ** and **Redis** pods) and the Kubernetes **Ingress** resource managed by the **AWS Load Balancer Controller**.

## Cloud Infrastructure, CI/CD Architecture & Application traffic Flow Diagram
![Architecture](docs/Cloud_Infrastructure_CICD_Architecture_Application_Traffic_flow_Diagram.jpg)

This diagram maps out how **control plane provisioning**, **live user traffic**, **observability**, and **serverless event pipelines** interact across the environment.

#### Control & Provisioning Flows (Dashed Purple Arrows)
* **IaC Provisioning:** **Terraform** builds the core VPC (`project-bedrock-vpc`), EKS cluster (`project-bedrock-cluster`), RDS instances, DynamoDB tables, S3 bucket, and Lambda function.
* **Ingress & ALB Reconciliation:**
  * Inside the `retail-app` namespace, the Kubernetes **Ingress** manifest targets the **`UI Service (ClusterIP)`** using `Targets Service (YAML)`.
  * The **AWS Load Balancer Controller** watches the Ingress resource, discovers the target pods behind the `UI Service`, and automatically provisions/configures the **ALB** in the public subnets.
* **Observability:** EKS Control Plane logs and container logs via the **CloudWatch Observability Add-on** ship directly to **Amazon CloudWatch**.

#### Runtime User Traffic (Solid Teal Arrows)
1. **Internet → ALB (Public Subnets):** External shoppers reach the storefront over HTTP/HTTPS via the internet-facing ALB.
2. **ALB → UI Pods (Private Subnets):** Using `ip` target mode, the ALB routes traffic directly to the **`UI Pods`** (or via the `UI Service` when using `instance` mode).
3. **UI Pods → Backend Services & Microservices:** The frontend communicates internally through Kubernetes **Backend Services** (`catalog`, `cart`, `orders`, `checkout`) to reach downstream **Microservice Pods** and in-cluster **RabbitMQ / Redis** pods.
4. **Microservices → Managed Data Layer:**
   * **Amazon RDS (MySQL & PostgreSQL):** Hosted inside private subnets and protected by dedicated Security Groups allowing inbound database traffic strictly from EKS nodes/pods. 
   * **Amazon DynamoDB:** Accessed privately over the AWS backbone via a **VPC Gateway Endpoint** without traversing the public internet.

#### Serverless Asset Pipeline & Security
* **Event-Driven Image Processing:** Product images uploaded to the private S3 bucket trigger the **`bedrock-asset-processor`** AWS Lambda function via S3 Event Notifications, logging uploaded filenames to CloudWatch Logs.
* **Least-Privilege Developer Access:** The **`bedrock-dev-view`** IAM user is granted AWS `ReadOnlyAccess`, `s3:PutObject` on the assets bucket, and is mapped to the Kubernetes **`view` ClusterRole** for read-only cluster troubleshooting using the command `kubectl get pods -n retail-app`.


---

# Development Guide

This guide outlines the step-by-step procedures to deploy, verify, and interact with the Project Bedrock microservices infrastructure. It details how to initialize your Terraform core components, resolve typical account boundaries, handle database configurations, and trigger your automated resource pipelines.

---

# Phase 1: Infrastructure Provisioning (Terraform)

Before deploying the microservices, the underlying core AWS networking, security, and cluster configurations must be initialized and brought to a steady state.

## 1. Initialize and Check the Workspace

Log in to your local terminal, navigate to your root configuration folder, and prepare your working directory:

```powershell
cd .\terraform\
terraform init
```

## 2. Run the Dry-Run Execution Plan

Generate and inspect an execution plan to ensure the configurations align with the design specification:

```powershell
terraform plan
```

## 3. Deploy the Core Topology

Apply the plan to construct your VPC tiers, internal subnets, security groups, and EKS clusters:

```powershell
terraform apply
```

> **Note:** Type `yes` when prompted to approve resource creation.

---

# Phase 2: Sourcing the Application Manifests

The `retail-store-sample-app` is structured as a collection of modular Kubernetes microservices. Rather than using an external hosted repository endpoint, you should source the raw configurations directly.

## Unified Manifest Track

Download the complete pre-packaged architecture manifest:

```bash
curl -L https://github.com/aws-containers/retail-store-sample-app/releases/latest/download/kubernetes.yaml -o retail-app-manifests.yaml
```


---

# Phase 3: Application Deployment & Database Integration

To integrate the microservices with persistent data storage, update the default application configurations to use your managed AWS services.

## 1. Update Endpoint Environment Variables

Modify the deployment configuration blocks in your manifest `retail-app-manifests.yaml` file.

### Catalog Service

Configure the Catalog service to use your Amazon RDS MySQL instance:

- Endpoint: Amazon RDS MySQL
- Port: `3306`

### Orders Service

Configure the Orders service to use your Amazon RDS PostgreSQL instance:

- Endpoint: Amazon RDS PostgreSQL
- Port: `5432`

### Carts Service

Configure the Carts service to use Amazon DynamoDB:

- Table Name: `project-bedrock-carts`
- Authentication: IAM Roles for Service Accounts (IRSA)

## 2. Deploy the Application


```bash

git push
```
> **Note:** Create an s3 bucket for your terraform statefile  and configure it as backeend
---

# Phase 4: Verification & Application Access

After deployment completes successfully, verify connectivity and retrieve the application URL.

## 1. Retrieve the Load Balancer URL


```bash
kubectl get service ui -n retail-space
```

Locate the value in the **EXTERNAL-IP** column:

```text
e.g: a1234567890.us-east-1.elb.amazonaws.com
```



> **Note:** Allow 2–3 minutes for AWS Elastic Load Balancer target health checks to complete before accessing the application.

## 2. Verify Serverless Automation & Observability

### Test S3 Event Processing

Upload a test file into:

```text
bedrock-assets-your-id
```

> Ensure the bucket name remains lowercase to satisfy DNS naming requirements.

### Verify Lambda Execution

Navigate to the AWS Lambda Console and confirm that EventBridge triggers execute successfully.

### Monitor Logs and Metrics

Navigate to Amazon CloudWatch and review:

- Application log groups
- Lambda logs
- Container logs
- Infrastructure metrics

---

# Phase 5: Triggering and Running the Pipeline

For continuous operations and infrastructure updates, you can trigger deployments manually or automatically through GitHub Actions.

## 1. Manual Pipeline Execution

### Format and Validate Terraform

```powershell
terraform fmt
terraform validate
```

### Refresh Infrastructure State

```powershell
terraform apply -refresh-only
```

### Deploy Infrastructure Changes

```powershell
terraform apply --auto-approve
```

---

## 2. Automated CI/CD Pipeline (GitHub Actions)

Create the following workflow:

**File Location**

```text
.github/workflows/CICD.yml
```

### Workflow Definition

```yaml
name: "Project Bedrock Infrastructure CI/CD"

on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Terraform Init
        run: terraform init
        working-directory: ./terraform

      - name: Terraform Plan
        if: github.event_name == 'pull_request'
        run: terraform plan -no-color
        working-directory: ./terraform

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: terraform apply -auto-approve
        working-directory: ./terraform


      
      - name: Deploy Retail Application to EKS
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: |
          # 1. Authenticate the GitHub Runner with your new EKS cluster
          aws eks update-kubeconfig --region us-east-1 --name project-bedrock-cluster
          
          # 2. Create the retail-space namespace safely if it doesn't exist
          kubectl create namespace retail-space --dry-run=client -o yaml | kubectl apply -f -
          
          # 3. Apply your application manifests
          kubectl apply -f ../k8s/retail-app-manifests.yaml -n retail-space
          
          # 4. Wait briefly for the load balancer endpoint to generate and display it in logs
          echo "=================================================="
          echo "FETCHING APP UI SERVICE ROUTE:"
          echo "=================================================="
          sleep 10
          kubectl get service ui -n retail-space
```
> **Note:** Rememer to configure your Github secrets for `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
---


### Automatic Trigger

Push changes to the main branch:

```bash
git add .
git commit -m "Update infrastructure"
git push origin main
```

GitHub Actions will automatically start the deployment workflow.

> **Note:** Rememer to configure your Github secrets for `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`



---

# Deployment Flow Summary

```text
Terraform Init
      ↓
Terraform Plan
      ↓
Terraform Apply
      ↓
Configure Databases
      ↓
   Git Push
      ↓
Retrieve Load Balancer URL
```



