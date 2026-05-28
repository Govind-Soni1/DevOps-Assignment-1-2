# DevOps Assignment 1 & 2

## Overview
This repository contains deliverables for two DevOps assignments:
- **Assignment 1**: Automated Container Build Pipeline (Docker + GitHub Actions)
- **Assignment 2**: Foundational Cloud Provisioning (Terraform + AWS)

## Project Structure
```
DevOps-Assignment-1-2/
├── app/
│   ├── index.js                        # Hello World Node.js app
│   └── package.json                    # Dependencies
├── terraform/
│   ├── provider.tf                     # AWS provider config
│   ├── main.tf                         # VPC, Subnet, IGW, SG, EC2
│   ├── variables.tf                    # Input variables
│   └── outputs.tf                      # Output values (public IP)
├── .github/workflows/
│   └── docker-build-push.yml           # CI/CD pipeline
├── screenshots/                        # Assignment screenshots
├── Dockerfile                          # Multi-stage Docker build
├── .dockerignore
├── .gitignore
└── README.md
```

---

## Assignment 1: Automated Container Build Pipeline

### App Setup - Hello World Node.js
```bash
cd app
npm install
npm start
# Visit http://localhost:3000
```

### Containerize - Docker
```bash
docker build -t hello-world-devops .
docker run -p 3000:3000 hello-world-devops
```

### Automation - GitHub Actions
The workflow (`.github/workflows/docker-build-push.yml`) triggers on push to `main`:
1. Builds the Docker image
2. Pushes to Docker Hub with `latest` and SHA tags

### GitHub Secrets Required
Go to **Settings → Secrets → Actions** and add:
| Secret Name | Value |
|-------------|-------|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_PASSWORD` | Your Docker Hub access token |

### Docker Hub Setup
1. Create account at [hub.docker.com](https://hub.docker.com)
2. Go to **Account Settings → Security → Access Tokens**
3. Create token with **Read & Write** permissions
4. Use this token as `DOCKER_PASSWORD` in GitHub Secrets

---

## Assignment 2: Foundational Cloud Provisioning

### Infrastructure Created
| Resource | Description |
|----------|-------------|
| VPC | 10.0.0.0/16 with DNS support |
| Public Subnet | 10.0.1.0/24 with auto-assign public IP |
| Internet Gateway | Internet access for VPC |
| Route Table | Routes traffic through IGW |
| Security Group | Allows SSH (22) and HTTP (80) |
| EC2 Instance | t2.micro with Amazon Linux 2023 + Apache |

### Architecture
```
Internet → Internet Gateway → VPC (10.0.0.0/16)
                                └── Public Subnet (10.0.1.0/24)
                                     └── EC2 t2.micro (HTTP + SSH)
```

### AWS CLI Setup
```bash
# Install: https://aws.amazon.com/cli/
aws configure
# Enter: Access Key, Secret Key, Region (us-east-1), Output (json)
```

### Terraform Lifecycle
```bash
cd terraform

terraform init      # Initialize
terraform plan      # Preview changes
terraform apply     # Create resources (type 'yes')
terraform destroy   # Clean up (type 'yes')
```

---

## Screenshots Checklist

### Assignment 1
- [ ] GitHub repo with code and Dockerfile
- [ ] GitHub Secrets configuration
- [ ] GitHub Actions successful run
- [ ] GitHub Actions build logs
- [ ] Docker Hub showing pushed image

### Assignment 2
- [ ] `terraform init` output
- [ ] `terraform plan` output
- [ ] `terraform apply` output with public IP
- [ ] Browser showing EC2 web page
- [ ] `terraform destroy` output

---

## Important Notes
- **Never commit AWS credentials** to the repo
- **Always run `terraform destroy`** after screenshots to avoid charges
- `t2.micro` is covered under AWS Free Tier (750 hrs/month for 12 months)
- Use Docker Hub **access tokens** instead of passwords

## Technologies Used
| Tool | Purpose |
|------|---------|
| Node.js + Express | Web application |
| Docker | Containerization |
| GitHub Actions | CI/CD automation |
| Docker Hub | Image registry |
| Terraform | Infrastructure as Code |
| AWS (VPC, EC2) | Cloud infrastructure |
