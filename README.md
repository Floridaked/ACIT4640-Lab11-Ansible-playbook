# 4640-ansible-roles-lab
![alt text](image.png)

Infrastructure as Code lab provisioning AWS resources (VPC, subnet, security rules, EC2) with Terraform and configuring Redis (Rocky) and Nginx (Ubuntu) using Ansible roles and dynamic AWS EC2 inventory.

## Setup
1. Clone starter repository  
   git clone https://gitlab.com/cit_4640/4640-ansible-roles-lab.git
2. Create SSH key (Windows Git Bash / WSL example)  
   ssh-keygen -t ed25519 -f ~/.ssh/aws -C "4640-lab"
3. Import key to AWS (use provided script)  
   bash scripts/import_lab_key
4. Initialize & apply Terraform  
   cd terraform  
   terraform init  
   terraform apply
5. Capture output IPs: terraform output

## Tasks (Summary)
- Refactor original plays.yml into playbook.yml (completed).
- Split configuration into two roles: frontend (Nginx) and redis.
- Move templates/files into role directories.
- Use handlers to restart nginx when config or content changes.
- Add Ansible run commands here.
- Add screenshot of served HTML from Ubuntu frontend (server-img.jpg).

## Architecture
Terraform:
- provider.tf configures AWS provider (us-west-2).
- main.tf plus module terraform/modules/web-server/* provisions EC2 instances.
Outputs expose public IPs (redis, frontend).

Ansible:
- ansible.cfg sets dynamic inventory plugin (aws_ec2) and SSH key.
- inventory/aws_ec2.yml builds groups from EC2 tags.
- playbook.yml runs redis and frontend roles.
- roles/redis installs Redis (Rocky via dnf).
- roles/frontend installs Nginx, deploys template + config, handler restarts service.

## Ansible Roles (Structure)
roles/
  redis/
    tasks/main.yml
  frontend/
    tasks/main.yml
    templates/index.html.j2
    files/default.conf
    handlers/main.yml

## Dynamic Inventory
Plugin: amazon.aws.aws_ec2  
Groups produced (via tags):  
- server_role_frontend_server  
- server_role_redis_server  
- project_lab_week_11

## Running Configuration
From repository root:
```bash
# Terraform
cd terraform
terraform init
terraform apply
terraform output

# Ansible (after instances are ready)
cd ansible
ansible-playbook playbook.yml

# (Optional alternate conditional play)
ansible-playbook ../play.yml