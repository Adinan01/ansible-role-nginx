# Ansible Role: Nginx

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

An Ansible role that automates the installation and configuration of the **Nginx** web server on Ubuntu/Debian systems, including service management and deployment of a custom web page.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Role Variables](#role-variables)
- [Requirements](#requirements)
- [Usage](#usage)
- [Verification](#verification)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)

---

## Overview

This role removes the manual work of setting up a web server. With a single command, it:

1. Installs Nginx using the APT package manager
2. Starts and enables the Nginx service
3. Deploys a custom `index.html` to the web root
4. Sets correct file ownership and permissions
5. Restarts Nginx automatically (via a handler) when content changes

## Features

- Idempotent: safe to run multiple times
- Configurable through variables
- Uses handlers for efficient service restarts
- Tested on Ubuntu running on AWS EC2

## Tech Stack

| Tool | Purpose |
|------|---------|
| Ansible | Configuration management and automation |
| Nginx | Web server |
| Ubuntu Linux | Target operating system |
| YAML | Playbooks and role definitions |
| AWS EC2 | Hosting environment |

## Project Structure

```text
ansible-role-nginx/
├── README.md
├── defaults/
│   └── main.yml        # Default variables
├── files/
│   └── index.html      # Custom web page
├── handlers/
│   └── main.yml        # Restart Nginx handler
├── tasks/
│   └── main.yml        # Main role tasks
├── tests/
│   ├── inventory       # Test inventory
│   └── test.yml        # Test playbook
└── vars/
    └── main.yml        # Role variables
```

## Role Variables

| Variable | Value | Description |
|----------|-------|-------------|
| `package_name` | `nginx` | Package to install |
| `service_name` | `nginx` | Service to manage |
| `file_src` | `index.html` | Source file in `files/` |
| `file_dest` | `/var/www/html/index.html` | Destination on the server |
| `file_owner` | `www-data` | Owner of the web page |
| `file_group` | `www-data` | Group of the web page |

## Requirements

- Ubuntu or Debian-based target system
- Ansible installed on the control node
- SSH access (for remote servers)
- sudo/root privileges

## Usage

**1. Clone the repository**

```bash
git clone https://github.com/Adinan01/ansible-role-nginx.git
```

**2. Move into the project directory**

```bash
cd ansible-role-nginx
```

**3. Update the inventory**

Edit `tests/inventory` with your server's IP address and SSH details.

**4. Run the playbook**

```bash
ansible-playbook -i tests/inventory tests/test.yml --become
```

## Verification

Check the Nginx service:

```bash
sudo systemctl status nginx
```

Check the web page:

```bash
curl http://localhost
```

On AWS EC2, open `http://<EC2_PUBLIC_IP>` in your browser. Make sure **port 80 (HTTP)** is allowed in the instance's Security Group.

## Learning Outcomes

- Understanding the Ansible role directory structure
- Automating package installation
- Managing Linux services
- Working with variables and handlers
- Deploying web content with Ansible
- Writing reusable infrastructure automation code

## Author

**Muhammad Adhinan** — Aspiring DevOps Engineer

[![GitHub](https://img.shields.io/badge/GitHub-Adinan01-181717?style=flat&logo=github)](https://github.com/Adinan01)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad_Adhinan-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/muhammad-adhinan-5107283aa/)

---

*Created as part of my hands-on DevOps and Ansible learning journey.*
