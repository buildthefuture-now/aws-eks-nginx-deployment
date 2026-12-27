# AWS EKS Nginx Deployment with Terraform

This project provisions an Amazon EKS cluster on AWS with Terraform and deploys a 3-replica nginx web app to it with Kubernetes manifests.

## Architecture

- **VPC:** 2 public and 2 private subnets across two Availability Zones, with a single NAT gateway to keep costs down
- **EKS cluster:** Kubernetes 1.35 with public API endpoint access
- **Managed node group:** 2 worker nodes (`m7i-flex.large`, scaling from 1 to 3)
- **Application:** Deployment with 3 nginx 1.27 replicas and a ClusterIP Service

## Repository structure

```
.
├── main.tf        # Terraform: VPC, EKS cluster, and node group
├── web.yaml       # Kubernetes: Deployment and Service
└── .gitignore     # Excludes Terraform state and local config
```

## Prerequisites

- An AWS account with permissions to create VPCs, EKS clusters, EC2 instances, and IAM roles
- [AWS CLI](https://aws.amazon.com/cli/) configured with `aws configure`
- [Terraform](https://developer.hashicorp.com/terraform/downloads) 1.5 or later
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Deploy

1. Initialize Terraform and review the plan:

   ```bash
   terraform init
   terraform plan
   ```

2. Create the infrastructure. This takes about 15 to 20 minutes:

   ```bash
   terraform apply
   ```

3. Connect kubectl to the new cluster and confirm the nodes are ready:
<img width="810" height="75" alt="image" src="https://github.com/user-attachments/assets/9d91652c-e61d-488c-b337-7afedfd47149" />
   
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name web-demo
   kubectl get nodes
   ```

4. Deploy the application:

   ```bash
   kubectl apply -f web.yaml
   kubectl get pods -l app=web
   ```

## Test

The Service is a `ClusterIP`, so it isn't reachable from the internet. Forward it to your machine:

```bash
kubectl port-forward svc/web-service 8080:80
```

Keep this terminal open, then visit `http://localhost:8080`. You should see the nginx welcome page.
<img width="1909" height="457" alt="image" src="https://github.com/user-attachments/assets/190b35cb-5463-4816-b010-3ab6d003432d" />

## Clean up

Running the EKS control plane and worker nodes costs money. Delete everything when you're finished:

```bash
kubectl delete -f web.yaml
terraform destroy
```

Then check the AWS console for leftover EC2 instances, NAT gateways, and load balancers.

## Troubleshooting

These issues came up during setup:

- **`unsupported Kubernetes version 1.30`:** AWS had retired that version. Run `aws eks describe-cluster-versions` to list the versions currently supported, then update `cluster_version` in `main.tf`.
- **`not eligible for Free Tier`:** The AWS account only allowed Free Tier instance types for the node group. Run `aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true` to see which types are available, then update `instance_types`.
- **`kubectl` connection timeouts:** Check that the cluster exists, then run `aws eks update-kubeconfig` again. Confirm the active context with `kubectl config current-context`.
- **`localhost refused to connect`:** The `kubectl port-forward` command must stay running in its own terminal while you use the browser.

## Notes

- `terraform.tfstate` and `.terraform/` are excluded from version control because they can contain sensitive information.
- The `single_nat_gateway` setting is a cost tradeoff for testing. Production setups usually use one NAT gateway per Availability Zone.
