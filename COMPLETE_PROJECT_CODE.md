# University Exam & Result Portal — Complete DevOps Project Code

**Topic:** Reliable On-Demand Infrastructure and Health Monitoring for a Student Result Portal  
**Tech Stack:** Terraform, Puppet, Nagios 4, Nginx, Python, Docker, GitHub Actions

---
## `README.md`

````markdown
# Reliable On-Demand Infrastructure and Health Monitoring for a Student Result Portal

A practical DevOps project using **Terraform**, **Puppet**, and **Nagios** to solve the classic university exam-day crash problem.

## Real-Life Problem
College exam result portals often fail during peak traffic because:
- Servers are provisioned manually with inconsistent settings.
- Access logs fill up the disk or memory spikes go unnoticed until students complain.
- Idle VMs sit running after exam season, wasting cloud budget.

## How the 3 Tools Work Together

| Tool | Responsibility | What It Does in This Project |
|---|---|---|
| **Terraform** | Infrastructure Provisioning | Creates the **Portal VM**, **Nagios Monitor VM**, and strict **Security Groups** (`80`, `443`, `22`, NRPE `5666`, internal DB `3306`). Includes `exam_season_active` toggle to spin down the portal VM after results are published. |
| **Puppet** | Configuration Management | Standardizes **Nginx**, generates **SSL certificates**, configures **UFW firewall**, enforces **logrotate** (so logs never fill disk), installs **NRPE**, and runs every 5 minutes to self-heal stopped services. |
| **Nagios** | Health Monitoring & Alerting | Monitors **HTTP (`/health.html`)**, **HTTPS SSL**, **RAM usage**, **CPU load**, **Root Disk space**, and **Nginx process status** on a live dashboard. |

## Architecture

```text
Students (Browser)
       â”‚  HTTP (80) / HTTPS (443)
       â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”       NRPE (5666)        â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Portal Server (EC2 - portal_server)    â”‚ â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ â”‚ Nagios Server (nagios_server)â”‚
â”‚  â€¢ Nginx + Student Result Portal UI     â”‚                          â”‚ â€¢ Nagios 4 Web Dashboard     â”‚
â”‚  â€¢ Self-signed SSL + UFW Firewall       â”‚                          â”‚ â€¢ HTTP / SSL / Load / RAM    â”‚
â”‚  â€¢ Logrotate (7-day compressed logs)    â”‚                          â”‚ â€¢ Disk / Process Alerts      â”‚
â”‚  â€¢ Puppet Self-Heal Cron (every 5 min)  â”‚                          â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜                                         â–²
                                                                                    â”‚
                                                                      Admin Browser (:80/nagios4)
```

## Project Structure

```text
university-result-portal-devops/
â”œâ”€â”€ portal-app/
â”‚   â”œâ”€â”€ index.html                  # Student Result Portal UI (sample roll nos: CS202601, CS202602, EC202610)
â”‚   â””â”€â”€ health.html                 # Lightweight health endpoint for Nagios check_http
â”œâ”€â”€ terraform/
â”‚   â”œâ”€â”€ main.tf                     # Security groups + EC2 instances + Puppet user_data bootstrap
â”‚   â”œâ”€â”€ variables.tf                # Region, instance type, SSH key, exam_season_active toggle
â”‚   â”œâ”€â”€ outputs.tf                  # Portal URL and Nagios Dashboard URL
â”‚   â”œâ”€â”€ terraform.tfvars.example    # Example variables file
â”‚   â””â”€â”€ cloud-init/
â”‚       â”œâ”€â”€ bootstrap_portal.sh.tftpl
â”‚       â””â”€â”€ bootstrap_nagios.sh.tftpl
â”œâ”€â”€ puppet/
â”‚   â”œâ”€â”€ manifests/
â”‚   â”‚   â””â”€â”€ site.pp                 # Role dispatcher (portal vs nagios)
â”‚   â””â”€â”€ modules/
â”‚       â”œâ”€â”€ portal_web/             # Nginx, SSL, UFW, logrotate, NRPE, check_ram.sh
â”‚       â””â”€â”€ nagios_server/          # Nagios 4, Apache2, host & service checks
â””â”€â”€ nagios/
    â””â”€â”€ portal_host.cfg             # Reference Nagios host & service check definitions
```

## Quick Start (AWS Free Tier)

### 1. Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/install) (`>= 1.5.0`)
- An AWS account with configured credentials (`aws configure`)
- An existing EC2 Key Pair in your chosen region

### 2. Configure Variables
```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```
Edit `terraform.tfvars` and set your `key_name`, `aws_region`, and `nagios_admin_password`.

### 3. Provision & Configure
```bash
terraform init
terraform plan
terraform apply
```
Wait ~3â€“5 minutes after `terraform apply` finishes for `cloud-init` and `puppet apply` to install Nginx, Puppet modules, and Nagios 4.

### 4. Access the Portals
- **Student Result Portal:** `http://<portal_public_ip>` (test with Roll No `CS202601`)
- **Nagios Dashboard:** `http://<nagios_public_ip>/nagios4`
  - Username: `nagiosadmin`
  - Password: value of `nagios_admin_password`

---

## Live Demos (Great for Viva / Interviews)

### Demo 1: On-Demand Cost Saving (After Exam Season)
1. Open `terraform/terraform.tfvars` and change:
   ```hcl
   exam_season_active = false
   ```
2. Run `terraform apply`.
3. Terraform destroys only the `portal_server` VM and `portal_sg` security rules (and Puppet removes the host check from Nagios), saving compute costs until the next semester.

### Demo 2: Alerting & Self-Healing Drift Remediation
1. Open the Nagios dashboard (`Services`) â€” all 6 portal checks are **OK (Green)**.
2. SSH into the Portal VM and simulate a crash:
   ```bash
   sudo systemctl stop nginx
   ```
3. Within ~1 minute, Nagios flags **Portal HTTP Availability** and **Nginx Web Process** as **CRITICAL (Red)**.
4. Wait up to 5 minutes (or run `sudo puppet apply ...`) â€” Puppet detects the drift, restarts Nginx automatically, and Nagios returns to **OK (Green)**.

## Cleanup
To destroy all created AWS resources:
```bash
cd terraform
terraform destroy
```
````

## `.gitignore`

````text
# Terraform
**/.terraform/
*.tfstate
*.tfstate.*
*.tfvars
!terraform.tfvars.example
crash.log
override.tf
override.tf.json

# Python
__pycache__/
*.pyc

# OS / Editor
.DS_Store
Thumbs.db
````

## `.github/workflows/ci-cd.yml`

