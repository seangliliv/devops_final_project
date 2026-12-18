# DevOps Final Project

## Overview

This repository contains my DevOps final project, focusing on cloud infrastructure automation, configuration management, CI/CD infrastructure, and Kubernetes cluster deployment.

The project demonstrates how to automate infrastructure provisioning on **Google Cloud Platform (GCP)** using **Ansible**, deploy essential DevOps tools, and prepare a Kubernetes environment using **Kubespray**.

The main objective is to reduce manual infrastructure configuration, improve deployment consistency, and establish a reusable DevOps environment.

## Project Architecture

This repository is divided into two main projects.

### Project One: DevOps Infrastructure Automation

Automates the provisioning and configuration of GCP virtual machines and deploys essential DevOps infrastructure.

**Technologies:**
- Google Cloud Platform (GCP)
- Ansible
- Just
- Jenkins
- SonarQube
- Nexus Repository
- Docker
- Nginx
- Certbot
- Portainer
- GitLab CLI (glab)
- Oh My Zsh

**Main objectives:**
- Automatically provision multiple GCP virtual machines.
- Configure infrastructure using Ansible playbooks.
- Deploy Jenkins for CI/CD automation.
- Deploy SonarQube for code quality analysis.
- Deploy Nexus Repository for artifact management.
- Install Docker for container management.
- Configure Nginx and Certbot for reverse proxy and SSL certificates.
- Deploy Portainer for Docker container management.

### Project Two: Kubernetes Infrastructure Automation

Automates GCP virtual machine provisioning and prepares a Kubernetes cluster using Ansible and Kubespray.

**Technologies:**
- Google Cloud Platform (GCP)
- Ansible
- Just
- Kubernetes
- Kubespray
- Docker / Container Runtime
- Linux
- SSH

**Main objectives:**
- Automate GCP virtual machine provisioning.
- Configure remote machines using Ansible.
- Automate the installation and preparation of Kubernetes infrastructure.
- Clone and configure Kubespray.
- Prepare a scalable Kubernetes cluster environment.
- Manage infrastructure through reusable Ansible playbooks.

## Repository Structure

```text
devops_final_project/
│
├── project_one/
│   ├── playbooks/
│   │   ├── softwares/
│   │   ├── tasks/
│   │   ├── templates/
│   │   ├── vars/
│   │   ├── create-machines-playbook.yml
│   │   ├── destroy-machine-playbook.yml
│   │   ├── setup-infra-machine1.yml
│   │   ├── setup-infra-machine2.yml
│   │   └── setup-infra-machine3.yml
│   │
│   ├── inventory.ini
│   ├── Justfile
│   ├── setup.sh
│   └── readme.md
│
├── project_two/
│   ├── domain-name/
│   ├── install_softwares/
│   ├── kubernetes/
│   ├── playbooks/
│   │   ├── tasks/
│   │   ├── templates/
│   │   ├── vars/
│   │   ├── create-machines-playbook.yml
│   │   ├── destroy-machine-playbook.yml
│   │   ├── kubespray-install-playbook.yml
│   │   └── setup-and-create-machine.yml
│   │
│   ├── inventory.ini
│   ├── Justfile
│   ├── setup-gcloud.sh
│   └── readme.md
│
└── README.md
```

## Prerequisites

Before starting, make sure you have the following tools installed on your local machine:

| Tool | Purpose |
|---|---|
| Linux / Ubuntu | Local automation environment |
| Google Cloud SDK | GCP authentication and management |
| Ansible | Infrastructure automation |
| Just | Command runner |
| Git | Source code management |
| SSH | Secure remote server access |

### 1. Install Ansible

```bash
sudo apt update
sudo apt install ansible -y
```

Verify installation:

```bash
ansible --version
ansible-playbook --version
```

### 2. Install Just

```bash
sudo snap install just --classic
```

Verify:

```bash
just --version
```

### 3. Install Google Cloud SDK

Install and configure the Google Cloud CLI following the official documentation:

https://cloud.google.com/sdk/docs/install

Authenticate with GCP:

```bash
gcloud auth login
```

Configure Application Default Credentials:

```bash
gcloud auth application-default login
```

Verify authentication:

```bash
gcloud auth list
```

### 4. Configure SSH Authentication

Generate an SSH key if you do not already have one:

```bash
ssh-keygen -t rsa -b 4096
```

Check your public key:

```bash
cat ~/.ssh/id_rsa.pub
```

Make sure the public key is configured for SSH access to your GCP virtual machines.

## Getting Started

### Clone Repository

```bash
git clone https://github.com/seangliliv/devops_final_project.git
```

Navigate into the project:

```bash
cd devops_final_project
```

# Project One: DevOps Infrastructure

Navigate to Project One:

```bash
cd project_one
```

### Configure Inventory

Update `inventory.ini` with your GCP virtual machine information.

