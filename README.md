# AWS SSM Session Manager with VPC Endpoints (No Internet Access)

This Terraform project deploys private EC2 instances across 3 Availability Zones in `ap-southeast-1` and enables secure shell access via **AWS Systems Manager (SSM) Session Manager** over **AWS PrivateLink (VPC Interface Endpoints)** — with **no Internet Gateway, no NAT Gateway, no public IP addresses, no SSH port 22, and no SSH key pairs**.

## Architecture

```text
User Laptop (AWS CLI + session-manager-plugin)
   │  (IAM Authentication / HTTPS)
   ▼
AWS Systems Manager Control Plane
   │  (AWS PrivateLink - stays inside AWS network)
   ▼
frontend-vpc (10.0.0.0/16) — No IGW, No NAT Gateway
   ├── Private Subnets (3 AZs: 10.0.253.0/24, 10.0.254.0/24, 10.0.255.0/24)
   │     ├── VPC Interface Endpoints (private_dns_enabled = true)
   │     │     ├── com.amazonaws.ap-southeast-1.ssm
   │     │     ├── com.amazonaws.ap-southeast-1.ssmmessages
   │     │     └── com.amazonaws.ap-southeast-1.ec2messages
   │     │        ▲
   │     │        │ TCP 443 (Least-privilege SG-to-SG egress only)
   │     └── Private EC2 Instances (Ubuntu 24.04 LTS, t2.micro)
   │           ├── frontend-private-instance01 (AZ 1)
   │           ├── frontend-private-instance02 (AZ 2)
   │           └── frontend-private-instance03 (AZ 3)
   └── ✗ Internet (no route)
```

## Project Structure

| File | Description |
| :--- | :--- |
| `versions.tf` | Terraform (`>= 1.12`) and AWS provider (`>= 6.0.0`) constraints |
| `providers.tf` | AWS provider configuration (`var.region`) |
| `variables.tf` | Input variables (`ap-southeast-1`, `10.0.0.0/16`, subnet CIDRs, `t2.micro`) |
| `fe-vpc.tf` | VPC (`enable_dns_hostnames = true`), 3 public & 3 private subnets, 3 private route tables |
| `fe-private-instances.tf` | Ubuntu 24.04 AMI data source and 3 private EC2 instances across 3 AZs |
| `session-manager.tf` | IAM role/instance profile (`AmazonSSMManagedInstanceCore`), SG rules, and 3 VPC Interface Endpoints |
| `outputs.tf` | VPC ID, instance IDs, private IPs, IAM role ARN, VPC endpoint IDs, and `start-session` commands |

## Prerequisites

- Terraform `>= 1.12`
- AWS CLI v2 configured with valid credentials
- AWS Session Manager Plugin installed locally ([AWS Docs](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html))

### Install Session Manager Plugin (macOS Apple Silicon)

```bash
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
sudo installer -pkg session-manager-plugin.pkg -target /
sudo ln -sf /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
rm -f session-manager-plugin.pkg
session-manager-plugin --version
```

## Usage

### 1. Deploy Infrastructure

```bash
terraform init
terraform plan
terraform apply
```

### 2. Verify SSM Agent Registration

Wait 1–2 minutes for instances to boot and register with SSM (`PingStatus` should be `Online`):

```bash
aws ssm describe-instance-information --region ap-southeast-1 --output table
```

### 3. Connect to Private Instances

Run any of the commands printed by `terraform output session_manager_commands`:

```bash
terraform output session_manager_commands
aws ssm start-session --target <instance-id> --region ap-southeast-1
```

Once connected, verify private IP and confirm there is no outbound internet access:

```bash
ip addr
hostname
curl -I --max-time 5 https://aws.amazon.com   # Expected to time out (air-gapped)
```

### 4. Clean Up

```bash
terraform destroy
```