````yaml
name: Portal CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  validate:
    name: Validate Portal, Terraform & Puppet
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Validate students.json and portal Python helper
        run: |
          python3 -m json.tool portal-app/students.json >/dev/null
          python3 -m py_compile portal-app/server.py
          test -s portal-app/index.html
          test -s portal-app/health.html

      - name: Validate ERB templates syntax
        run: |
          for tpl in puppet/modules/*/templates/*.erb; do
            echo "Checking $tpl"
            erb -P -x -T '-' "$tpl" | ruby -c
          done

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.8

      - name: Terraform format, init, and validate (AWS)
        working-directory: terraform
        run: |
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate

      - name: Terraform format, init, and validate (Local Docker)
        working-directory: local-docker
        run: |
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate

  deploy-portal:
    name: Deploy Updated Portal Files
    needs: validate
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Deploy portal-app to Portal VM via SSH
        env:
          PORTAL_HOST: ${{ secrets.PORTAL_HOST }}
          PORTAL_SSH_USER: ${{ secrets.PORTAL_SSH_USER }}
          PORTAL_SSH_KEY: ${{ secrets.PORTAL_SSH_KEY }}
        run: |
          if [ -z "$PORTAL_HOST" ] || [ -z "$PORTAL_SSH_USER" ] || [ -z "$PORTAL_SSH_KEY" ]; then
            echo "Deployment secrets (PORTAL_HOST, PORTAL_SSH_USER, PORTAL_SSH_KEY) are not configured yet; skipping remote deploy."
            exit 0
          fi

          mkdir -p ~/.ssh
          printf '%s\n' "$PORTAL_SSH_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key

          scp -i ~/.ssh/deploy_key -o StrictHostKeyChecking=no \
            portal-app/index.html portal-app/students.json portal-app/health.html \
            "${PORTAL_SSH_USER}@${PORTAL_HOST}:/tmp/"

          ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=no "${PORTAL_SSH_USER}@${PORTAL_HOST}" \
            "sudo mv /tmp/index.html /tmp/students.json /tmp/health.html /var/www/result-portal/ && sudo chown www-data:www-data /var/www/result-portal/* && sudo systemctl reload nginx"
````

## `terraform/variables.tf`

````hcl
variable "aws_region" {
  description = "AWS region where the exam portal infrastructure is deployed"
  type        = string
  default     = "ap-south-1"
}

variable "instance_type" {
  description = "EC2 instance size (t2.micro / t3.micro eligible for AWS Free Tier)"
  type        = string
  default     = "t2.micro"
}

variable "key_name" {
  description = "Name of an existing AWS EC2 Key Pair for SSH access"
  type        = string
}

variable "allowed_ssh_cidr" {
  description = "CIDR block allowed to SSH into servers (restrict to your public IP/32 in production)"
  type        = string
  default     = "0.0.0.0/0"
}

variable "exam_season_active" {
  description = "Toggle on-demand exam portal VM provisioning (set false after exam season to save costs)"
  type        = bool
  default     = true
}

variable "nagios_admin_password" {
  description = "Password for the Nagios Core web dashboard (username: nagiosadmin)"
  type        = string
  sensitive   = true
  default     = "ExamPortal@2026"
}

variable "admin_email" {
  description = "University IT Admin email for Nagios alerts"
  type        = string
  default     = "admin@university.local"
}

variable "alert_webhook_url" {
  description = "Optional Slack, Discord, or Telegram Bot API webhook URL for Nagios alerts"
  type        = string
  sensitive   = true
  default     = ""
}
````

## `terraform/main.tf`

````hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# Use default VPC and subnets for a minimal, zero-setup starter deployment
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# Latest Ubuntu 22.04 LTS AMI
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# -----------------------------------------------------------------------------
# Security Groups (App, Database, and Monitoring Access Rules)
# -----------------------------------------------------------------------------

resource "aws_security_group" "nagios_sg" {
  name        = "result-portal-nagios-sg"
  description = "Security group for Nagios Core monitoring server"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "Nagios Web Dashboard (HTTP)"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Admin SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
  }

  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name    = "result-portal-nagios-sg"
    Project = "UniversityResultPortal"
  }
}

resource "aws_security_group" "portal_sg" {
  count       = var.exam_season_active ? 1 : 0
  name        = "result-portal-app-sg"
  description = "Security group for Student Result Portal VM and internal DB access"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "Student HTTP traffic"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Student HTTPS traffic"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description     = "Nagios NRPE monitoring checks from Nagios server only"
    from_port       = 5666
    to_port         = 5666
    protocol        = "tcp"
    security_groups = [aws_security_group.nagios_sg.id]
  }

  ingress {
    description = "Internal DB/App port restricted inside portal security group"
    from_port   = 3306
    to_port     = 3306
    protocol    = "tcp"
    self        = true
  }

  ingress {
    description = "Admin SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
  }

  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name    = "result-portal-app-sg"
    Project = "UniversityResultPortal"
  }
}

# -----------------------------------------------------------------------------
# Compute Instances (On-Demand Exam Portal VM + Nagios Monitor VM)
# -----------------------------------------------------------------------------

resource "aws_instance" "nagios_server" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  key_name                    = var.key_name
  subnet_id                   = data.aws_subnets.default.ids[0]
  vpc_security_group_ids      = [aws_security_group.nagios_sg.id]
  associate_public_ip_address = true

  user_data_base64 = base64gzip(templatefile("${path.module}/cloud-init/bootstrap_nagios.sh.tftpl", {
    nagios_admin_password = var.nagios_admin_password
    admin_email           = var.admin_email
    alert_webhook_url     = var.alert_webhook_url
    nagios_site_pp        = file("${path.module}/../puppet/manifests/site.pp")
    nagios_init_pp        = file("${path.module}/../puppet/modules/nagios_server/manifests/init.pp")
    nagios_host_cfg_erb   = file("${path.module}/../puppet/modules/nagios_server/templates/portal_host.cfg.erb")
    portal_private_ip     = var.exam_season_active ? aws_instance.portal_server[0].private_ip : "127.0.0.1"
    exam_season_active    = var.exam_season_active
  }))

  tags = {
    Name    = "university-nagios-monitor"
    Role    = "monitoring"
    Project = "UniversityResultPortal"
  }
}

resource "aws_instance" "portal_server" {
  count                       = var.exam_season_active ? 1 : 0
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  key_name                    = var.key_name
  subnet_id                   = data.aws_subnets.default.ids[0]
  vpc_security_group_ids      = [aws_security_group.portal_sg[0].id]
  associate_public_ip_address = true

  user_data_base64 = base64gzip(templatefile("${path.module}/cloud-init/bootstrap_portal.sh.tftpl", {
    portal_site_pp       = file("${path.module}/../puppet/manifests/site.pp")
    portal_init_pp       = file("${path.module}/../puppet/modules/portal_web/manifests/init.pp")
    portal_conf_erb      = file("${path.module}/../puppet/modules/portal_web/templates/portal.conf.erb")
    logrotate_erb        = file("${path.module}/../puppet/modules/portal_web/templates/logrotate_nginx.erb")
    nrpe_cfg_erb         = file("${path.module}/../puppet/modules/portal_web/templates/nrpe_portal.cfg.erb")
    portal_index_html    = base64encode(file("${path.module}/../portal-app/index.html"))
    portal_health        = base64encode(file("${path.module}/../portal-app/health.html"))
    portal_students_json = base64encode(file("${path.module}/../portal-app/students.json"))
  }))

  tags = {
    Name    = "university-result-portal"
    Role    = "webserver"
    Project = "UniversityResultPortal"
  }
}
````

## `terraform/outputs.tf`

````hcl
output "exam_season_active" {
  description = "Whether the on-demand Student Result Portal VM is currently provisioned"
  value       = var.exam_season_active
}

output "portal_public_ip" {
  description = "Public IP of the Student Result Portal VM (null when exam_season_active is false)"
  value       = var.exam_season_active ? aws_instance.portal_server[0].public_ip : null
}

output "portal_url" {
  description = "HTTP URL for the Student Result Portal"
  value       = var.exam_season_active ? "http://${aws_instance.portal_server[0].public_ip}" : "Portal is scaled down (exam_season_active = false)"
}

output "nagios_public_ip" {
  description = "Public IP of the Nagios Monitoring Server"
  value       = aws_instance.nagios_server.public_ip
}

output "nagios_dashboard_url" {
  description = "URL for the Nagios Core web dashboard"
  value       = "http://${aws_instance.nagios_server.public_ip}/nagios4"
}
````

## `terraform/terraform.tfvars.example`

````hcl
aws_region            = "ap-south-1"
instance_type         = "t2.micro"
key_name              = "your-aws-keypair-name"
allowed_ssh_cidr      = "0.0.0.0/0"
exam_season_active    = true
nagios_admin_password = "ChangeMe@2026"
admin_email           = "it-admin@university.edu"
alert_webhook_url     = ""
````

## `terraform/cloud-init/bootstrap_portal.sh.tftpl`

````bash
#!/bin/bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y puppet

mkdir -p /etc/puppet/code/environments/production/manifests
mkdir -p /etc/puppet/code/environments/production/modules/portal_web/manifests
mkdir -p /etc/puppet/code/environments/production/modules/portal_web/templates
mkdir -p /etc/puppet/code/environments/production/modules/portal_web/files

cat <<'EOF' > /etc/puppet/code/environments/production/manifests/site.pp
${portal_site_pp}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/portal_web/manifests/init.pp
${portal_init_pp}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/portal_web/templates/portal.conf.erb
${portal_conf_erb}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/portal_web/templates/logrotate_nginx.erb
${logrotate_erb}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/portal_web/templates/nrpe_portal.cfg.erb
${nrpe_cfg_erb}
EOF

echo "${portal_index_html}" | base64 -d > /etc/puppet/code/environments/production/modules/portal_web/files/index.html
echo "${portal_health}" | base64 -d > /etc/puppet/code/environments/production/modules/portal_web/files/health.html
echo "${portal_students_json}" | base64 -d > /etc/puppet/code/environments/production/modules/portal_web/files/students.json

# Set node role fact and apply Puppet configuration
mkdir -p /etc/facter/facts.d
cat <<'EOF' > /etc/facter/facts.d/portal_role.yaml
---
server_role: portal
nagios_allowed_subnet: "0.0.0.0/0"
EOF

puppet apply \
  --modulepath=/etc/puppet/code/environments/production/modules \
  /etc/puppet/code/environments/production/manifests/site.pp

# Schedule Puppet every 5 minutes for automatic drift remediation (self-healing)
cat <<'EOF' > /etc/cron.d/puppet-self-heal
*/5 * * * * root /usr/bin/puppet apply --modulepath=/etc/puppet/code/environments/production/modules /etc/puppet/code/environments/production/manifests/site.pp >/var/log/puppet-apply.log 2>&1
EOF
````

## `terraform/cloud-init/bootstrap_nagios.sh.tftpl`

````bash
#!/bin/bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y puppet

mkdir -p /etc/puppet/code/environments/production/manifests
mkdir -p /etc/puppet/code/environments/production/modules/nagios_server/manifests
mkdir -p /etc/puppet/code/environments/production/modules/nagios_server/templates

cat <<'EOF' > /etc/puppet/code/environments/production/manifests/site.pp
${nagios_site_pp}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/nagios_server/manifests/init.pp
${nagios_init_pp}
EOF

cat <<'EOF' > /etc/puppet/code/environments/production/modules/nagios_server/templates/portal_host.cfg.erb
${nagios_host_cfg_erb}
EOF

