# AWS RKE2 Terraform

## Configuration Option: **AWS Route 53 (DNS Round Robin)**

**Step 1:** Clone the repository:

```bash
git clone https://github.com/zackbradys/aws-rke2-terraform.git
cd terraform/aws-rke2-cluster-route53
```

**Step 2:** Copy the example variables file and update the variables in `terraform.tfvars`:

```bash
cp terraform.tfvars.example terraform.tfvars
```

**Step 3:** Run the Terraform commands

```bash
### cd terraform/aws-ec2-rancher-tf
terraform init

terraform plan

terraform apply --auto-approve
```

**Step 4:** Verify Deployment:

```bash
### Replace IP's and Key
ssh -i "example.pem" rocky@0.0.0.0

### Verify Successful Deployment
cat /opt/rancher/COMPLETED

### Verify kubectl
kubectl get nodes -o wide
```