Example:

```ini
[all:vars]
ansible_user=YOUR_USERNAME
ansible_ssh_private_key_file=~/.ssh/id_rsa

[masters]
machine01 ansible_host=YOUR_VM_PUBLIC_IP
machine02 ansible_host=YOUR_VM_PUBLIC_IP
machine03 ansible_host=YOUR_VM_PUBLIC_IP
```

Ensure that SSH connectivity is configured correctly.

### Available Commands

The project uses a Justfile to simplify Ansible playbook execution.

| Command | Description |
|---|---|
| `just create-machines` | Provision GCP virtual machines |
| `just destroy-vm` | Destroy provisioned virtual machines |
| `just set-jenkins` | Configure Jenkins infrastructure |
| `just set-sonarqube` | Configure SonarQube infrastructure |
| `just set-nexus` | Configure Nexus Repository infrastructure |
| `just set-all-machine` | Configure all three infrastructure machines |

### Deploy Infrastructure

Create virtual machines:

```bash
just create-machines
```

Configure Jenkins:

```bash
just set-jenkins
```

Configure SonarQube:

```bash
just set-sonarqube
```

Configure Nexus:

```bash
just set-nexus
```

Or configure all infrastructure machines:

```bash
just set-all-machine
```

# Project Two: Kubernetes Infrastructure

Navigate to Project Two:

```bash
cd project_two
```

### Configure Inventory

Update `inventory.ini` with your GCP virtual machine information.

Example:

```ini
[all:vars]
ansible_user=YOUR_USERNAME
ansible_ssh_private_key_file=~/.ssh/id_rsa

[masters]
master01 ansible_host=YOUR_VM_PUBLIC_IP
```

Make sure your GCP credentials and SSH access are configured before executing the playbooks.

### Available Commands

| Command | Description |
|---|---|
| `just install-just` | Install Just |
| `just install-ansible` | Install Ansible |
| `just install-all` | Install required local tools |
| `just create-machines` | Provision multiple GCP virtual machines |
| `just create-a-machine` | Provision an individual machine |
| `just destroy-vm` | Destroy virtual machines |
| `just clone-kubespray` | Clone Kubespray on the master machine |
| `just set-up` | Create a machine and clone Kubespray |
| `just main` | Execute the combined machine setup playbook |

### Step 1: Install Required Tools

```bash
just install-all
```

### Step 2: Configure GCP Authentication

```bash
./setup-gcloud.sh
```

### Step 3: Provision Infrastructure

```bash
just create-machines
```

### Step 4: Prepare Kubernetes Environment

Clone Kubespray:

```bash
just clone-kubespray
```

Alternatively, execute the combined setup:

```bash
just set-up
```

**Note:** Review the Ansible inventory, variables, GCP configuration, and SSH connectivity before running the automation.

## Infrastructure Management

This project uses Ansible playbooks to manage infrastructure throughout its lifecycle.

The automation process includes:

1. Infrastructure provisioning.
2. SSH connectivity configuration.
3. Software installation.
4. Infrastructure configuration.
5. Kubernetes environment preparation.
6. Infrastructure destruction when resources are no longer needed.

## Security Considerations

For security and production readiness:

- Never commit private SSH keys to GitHub.
- Never expose GCP service account credentials.
- Avoid storing passwords or API tokens directly in playbooks.
- Use Ansible Vault to encrypt sensitive variables.
- Restrict SSH access using appropriate GCP firewall rules.
- Avoid disabling SSH host key verification in production.
- Use IAM roles and least-privilege permissions.
- Monitor and update infrastructure regularly.

## Learning Outcomes

Through this project, I gained practical experience with:

- Cloud infrastructure provisioning using GCP.
- Infrastructure as Code (IaC).
- Configuration management using Ansible.
- Automation using Just.
- CI/CD infrastructure with Jenkins.
- Code quality management with SonarQube.
- Artifact management with Nexus Repository.
- Container management using Docker.
- Reverse proxy and SSL configuration using Nginx and Certbot.
- Kubernetes cluster preparation using Kubespray.
- Linux server administration and SSH configuration.

## Future Improvements

- Integrate Jenkins pipelines with GitHub.
- Implement automated code quality checks using SonarQube.
- Integrate Nexus into CI/CD pipelines.
- Deploy applications to Kubernetes automatically.
- Implement GitOps using Argo CD.
- Add Prometheus and Grafana for monitoring.
- Implement centralized logging.
- Improve infrastructure security and secrets management.
- Introduce Terraform for infrastructure provisioning.

## Author

**Seang Liliv**

DevOps | Cloud Infrastructure | Kubernetes | CI/CD | Automation

GitHub: https://github.com/seangliliv

---

*This repository is developed as a practical DevOps final project to demonstrate cloud infrastructure automation, CI/CD infrastructure deployment, and Kubernetes environment preparation.*