mkdir -p /etc/facter/facts.d
cat <<EOF > /etc/facter/facts.d/portal_role.yaml
---
server_role: nagios
portal_server_ip: "${portal_private_ip}"
exam_season_active: ${exam_season_active}
nagios_admin_password: "${nagios_admin_password}"
admin_email: "${admin_email}"
alert_webhook_url: "${alert_webhook_url}"
EOF

puppet apply \
  --modulepath=/etc/puppet/code/environments/production/modules \
  /etc/puppet/code/environments/production/manifests/site.pp
````

## `local-docker/variables.tf`

````hcl
variable "exam_season_active" {
  description = "Toggle on-demand exam portal container provisioning"
  type        = bool
  default     = true
}

variable "portal_http_port" {
  description = "Local host port mapped to the Student Result Portal HTTP port"
  type        = number
  default     = 8080
}

variable "portal_https_port" {
  description = "Local host port mapped to the Student Result Portal HTTPS port"
  type        = number
  default     = 8443
}

variable "nagios_http_port" {
  description = "Local host port mapped to the Nagios 4 dashboard"
  type        = number
  default     = 8081
}

variable "nagios_admin_password" {
  description = "Password for Nagios web dashboard (username: nagiosadmin)"
  type        = string
  sensitive   = true
  default     = "ExamPortal@2026"
}

variable "admin_email" {
  description = "University IT Admin email for Nagios alerts"
  type        = string
  default     = "admin@university.local"
}

variable "alert_webhook_url" {
  description = "Optional Slack, Discord, or Telegram Bot API webhook URL for Nagios alerts"
  type        = string
  sensitive   = true
  default     = ""
}
````

## `local-docker/main.tf`

````hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_network" "portal_net" {
  name = "result-portal-net"
}

resource "docker_image" "portal_img" {
  name = "university-result-portal:latest"
  build {
    context    = abspath("${path.module}/..")
    dockerfile = "local-docker/Dockerfile.portal"
  }
}

resource "docker_image" "nagios_img" {
  name = "university-nagios-monitor:latest"
  build {
    context    = abspath("${path.module}/..")
    dockerfile = "local-docker/Dockerfile.nagios"
  }
}

resource "docker_container" "portal" {
  count    = var.exam_season_active ? 1 : 0
  name     = "portal-server"
  hostname = "portal-server"
  image    = docker_image.portal_img.image_id
  restart  = "unless-stopped"

  networks_advanced {
    name = docker_network.portal_net.name
  }

  ports {
    internal = 80
    external = var.portal_http_port
  }

  ports {
    internal = 443
    external = var.portal_https_port
  }
}

resource "docker_container" "nagios" {
  name     = "nagios-server"
  hostname = "nagios-server"
  image    = docker_image.nagios_img.image_id
  restart  = "unless-stopped"

  env = [
    "PORTAL_HOST=portal-server",
    "EXAM_SEASON_ACTIVE=${var.exam_season_active}",
    "NAGIOS_ADMIN_PASSWORD=${var.nagios_admin_password}",
    "ADMIN_EMAIL=${var.admin_email}",
    "ALERT_WEBHOOK_URL=${var.alert_webhook_url}"
  ]

  networks_advanced {
    name = docker_network.portal_net.name
  }

  ports {
    internal = 80
    external = var.nagios_http_port
  }

  depends_on = [docker_container.portal]
}
````

## `local-docker/outputs.tf`

````hcl
output "portal_url" {
  description = "Local URL for the Student Result Portal"
  value       = var.exam_season_active ? "http://localhost:${var.portal_http_port}" : "Portal container scaled down (exam_season_active = false)"
}

output "nagios_dashboard_url" {
  description = "Local URL for the Nagios 4 dashboard (login: nagiosadmin)"
  value       = "http://localhost:${var.nagios_http_port}/nagios4"
}
````

## `local-docker/Dockerfile.portal`

````text
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update -y && \
    apt-get install -y puppet cron && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /etc/puppet/code/environments/production/modules/portal_web/files /etc/facter/facts.d

COPY puppet/ /etc/puppet/code/environments/production/
COPY portal-app/index.html /etc/puppet/code/environments/production/modules/portal_web/files/index.html
COPY portal-app/health.html /etc/puppet/code/environments/production/modules/portal_web/files/health.html
COPY portal-app/students.json /etc/puppet/code/environments/production/modules/portal_web/files/students.json

RUN printf -- "---\nserver_role: portal\nis_container: true\nnagios_allowed_subnet: \"0.0.0.0/0\"\n" \
    > /etc/facter/facts.d/portal_role.yaml

RUN puppet apply \
    --modulepath=/etc/puppet/code/environments/production/modules \
    /etc/puppet/code/environments/production/manifests/site.pp

RUN printf "*/5 * * * * root /usr/bin/puppet apply --modulepath=/etc/puppet/code/environments/production/modules /etc/puppet/code/environments/production/manifests/site.pp >/var/log/puppet-apply.log 2>&1\n" \
    > /etc/cron.d/puppet-self-heal && chmod 0644 /etc/cron.d/puppet-self-heal

RUN printf '#!/bin/bash\nset -e\npuppet apply --modulepath=/etc/puppet/code/environments/production/modules /etc/puppet/code/environments/production/manifests/site.pp\nexec /usr/sbin/cron -f\n' \
    > /usr/local/bin/start-portal.sh && chmod +x /usr/local/bin/start-portal.sh

EXPOSE 80 443 5666

CMD ["/usr/local/bin/start-portal.sh"]
````

## `local-docker/Dockerfile.nagios`

````text
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update -y && \
    apt-get install -y puppet iputils-ping && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /etc/puppet/code/environments/production /etc/facter/facts.d

COPY puppet/ /etc/puppet/code/environments/production/

RUN printf -- "---\nserver_role: nagios\nis_container: true\nportal_server_ip: \"portal-server\"\nexam_season_active: true\nnagios_admin_password: \"ExamPortal@2026\"\n" \
    > /etc/facter/facts.d/portal_role.yaml

RUN puppet apply \
    --modulepath=/etc/puppet/code/environments/production/modules \
    /etc/puppet/code/environments/production/manifests/site.pp

RUN printf '#!/bin/bash\nset -e\ncat <<EOF > /etc/facter/facts.d/portal_role.yaml\n---\nserver_role: nagios\nis_container: true\nportal_server_ip: "${PORTAL_HOST:-portal-server}"\nexam_season_active: ${EXAM_SEASON_ACTIVE:-true}\nnagios_admin_password: "${NAGIOS_ADMIN_PASSWORD:-ExamPortal@2026}"\nadmin_email: "${ADMIN_EMAIL:-admin@university.local}"\nalert_webhook_url: "${ALERT_WEBHOOK_URL:-}"\nEOF\npuppet apply --modulepath=/etc/puppet/code/environments/production/modules /etc/puppet/code/environments/production/manifests/site.pp\nservice apache2 stop || true\nexec /usr/sbin/apache2ctl -D FOREGROUND\n' \
    > /usr/local/bin/start-nagios.sh && chmod +x /usr/local/bin/start-nagios.sh

EXPOSE 80

CMD ["/usr/local/bin/start-nagios.sh"]
````

## `puppet/manifests/site.pp`

````puppet
node default {
  $role = $facts['server_role']

  if $role == 'portal' {
    include portal_web
  } elsif $role == 'nagios' {
    include nagios_server
  } else {
    notify { 'Unknown server_role fact; skipping role configuration.': }
  }
}
````

## `puppet/modules/portal_web/manifests/init.pp`

````puppet
# Class: portal_web
# Configures the Student Result Portal server:
#   1. Nginx web server + self-signed SSL certificate
#   2. Logrotate rules to prevent disk exhaustion during exam traffic
#   3. UFW firewall rules (HTTP, HTTPS, SSH, and NRPE)
#   4. Nagios NRPE agent + RAM/CPU/Disk/Nginx checks
#   5. Service enforcement for self-healing on drift

class portal_web {
  $doc_root       = '/var/www/result-portal'
  $ssl_cert_path  = '/etc/ssl/certs/result-portal.crt'
  $ssl_key_path   = '/etc/ssl/private/result-portal.key'
  $allowed_hosts  = pick($facts['nagios_allowed_subnet'], '127.0.0.1')
  $is_container   = pick($facts['is_container'], false)

  package { ['nginx', 'ufw', 'logrotate', 'openssl', 'nagios-nrpe-server', 'nagios-plugins']:
    ensure => installed,
  }

  # Generate self-signed SSL cert idempotently for HTTPS standardization
  exec { 'generate_portal_ssl':
    command => "/usr/bin/openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${ssl_key_path} -out ${ssl_cert_path} -subj '/C=IN/ST=State/L=City/O=StateUniversity/CN=result-portal.local'",
    creates => $ssl_cert_path,
    require => Package['openssl'],
    notify  => Service['nginx'],
  }

  file { $doc_root:
    ensure => directory,
    owner  => 'www-data',
    group  => 'www-data',
    mode   => '0755',
  }

  file { "${doc_root}/index.html":
    ensure  => file,
    source  => 'puppet:///modules/portal_web/index.html',
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
    require => File[$doc_root],
  }

  file { "${doc_root}/health.html":
    ensure  => file,
    source  => 'puppet:///modules/portal_web/health.html',
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
    require => File[$doc_root],
  }

  file { "${doc_root}/students.json":
    ensure  => file,
    source  => 'puppet:///modules/portal_web/students.json',
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
    require => File[$doc_root],
  }

  # Disable default Nginx site and apply standardized portal vhost
  file { '/etc/nginx/sites-enabled/default':
    ensure  => absent,
    require => Package['nginx'],
    notify  => Service['nginx'],
  }

  file { '/etc/nginx/sites-available/result-portal.conf':
    ensure  => file,
    content => template('portal_web/portal.conf.erb'),
    mode    => '0644',
    require => Package['nginx'],
    notify  => Service['nginx'],
  }

  file { '/etc/nginx/sites-enabled/result-portal.conf':
    ensure  => link,
    target  => '/etc/nginx/sites-available/result-portal.conf',
    require => File['/etc/nginx/sites-available/result-portal.conf'],
    notify  => Service['nginx'],
  }

  # Standardize log rotation so exam-day access logs never fill up the disk
  file { '/etc/logrotate.d/result-portal-nginx':
    ensure  => file,
    content => template('portal_web/logrotate_nginx.erb'),
    mode    => '0644',
    require => Package['logrotate'],
  }

  # Custom lightweight RAM check script for Nagios NRPE (Critical > 85%)
  file { '/usr/local/bin/check_ram.sh':
    ensure  => file,
    mode    => '0755',
    content => "#!/bin/bash\nUSED_PCT=\$(free | awk '/Mem:/ {printf \"%.0f\", \$3/\$2 * 100}')\nif [ \"\$USED_PCT\" -gt 85 ]; then\n  echo \"CRITICAL - Memory usage is \${USED_PCT}% (>85%)\"\n  exit 2\nelif [ \"\$USED_PCT\" -ge 75 ]; then\n  echo \"WARNING - Memory usage is \${USED_PCT}%\"\n  exit 1\nelse\n  echo \"OK - Memory usage is \${USED_PCT}%\"\n  exit 0\nfi\n",
  }

  # Configure NRPE checks and allow monitoring host
  file { '/etc/nagios/nrpe.d/portal_checks.cfg':
    ensure  => file,
    content => template('portal_web/nrpe_portal.cfg.erb'),
    mode    => '0644',
    require => [Package['nagios-nrpe-server'], File['/usr/local/bin/check_ram.sh']],
    notify  => Service['nagios-nrpe-server'],
  }

  # Standardize UFW firewall rules (skip inside Docker containers without kernel netfilter)
  if !$is_container {
    exec { 'ufw_allow_rules':
      command => '/usr/sbin/ufw allow 22/tcp && /usr/sbin/ufw allow 80/tcp && /usr/sbin/ufw allow 443/tcp && /usr/sbin/ufw allow 5666/tcp && /usr/sbin/ufw --force enable',
      unless  => '/usr/sbin/ufw status | /bin/grep -q "Status: active"',
      require => Package['ufw'],
    }
  }

  $svc_provider = $is_container ? { true => 'debian', default => undef }

  # Enforce running services (enables automatic recovery if Nginx stops)
  service { 'nginx':
    ensure   => running,
    enable   => true,
    provider => $svc_provider,
    require  => [Package['nginx'], File['/etc/nginx/sites-enabled/result-portal.conf']],
  }

  service { 'nagios-nrpe-server':
    ensure   => running,
    enable   => true,
    provider => $svc_provider,
    require  => Package['nagios-nrpe-server'],
  }
}
````

## `puppet/modules/portal_web/templates/portal.conf.erb`

````text
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;
    root <%= @doc_root %>;
    index index.html;

    access_log /var/log/nginx/result-portal.access.log;
    error_log  /var/log/nginx/result-portal.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /health {
        try_files /health.html =404;
    }
}

server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    server_name _;
    root <%= @doc_root %>;
    index index.html;

    ssl_certificate     <%= @ssl_cert_path %>;
    ssl_certificate_key <%= @ssl_key_path %>;
    ssl_protocols       TLSv1.2 TLSv1.3;

    access_log /var/log/nginx/result-portal.access.log;
    error_log  /var/log/nginx/result-portal.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /health {
        try_files /health.html =404;
    }
}
````

## `puppet/modules/portal_web/templates/logrotate_nginx.erb`

````text
/var/log/nginx/result-portal.*.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        [ -s /run/nginx.pid ] && kill -USR1 $(cat /run/nginx.pid)
    endscript
}
````

## `puppet/modules/portal_web/templates/nrpe_portal.cfg.erb`

````text
# Managed by Puppet - NRPE checks for Student Result Portal
dont_blame_nrpe=0
allowed_hosts=127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16

command[check_portal_load]=/usr/lib/nagios/plugins/check_load -r -w 1.5,1.2,1.0 -c 3.0,2.5,2.0
command[check_portal_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
command[check_portal_ram]=/usr/local/bin/check_ram.sh
command[check_portal_nginx]=/usr/lib/nagios/plugins/check_procs -c 1:20 -C nginx
````

## `puppet/modules/nagios_server/manifests/init.pp`

````puppet
# Class: nagios_server
# Installs and configures Nagios 4 + Apache2 to monitor the Student Result Portal.

class nagios_server {
  $portal_ip          = pick($facts['portal_server_ip'], '127.0.0.1')
  $exam_season_active = pick($facts['exam_season_active'], true)
  $admin_pass         = pick($facts['nagios_admin_password'], 'ExamPortal@2026')
  $admin_email        = pick($facts['admin_email'], 'admin@university.local')
  $alert_webhook_url  = pick($facts['alert_webhook_url'], '')
  $is_container       = pick($facts['is_container'], false)
  $svc_provider       = $is_container ? { true => 'debian', default => undef }

  package { ['nagios4', 'nagios-plugins', 'nagios-nrpe-plugin', 'apache2', 'apache2-utils', 'libapache2-mod-php', 'curl', 'bsd-mailx']:
    ensure => installed,
  }

  # Real-time Slack / Discord / Telegram webhook alert dispatcher for Nagios
  file { '/usr/local/bin/notify_webhook.sh':
    ensure  => file,
    mode    => '0755',
    content => "#!/bin/bash\nWEBHOOK_URL=\"${alert_webhook_url}\"\n[ -z \"\$WEBHOOK_URL\" ] && exit 0\nMSG=\"\$1\"\nESCAPED=\$(printf '%s' \"\$MSG\" | sed 's/\"/\\\\\"/g')\nif echo \"\$WEBHOOK_URL\" | grep -q \"api.telegram.org\"; then\n  curl -sS -X POST \"\$WEBHOOK_URL\" -H \"Content-Type: application/json\" -d \"{\\\"text\\\": \\\"\$ESCAPED\\\"}\" >/dev/null || true\nelse\n  curl -sS -X POST \"\$WEBHOOK_URL\" -H \"Content-Type: application/json\" -d \"{\\\"text\\\": \\\"\$ESCAPED\\\", \\\"content\\\": \\\"\$ESCAPED\\\"}\" >/dev/null || true\nfi\n",
    require => Package['curl'],
  }

  # Enable required Apache modules for Nagios 4 web dashboard
  exec { 'enable_nagios_apache_modules':
    command => '/usr/sbin/a2enmod authz_groupfile auth_digest cgi',
    unless  => '/usr/sbin/apache2ctl -M | /bin/grep -q cgi_module',
    require => Package['apache2'],
    notify  => Service['apache2'],
  }

  # Set nagiosadmin Digest auth entry non-interactively (matches Ubuntu nagios4 AuthName "Nagios4")
  exec { 'set_nagios_admin_password':
    command => "/bin/bash -c 'HASH=$(printf \"nagiosadmin:Nagios4:${admin_pass}\" | /usr/bin/md5sum | /usr/bin/awk \"{print \\$1}\"); printf \"nagiosadmin:Nagios4:%s\\n\" \"\$HASH\" > /etc/nagios4/htdigest.users'",
    require => Package['nagios4'],
    notify  => Service['apache2'],
  }

  # Deploy Nagios host & service checks when exam season is active
  file { '/etc/nagios4/conf.d/portal_host.cfg':
    ensure  => $exam_season_active ? { true => file, default => absent },
    content => template('nagios_server/portal_host.cfg.erb'),
    mode    => '0644',
    require => Package['nagios4'],
    notify  => Service['nagios4'],
  }

  service { 'apache2':
    ensure   => running,
    enable   => true,
    provider => $svc_provider,
    require  => Package['apache2'],
  }

  service { 'nagios4':
    ensure   => running,
    enable   => true,
    provider => $svc_provider,
    require  => [Package['nagios4'], File['/etc/nagios4/conf.d/portal_host.cfg']],
  }
}
````

## `puppet/modules/nagios_server/templates/portal_host.cfg.erb`

````text
# Managed by Puppet - Nagios 4 Monitoring & Alerting Config for University Result Portal

define command {
    command_name    check_nrpe_portal
    command_line    /usr/lib/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
}

define command {
    command_name    notify-service-by-webhook
    command_line    /usr/local/bin/notify_webhook.sh "[Nagios $NOTIFICATIONTYPE$] $HOSTNAME$ / $SERVICEDESC$ is $SERVICESTATE$ - $SERVICEOUTPUT$"
}

define command {
    command_name    notify-host-by-webhook
    command_line    /usr/local/bin/notify_webhook.sh "[Nagios $NOTIFICATIONTYPE$] Host $HOSTNAME$ is $HOSTSTATE$ - $HOSTOUTPUT$"
}

define contact {
    contact_name                    university-it-admin
    alias                           University IT Admin
    service_notification_period     24x7
    host_notification_period        24x7
    service_notification_options    w,u,c,r
    host_notification_options       d,u,r
    service_notification_commands   notify-service-by-email,notify-service-by-webhook
    host_notification_commands      notify-host-by-email,notify-host-by-webhook
    email                           <%= @admin_email %>
}

define host {
    use                     generic-host
    host_name               university-result-portal
    alias                   University Student Result Portal
    address                 <%= @portal_ip %>
    contacts                university-it-admin
    max_check_attempts      3
    check_period            24x7
    notification_interval   15
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal HTTP Availability
    contacts                university-it-admin
    check_command           check_http!-u /health.html -e 200
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal HTTPS SSL Endpoint
    contacts                university-it-admin
    check_command           check_http!-S -p 443 -u /health.html
    check_interval          2
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal RAM Usage
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_ram
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal Server Load
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_load
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal Root Disk Usage
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_disk
    check_interval          2
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Nginx Web Process
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_nginx
    check_interval          1
    retry_interval          1
}
````

## `nagios/portal_host.cfg`

````text
# Reference Nagios 4 Configuration for University Student Result Portal
# (Deployed automatically to /etc/nagios4/conf.d/portal_host.cfg by Puppet)

define command {
    command_name    check_nrpe_portal
    command_line    /usr/lib/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -c $ARG1$
}

define command {
    command_name    notify-service-by-webhook
    command_line    /usr/local/bin/notify_webhook.sh "[Nagios $NOTIFICATIONTYPE$] $HOSTNAME$ / $SERVICEDESC$ is $SERVICESTATE$ - $SERVICEOUTPUT$"
}

define command {
    command_name    notify-host-by-webhook
    command_line    /usr/local/bin/notify_webhook.sh "[Nagios $NOTIFICATIONTYPE$] Host $HOSTNAME$ is $HOSTSTATE$ - $HOSTOUTPUT$"
}

define contact {
    contact_name                    university-it-admin
    alias                           University IT Admin
    service_notification_period     24x7
    host_notification_period        24x7
    service_notification_options    w,u,c,r
    host_notification_options       d,u,r
    service_notification_commands   notify-service-by-email,notify-service-by-webhook
    host_notification_commands      notify-host-by-email,notify-host-by-webhook
    email                           admin@university.local
}

define host {
    use                     generic-host
    host_name               university-result-portal
    alias                   University Student Result Portal
    address                 <PORTAL_SERVER_PRIVATE_IP>
    contacts                university-it-admin
    max_check_attempts      3
    check_period            24x7
    notification_interval   15
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal HTTP Availability
    contacts                university-it-admin
    check_command           check_http!-u /health.html -e 200
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal HTTPS SSL Endpoint
    contacts                university-it-admin
    check_command           check_http!-S -p 443 -u /health.html
    check_interval          2
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal RAM Usage
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_ram
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal Server Load
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_load
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Portal Root Disk Usage
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_disk
    check_interval          2
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               university-result-portal
    service_description     Nginx Web Process
    contacts                university-it-admin
    check_command           check_nrpe_portal!check_portal_nginx
    check_interval          1
    retry_interval          1
}
````

## `portal-app/index.html`

````html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>University Exam & Result Portal</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --accent: #2563eb;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --ok: #15803d;
      --err: #b91c1c;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); }
    header {
      background: var(--primary);
      color: #fff;
      padding: 1.25rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
    }
    header h1 { margin: 0; font-size: 1.35rem; }
    .badge {
      background: rgba(255,255,255,0.16);
      padding: 0.35rem 0.75rem;
      border-radius: 999px;
      font-size: 0.85rem;
    }
    main {
      max-width: 820px;
      margin: 2rem auto;
      padding: 0 1rem;
    }
    .tabs {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 1rem;
    }
    .tab-btn {
      background: #e2e8f0;
      color: var(--text);
      border: none;
      padding: 0.65rem 1.1rem;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
    .tab-btn.active {
      background: var(--accent);
      color: #fff;
    }
    .card {
      background: var(--card);
      border-radius: 12px;
      padding: 1.75rem;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
      margin-bottom: 1.5rem;
    }
    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr auto;
      gap: 0.75rem;
      margin-top: 1rem;
    }
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.75rem;
      margin-top: 0.75rem;
    }
    @media (max-width: 640px) {
      .form-row, .grid-2 { grid-template-columns: 1fr; }
    }
    input, select, textarea, button {
      padding: 0.7rem 0.9rem;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 0.95rem;
    }
    textarea { width: 100%; min-height: 110px; font-family: monospace; margin-top: 0.5rem; }
    button {
      background: var(--accent);
      color: #fff;
      border: none;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: #1d4ed8; }
    button.secondary { background: #475569; }
    button.secondary:hover { background: #334155; }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 1rem;
    }
    th, td {
      text-align: left;
      padding: 0.65rem 0.75rem;
      border-bottom: 1px solid #e2e8f0;
    }
    th { color: var(--muted); font-size: 0.85rem; text-transform: uppercase; }
    .status-pass { color: var(--ok); font-weight: 700; }
    .status-fail { color: var(--err); font-weight: 700; }
    .hint { color: var(--muted); font-size: 0.88rem; margin-top: 0.6rem; }
    .actions { display: flex; gap: 0.6rem; flex-wrap: wrap; margin-top: 0.9rem; }
    .msg { margin-top: 0.75rem; font-size: 0.92rem; font-weight: 600; color: var(--ok); }
    .email-row {
      display: flex;
      gap: 0.6rem;
      flex-wrap: wrap;
      margin-top: 1rem;
      padding-top: 1rem;
      border-top: 1px solid #e2e8f0;
      align-items: center;
    }
    .email-row input { flex: 1; min-width: 210px; }
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.75rem;
      margin-bottom: 1.25rem;
    }
    @media (max-width: 720px) {
      .kpi-grid { grid-template-columns: repeat(2, 1fr); }
    }
    .kpi-box {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      padding: 1rem;
    }
    .kpi-label { font-size: 0.8rem; color: var(--muted); text-transform: uppercase; font-weight: 600; }
    .kpi-val { font-size: 1.45rem; font-weight: 700; color: var(--primary); margin-top: 0.25rem; }
    .kpi-sub { font-size: 0.8rem; color: var(--muted); margin-top: 0.2rem; }
    .bar-track {
      width: 100%;
      height: 10px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 0.3rem;
    }
    .bar-fill { height: 100%; background: var(--accent); border-radius: 999px; }
    .dash-top { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 1rem; }
    .btn-sm { padding: 0.35rem 0.65rem; font-size: 0.82rem; border-radius: 6px; }
    .print-only { display: none; }
    @page { size: A4; margin: 16mm; }
    @media print {
      body { background: #fff; }
      header { background: #fff !important; color: #0f172a !important; border-bottom: 2px solid #1e3a8a; padding: 0 0 0.75rem 0; }
      .badge, .tabs, #searchBox, .no-print { display: none !important; }
      main { max-width: 100%; margin: 0; padding: 0; }
      .card { box-shadow: none; border: 1px solid #cbd5e1; padding: 1.25rem; margin-top: 1rem; }
      .print-only { display: block; margin-top: 1.5rem; color: #475569; font-size: 0.85rem; }
    }
  </style>
</head>
<body>
  <header>
    <h1>University Exam &amp; Result Portal</h1>
    <span class="badge">Managed by Terraform â€¢ Puppet â€¢ Nagios</span>
  </header>

  <main>
    <div class="tabs">
      <button id="tabSearch" class="tab-btn active" type="button">Check Student Result</button>
      <button id="tabDashboard" class="tab-btn" type="button">Class Dashboard</button>
      <button id="tabAdmin" class="tab-btn" type="button">Add / Upload Class Marks</button>
    </div>

    <!-- Student Result Lookup View -->
    <div id="searchView">
      <section id="searchBox" class="card">
        <h2 style="margin-top:0;">Check Semester Results</h2>
        <p style="color:var(--muted); margin-top:0.25rem;">
          Enter your university roll number and semester to view published marks.
        </p>

        <form id="resultForm" class="form-row">
          <input id="rollInput" type="text" placeholder="Roll No (e.g. 21 or CS202601)" required />
          <select id="semInput">
            <option value="Sem-6">Semester 6</option>
            <option value="Sem-5">Semester 5</option>
            <option value="Sem-4">Semester 4</option>
            <option value="Sem-3">Semester 3</option>
            <option value="Sem-2">Semester 2</option>
            <option value="Sem-1">Semester 1</option>
          </select>
          <button type="submit">View Result</button>
        </form>
        <p id="availableRolls" class="hint">Loading student records...</p>
      </section>

      <section id="resultCard" class="card" style="display:none;">
        <h3 id="studentMeta" style="margin-top:0;"></h3>
        <table>
          <thead>
            <tr>
              <th>Subject</th>
              <th>Marks</th>
              <th>Grade</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody id="marksBody"></tbody>
        </table>
        <p id="sgpaLine" style="font-weight:700; margin-bottom:0;"></p>
        <p id="printTimestamp" class="print-only"></p>

        <div id="resultActions" class="email-row no-print" style="display:none;">
          <button id="printPdfBtn" type="button">Download / Print Marksheet (A4 PDF)</button>
          <input id="studentEmailInput" type="email" placeholder="Enter email to receive marks (e.g. student@gmail.com)" />
          <button id="emailMarksBtn" class="secondary" type="button">Send Marks to Email</button>
        </div>
        <p id="emailStatusMsg" class="msg no-print"></p>
      </section>
    </div>

    <!-- Class Statistics & Portal Health Dashboard View -->
    <div id="dashboardView" style="display:none;">
      <section class="card">
        <div class="dash-top">
          <div>
            <h2 style="margin:0;">Class Result Analytics Dashboard</h2>
            <p class="hint" style="margin:0.2rem 0 0 0;">Live pass percentage, toppers, and subject-wise averages</p>
          </div>
          <select id="dashSemFilter">
            <option value="ALL">All Semesters</option>
            <option value="Sem-6">Semester 6</option>
            <option value="Sem-5">Semester 5</option>
            <option value="Sem-4">Semester 4</option>
            <option value="Sem-3">Semester 3</option>
            <option value="Sem-2">Semester 2</option>
            <option value="Sem-1">Semester 1</option>
          </select>
        </div>

        <div class="kpi-grid">
          <div class="kpi-box">
            <div class="kpi-label">Total Students</div>
            <div id="kpiStudents" class="kpi-val">0</div>
            <div id="kpiResultsCount" class="kpi-sub">0 result records</div>
          </div>
          <div class="kpi-box">
            <div class="kpi-label">Pass Percentage</div>
            <div id="kpiPassPct" class="kpi-val">0%</div>
            <div id="kpiPassSub" class="kpi-sub">0 passed</div>
          </div>
          <div class="kpi-box">
            <div class="kpi-label">Highest SGPA</div>
            <div id="kpiTopSgpa" class="kpi-val">-</div>
            <div id="kpiTopperName" class="kpi-sub">-</div>
          </div>
          <div class="kpi-box">
            <div class="kpi-label">Average SGPA</div>
            <div id="kpiAvgSgpa" class="kpi-val">-</div>
            <div class="kpi-sub">Class mean</div>
          </div>
        </div>

        <h3 style="margin-bottom:0.5rem;">Class Leaderboard</h3>
        <table>
          <thead>
            <tr>
              <th>Rank</th>
              <th>Roll No</th>
              <th>Name</th>
              <th>Semester</th>
              <th>SGPA</th>
              <th>Status</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody id="leaderboardBody"></tbody>
        </table>
      </section>

      <section class="card">
        <h3 style="margin-top:0;">Subject-Wise Performance</h3>
        <div id="subjectStatsContainer"></div>
      </section>

      <section class="card">
        <div class="dash-top" style="margin-bottom:0.5rem;">
          <h3 style="margin:0;">Portal &amp; Nagios Monitoring Status</h3>
          <button id="refreshHealthBtn" class="secondary btn-sm" type="button">Check Live Health</button>
        </div>
        <p id="liveHealthStatus" class="hint" style="margin-top:0.25rem;">Checking /health.html...</p>
        <p class="hint" style="margin-bottom:0;">
          Nagios Checks Configured: <strong>HTTP (/health.html)</strong> â€¢ <strong>HTTPS SSL</strong> â€¢ <strong>RAM (&gt;85% Critical Alert)</strong> â€¢ <strong>CPU Load</strong> â€¢ <strong>Disk</strong> â€¢ <strong>Nginx Process</strong>
        </p>
      </section>
    </div>

    <!-- Teacher / Admin Class Marks Entry & CSV Upload View -->
    <div id="adminView" style="display:none;">
      <section class="card">
        <h2 style="margin-top:0;">Add Single Student Marks</h2>
        <form id="addStudentForm">
          <div class="grid-2">
            <input id="addRoll" type="text" placeholder="Roll No (e.g. 21)" required />
            <input id="addName" type="text" placeholder="Student Name" required />
            <input id="addBranch" type="text" placeholder="Branch (e.g. Computer Science)" required />
            <select id="addSem">
              <option value="Sem-6">Semester 6</option>
              <option value="Sem-5">Semester 5</option>
              <option value="Sem-4">Semester 4</option>
              <option value="Sem-3">Semester 3</option>
              <option value="Sem-2">Semester 2</option>
              <option value="Sem-1">Semester 1</option>
            </select>
          </div>
          <label class="hint" style="display:block; margin-top:0.9rem;">
            Subjects &amp; Marks (one per line as <code>Subject Name, Marks</code>):
          </label>
          <textarea id="addSubjects" placeholder="Cloud Computing & DevOps, 88&#10;Distributed Systems, 82&#10;Computer Networks, 79" required></textarea>
          <div class="actions">
            <button type="submit">Save Student Result</button>
          </div>
          <p id="singleSaveMsg" class="msg"></p>
        </form>
      </section>

      <section class="card">
        <h2 style="margin-top:0;">Bulk Upload Entire Class (CSV)</h2>
        <p class="hint" style="margin-top:0;">
          Upload a <code>.csv</code> file exported from Excel with columns:
          <code>RollNo,Name,Branch,Semester,Subject,Marks</code>
        </p>
        <input id="csvFileInput" type="file" accept=".csv,text/csv" />
        <div class="actions">
          <button id="downloadSampleCsv" class="secondary" type="button">Download Sample CSV</button>
          <button id="exportJsonBtn" class="secondary" type="button">Export students.json</button>
        </div>
        <p id="csvStatusMsg" class="msg"></p>
      </section>
    </div>
  </main>

  <script>
    const STORAGE_KEY = "university_portal_custom_students_v1";
    const FALLBACK_DATA = {
      "CS202601": {
        name: "Aarav Sharma",
        branch: "Computer Science",
        semesters: {
          "Sem-6": {
            subjects: [
              { name: "Cloud Computing & DevOps", marks: 91 },
              { name: "Distributed Systems", marks: 86 },
              { name: "Computer Networks", marks: 84 }
            ]
          }
        }
      }
    };

    let baseStudents = {};
    let allStudents = {};

    function computeGrade(marks) {
      if (marks >= 90) return { grade: "O", status: "PASS" };
      if (marks >= 80) return { grade: "A+", status: "PASS" };
      if (marks >= 70) return { grade: "A", status: "PASS" };
      if (marks >= 60) return { grade: "B+", status: "PASS" };
      if (marks >= 50) return { grade: "B", status: "PASS" };
      if (marks >= 40) return { grade: "C", status: "PASS" };
      return { grade: "F", status: "FAIL" };
    }

    function computeSgpa(subjects) {
      if (!subjects.length) return "0.0 / 10";
      const avg = subjects.reduce((sum, s) => sum + Number(s.marks || 0), 0) / subjects.length;
      return `${(avg / 10).toFixed(2)} / 10`;
    }

    function loadCustomStudents() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
      } catch {
        return {};
      }
    }

    function saveCustomStudents(custom) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(custom));
    }

    function mergeStudents() {
      const custom = loadCustomStudents();
      allStudents = JSON.parse(JSON.stringify(baseStudents));
      for (const [roll, info] of Object.entries(custom)) {
        if (!allStudents[roll]) {
          allStudents[roll] = info;
        } else {
          allStudents[roll].name = info.name || allStudents[roll].name;
          allStudents[roll].branch = info.branch || allStudents[roll].branch;
          allStudents[roll].semesters = {
            ...(allStudents[roll].semesters || {}),
            ...(info.semesters || {})
          };
        }
      }
      const rolls = Object.keys(allStudents);
      document.getElementById("availableRolls").innerHTML =
        `Available Roll Numbers (${rolls.length}): <strong>${rolls.slice(0, 10).join(", ")}${rolls.length > 10 ? " ..." : ""}</strong>`;
      renderDashboard();
    }

    async function initData() {
      try {
        const res = await fetch("./students.json", { cache: "no-store" });
        if (!res.ok) throw new Error("Failed to load students.json");
        baseStudents = await res.json();
      } catch {
        baseStudents = FALLBACK_DATA;
      }
      mergeStudents();
    }

    // Tabs
    const tabSearch = document.getElementById("tabSearch");
    const tabDashboard = document.getElementById("tabDashboard");
    const tabAdmin = document.getElementById("tabAdmin");
    const searchView = document.getElementById("searchView");
    const dashboardView = document.getElementById("dashboardView");
    const adminView = document.getElementById("adminView");

    function switchTab(activeName) {
      tabSearch.classList.toggle("active", activeName === "search");
      tabDashboard.classList.toggle("active", activeName === "dashboard");
      tabAdmin.classList.toggle("active", activeName === "admin");
      searchView.style.display = activeName === "search" ? "block" : "none";
      dashboardView.style.display = activeName === "dashboard" ? "block" : "none";
      adminView.style.display = activeName === "admin" ? "block" : "none";
      if (activeName === "dashboard") {
        renderDashboard();
        checkPortalHealth();
      }
    }

    tabSearch.addEventListener("click", () => switchTab("search"));
    tabDashboard.addEventListener("click", () => switchTab("dashboard"));
    tabAdmin.addEventListener("click", () => switchTab("admin"));

    function renderDashboard() {
      const semFilter = document.getElementById("dashSemFilter").value;
      const entries = [];
      const subjectMap = {};
      const distinctStudents = new Set();

      for (const [roll, info] of Object.entries(allStudents)) {
        const sems = info.semesters || {};
        for (const [semName, semData] of Object.entries(sems)) {
          if (semFilter !== "ALL" && semName !== semFilter) continue;
          const subjects = semData.subjects || [];
          if (!subjects.length) continue;

          distinctStudents.add(roll);
          let allPassed = true;
          let sum = 0;
          subjects.forEach((s) => {
            const m = Number(s.marks || 0);
            sum += m;
            if (m < 40) allPassed = false;
            if (!subjectMap[s.name]) subjectMap[s.name] = { total: 0, count: 0, passed: 0 };
            subjectMap[s.name].total += m;
            subjectMap[s.name].count += 1;
            if (m >= 40) subjectMap[s.name].passed += 1;
          });

          const sgpaNum = Number(((sum / subjects.length) / 10).toFixed(2));
          entries.push({
            roll,
            name: info.name || roll,
            semester: semName,
            sgpa: sgpaNum,
            status: allPassed ? "PASS" : "FAIL"
          });
        }
      }

      entries.sort((a, b) => b.sgpa - a.sgpa);
      const passedCount = entries.filter((e) => e.status === "PASS").length;
      const passPct = entries.length ? Math.round((passedCount / entries.length) * 100) : 0;
      const avgSgpa = entries.length
        ? (entries.reduce((acc, e) => acc + e.sgpa, 0) / entries.length).toFixed(2)
        : "-";

      document.getElementById("kpiStudents").textContent = distinctStudents.size;
      document.getElementById("kpiResultsCount").textContent = `${entries.length} result record(s)`;
      document.getElementById("kpiPassPct").textContent = `${passPct}%`;
      document.getElementById("kpiPassSub").textContent = `${passedCount} of ${entries.length} passed`;
      document.getElementById("kpiTopSgpa").textContent = entries.length ? `${entries[0].sgpa}` : "-";
      document.getElementById("kpiTopperName").textContent = entries.length
        ? `${entries[0].name} (${entries[0].roll})`
        : "-";
      document.getElementById("kpiAvgSgpa").textContent = avgSgpa;

      const lbBody = document.getElementById("leaderboardBody");
      lbBody.innerHTML = "";
      if (!entries.length) {
        lbBody.innerHTML = `<tr><td colspan="7" style="color:var(--muted);">No records found for selected filter.</td></tr>`;
      } else {
        entries.forEach((e, idx) => {
          const tr = document.createElement("tr");
          tr.innerHTML = `
            <td>#${idx + 1}</td>
            <td><strong>${e.roll}</strong></td>
            <td>${e.name}</td>
            <td>${e.semester}</td>
            <td>${e.sgpa}</td>
            <td class="${e.status === "PASS" ? "status-pass" : "status-fail"}">${e.status}</td>
            <td><button type="button" class="btn-sm" data-roll="${e.roll}" data-sem="${e.semester}">View</button></td>
          `;
          tr.querySelector("button").addEventListener("click", () => {
            document.getElementById("rollInput").value = e.roll;
            document.getElementById("semInput").value = e.semester;
            switchTab("search");
            document.getElementById("resultForm").dispatchEvent(new Event("submit"));
          });
          lbBody.appendChild(tr);
        });
      }

      const subBox = document.getElementById("subjectStatsContainer");
      subBox.innerHTML = "";
      const subEntries = Object.entries(subjectMap);
      if (!subEntries.length) {
        subBox.innerHTML = `<p class="hint">No subject data available.</p>`;
      } else {
        subEntries.forEach(([subName, stat]) => {
          const avg = Math.round(stat.total / stat.count);
          const pRate = Math.round((stat.passed / stat.count) * 100);
          const div = document.createElement("div");
          div.style.marginBottom = "0.85rem";
          div.innerHTML = `
            <div style="display:flex; justify-content:space-between; font-size:0.9rem;">
              <strong>${subName}</strong>
              <span>Avg: ${avg}% â€¢ Pass: ${pRate}% (${stat.passed}/${stat.count})</span>
            </div>
            <div class="bar-track"><div class="bar-fill" style="width:${avg}%;"></div></div>
          `;
          subBox.appendChild(div);
        });
      }
    }

    async function checkPortalHealth() {
      const el = document.getElementById("liveHealthStatus");
      const t0 = performance.now();
      try {
        const res = await fetch("./health.html", { cache: "no-store" });
        const ms = Math.round(performance.now() - t0);
        const text = (await res.text()).trim();
        el.innerHTML = `<span class="status-pass">HTTP ${res.status} (${ms} ms)</span> â€” ${text}`;
      } catch {
        el.innerHTML = `<span class="status-fail">CRITICAL</span> â€” Unable to reach /health.html`;
      }
    }

    document.getElementById("dashSemFilter").addEventListener("change", renderDashboard);
    document.getElementById("refreshHealthBtn").addEventListener("click", checkPortalHealth);

    let currentDisplayedResult = null;

    // Search result
    document.getElementById("resultForm").addEventListener("submit", function (e) {
      e.preventDefault();
      const roll = document.getElementById("rollInput").value.trim().toUpperCase();
      const sem = document.getElementById("semInput").value;
      const card = document.getElementById("resultCard");
      const meta = document.getElementById("studentMeta");
      const body = document.getElementById("marksBody");
      const sgpa = document.getElementById("sgpaLine");
      const resultActions = document.getElementById("resultActions");
      const emailMsg = document.getElementById("emailStatusMsg");

      const student = allStudents[roll];
      const semRecord = student && student.semesters ? student.semesters[sem] : null;
      card.style.display = "block";
      body.innerHTML = "";
      emailMsg.textContent = "";

      if (!student || !semRecord) {
        currentDisplayedResult = null;
        resultActions.style.display = "none";
        meta.textContent = `No record found for Roll No: ${roll} (${sem})`;
        sgpa.textContent = "";
        return;
      }

      const sgpaText = computeSgpa(semRecord.subjects);
      const enrichedSubjects = semRecord.subjects.map((s) => {
        const { grade, status } = computeGrade(Number(s.marks));
        return { name: s.name, marks: Number(s.marks), grade, status };
      });

      currentDisplayedResult = {
        roll,
        name: student.name,
        branch: student.branch,
        semester: sem,
        sgpa: sgpaText,
        subjects: enrichedSubjects
      };

      meta.textContent = `${student.name} â€¢ ${roll} â€¢ ${student.branch} (${sem})`;
      enrichedSubjects.forEach((s) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${s.name}</td>
          <td>${s.marks}</td>
          <td>${s.grade}</td>
          <td class="${s.status === "PASS" ? "status-pass" : "status-fail"}">${s.status}</td>
        `;
        body.appendChild(tr);
      });
      sgpa.textContent = `SGPA: ${sgpaText}`;
      document.getElementById("printTimestamp").textContent =
        `Official Provisional Statement of Marks â€¢ Generated on ${new Date().toLocaleString()}`;
      resultActions.style.display = "flex";
    });

    // Print / Save as A4 PDF
    document.getElementById("printPdfBtn").addEventListener("click", () => {
      window.print();
    });

    // Send marksheet to email (uses /api/email-result if available, else opens pre-filled mailto draft)
    document.getElementById("emailMarksBtn").addEventListener("click", async () => {
      if (!currentDisplayedResult) return;
      const toEmail = document.getElementById("studentEmailInput").value.trim();
      const msgEl = document.getElementById("emailStatusMsg");
      if (!toEmail || !toEmail.includes("@")) {
        msgEl.style.color = "var(--err)";
        msgEl.textContent = "Please enter a valid email address.";
        return;
      }

      msgEl.style.color = "var(--muted)";
      msgEl.textContent = "Sending marksheet...";

      const r = currentDisplayedResult;
      const subjectLine = `University Result: ${r.name} (${r.roll} - ${r.semester})`;
      const textBody = [
        `University Exam & Result Portal`,
        `Student: ${r.name} | Roll No: ${r.roll} | Branch: ${r.branch} | Semester: ${r.semester}`,
        ``,
        ...r.subjects.map((s) => `- ${s.name}: ${s.marks} (${s.grade} - ${s.status})`),
        ``,
        `SGPA: ${r.sgpa}`
      ].join("\n");

      try {
        const res = await fetch("/api/email-result", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ to: toEmail, result: r })
        });
        const data = await res.json();
        if (res.ok && data.sent) {
          msgEl.style.color = "var(--ok)";
          msgEl.textContent = `Marksheet emailed successfully to ${toEmail}!`;
          return;
        }
        msgEl.style.color = "var(--muted)";
        msgEl.textContent = (data.message || "SMTP not configured; opening your email app with pre-filled marks...");
      } catch {
        msgEl.style.color = "var(--muted)";
        msgEl.textContent = "Opening your email app with pre-filled marks...";
      }

      window.location.href = `mailto:${encodeURIComponent(toEmail)}?subject=${encodeURIComponent(subjectLine)}&body=${encodeURIComponent(textBody)}`;
    });

    // Add single student
    document.getElementById("addStudentForm").addEventListener("submit", function (e) {
      e.preventDefault();
      const roll = document.getElementById("addRoll").value.trim().toUpperCase();
      const name = document.getElementById("addName").value.trim();
      const branch = document.getElementById("addBranch").value.trim();
      const sem = document.getElementById("addSem").value;
      const lines = document.getElementById("addSubjects").value.trim().split(/\r?\n/);

      const subjects = [];
      for (const line of lines) {
        const match = line.trim().match(/^(.+?)\s*(?:,|:|-|\s)\s*(\d+(?:\.\d+)?)$/);
        if (match) {
          const subName = match[1].trim();
          const marks = Number(match[2]);
          if (subName && !Number.isNaN(marks)) {
            subjects.push({ name: subName, marks });
          }
        }
      }

      if (!subjects.length) {
        document.getElementById("singleSaveMsg").textContent = "Invalid format. Enter one subject and marks per line, e.g.: Maths, 85";
        return;
      }

      const custom = loadCustomStudents();
      if (!custom[roll]) custom[roll] = { name, branch, semesters: {} };
      custom[roll].name = name;
      custom[roll].branch = branch;
      custom[roll].semesters[sem] = { subjects };
      saveCustomStudents(custom);
      mergeStudents();

      document.getElementById("singleSaveMsg").textContent = `Saved result for Roll No ${roll} (${sem}). Switch to "Check Student Result" to view it.`;
      e.target.reset();
    });

    // Bulk CSV upload
    document.getElementById("csvFileInput").addEventListener("change", function (e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (evt) {
        const rows = evt.target.result.trim().split(/\r?\n/);
        const custom = loadCustomStudents();
        let importedRows = 0;

        rows.forEach((row, idx) => {
          if (!row.trim()) return;
          const cols = row.split(",").map((c) => c.trim());
          if (idx === 0 && cols[0].toLowerCase() === "rollno") return;
          if (cols.length < 6) return;

          const [rollRaw, name, branch, sem, subject, marksRaw] = cols;
          const roll = rollRaw.toUpperCase();
          const marks = Number(marksRaw);
          if (!roll || Number.isNaN(marks)) return;

          if (!custom[roll]) custom[roll] = { name, branch, semesters: {} };
          custom[roll].name = name;
          custom[roll].branch = branch;
          if (!custom[roll].semesters[sem]) custom[roll].semesters[sem] = { subjects: [] };
          custom[roll].semesters[sem].subjects.push({ name: subject, marks });
          importedRows++;
        });

        saveCustomStudents(custom);
        mergeStudents();
        document.getElementById("csvStatusMsg").textContent = `Imported ${importedRows} subject rows successfully!`;
      };
      reader.readAsText(file);
    });

    // Sample CSV download
    document.getElementById("downloadSampleCsv").addEventListener("click", () => {
      const csv = [
        "RollNo,Name,Branch,Semester,Subject,Marks",
        "21,Divya Kumari,Computer Science,Sem-6,Cloud Computing & DevOps,92",
        "21,Divya Kumari,Computer Science,Sem-6,Distributed Systems,88",
        "21,Divya Kumari,Computer Science,Sem-6,Computer Networks,85",
        "22,Ankit Raj,Computer Science,Sem-6,Cloud Computing & DevOps,78",
        "22,Ankit Raj,Computer Science,Sem-6,Distributed Systems,81"
      ].join("\n");
      const blob = new Blob([csv], { type: "text/csv" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "class_marks_sample.csv";
      a.click();
    });

    // Export combined students.json
    document.getElementById("exportJsonBtn").addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(allStudents, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "students.json";
      a.click();
    });

    initData();
  </script>
</body>
</html>
````

## `portal-app/students.json`

````json
{
  "CS202601": {
    "name": "Aarav Sharma",
    "branch": "Computer Science",
    "semesters": {
      "Sem-6": {
        "subjects": [
          { "name": "Cloud Computing & DevOps", "marks": 91 },
          { "name": "Distributed Systems", "marks": 86 },
          { "name": "Computer Networks", "marks": 84 }
        ]
      }
    }
  },
  "CS202602": {
    "name": "Priya Verma",
    "branch": "Computer Science",
    "semesters": {
      "Sem-6": {
        "subjects": [
          { "name": "Cloud Computing & DevOps", "marks": 95 },
          { "name": "Distributed Systems", "marks": 90 },
          { "name": "Computer Networks", "marks": 89 }
        ]
      }
    }
  },
  "EC202610": {
    "name": "Rohan Mehta",
    "branch": "Electronics & Comm.",
    "semesters": {
      "Sem-6": {
        "subjects": [
          { "name": "Embedded Systems", "marks": 79 },
          { "name": "Digital Signal Processing", "marks": 74 },
          { "name": "VLSI Design", "marks": 81 }
        ]
      }
    }
  }
}
````

## `portal-app/health.html`

````html
OK - University Result Portal Healthy
````

## `portal-app/server.py`

````python
#!/usr/bin/env python3
"""
Lightweight HTTP server for the University Exam & Result Portal.
Serves static files from portal-app/ and provides POST /api/email-result
using Python's built-in smtplib when SMTP environment variables are set.
"""

from email.message import EmailMessage
from functools import partial
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
import json
import os
import smtplib

APP_DIR = os.path.dirname(os.path.abspath(__file__))


def send_marksheet_smtp(to_email: str, result: dict) -> tuple[bool, str]:
    smtp_host = os.getenv("SMTP_HOST", "smtp.gmail.com")
    smtp_port = int(os.getenv("SMTP_PORT", "587"))
    smtp_user = os.getenv("SMTP_USER", "")
    smtp_pass = os.getenv("SMTP_PASS", "")
    from_addr = os.getenv("SMTP_FROM", smtp_user)

    if not smtp_user or not smtp_pass:
        return False, "SMTP_USER / SMTP_PASS not set; opening pre-filled email draft."

    subjects = result.get("subjects", [])
    lines = [
        "University Exam & Result Portal",
        f"Student : {result.get('name', '')}",
        f"Roll No : {result.get('roll', '')}",
        f"Branch  : {result.get('branch', '')}",
        f"Semester: {result.get('semester', '')}",
        "",
        "Marks Statement:",
    ]
    for s in subjects:
        lines.append(f"  - {s.get('name')}: {s.get('marks')} ({s.get('grade')} - {s.get('status')})")
    lines.extend(["", f"SGPA: {result.get('sgpa', '')}"])

    msg = EmailMessage()
    msg["Subject"] = f"University Result: {result.get('name', '')} ({result.get('roll', '')} - {result.get('semester', '')})"
    msg["From"] = from_addr
    msg["To"] = to_email
    msg.set_content("\n".join(lines))

    with smtplib.SMTP(smtp_host, smtp_port, timeout=15) as server:
        server.starttls()
        server.login(smtp_user, smtp_pass)
        server.send_message(msg)

    return True, f"Sent to {to_email}"


class PortalHandler(SimpleHTTPRequestHandler):
    def do_POST(self):
        if self.path != "/api/email-result":
            self.send_error(404, "Endpoint not found")
            return

        length = int(self.headers.get("Content-Length", "0"))
        raw = self.rfile.read(length)
        try:
            payload = json.loads(raw.decode("utf-8"))
            to_email = str(payload.get("to", "")).strip()
            result = payload.get("result") or {}
            if not to_email or "@" not in to_email:
                raise ValueError("Invalid email address")

            sent, message = send_marksheet_smtp(to_email, result)
            status_code = 200
            body = {"sent": sent, "message": message}
        except Exception as exc:
            status_code = 400
            body = {"sent": False, "message": str(exc)}

        encoded = json.dumps(body).encode("utf-8")
        self.send_response(status_code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(encoded)))
        self.end_headers()
        self.wfile.write(encoded)


if __name__ == "__main__":
    port = int(os.getenv("PORT", "8080"))
    handler = partial(PortalHandler, directory=APP_DIR)
    server = ThreadingHTTPServer(("0.0.0.0", port), handler)
    print(f"University Result Portal running at http://localhost:{port}")
    server.serve_forever()
````

