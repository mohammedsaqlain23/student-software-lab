# Student Software Lab - DevOps Automation with Ansible

## Overview
This project demonstrates the power of **Ansible** for automating software installation and server setup.  
Students can use this lab to practice installing essential software on a remote server in an automated, repeatable way.

---

## Lab Goals
- Install **Vim** for text editing.
- Install and configure **Nginx** web server.
- Install **Docker** and ensure it is running.
- Install **Python3** and **pip3**.
- Learn to manage software installation through **Ansible roles**.

---

## Lab Setup

### Server Details
- **IP Address:** `10.4.4.56`
- **Username:** `user`
- **Password:** `tutor@9090`

---

## Prerequisites
- Ansible installed on the control machine.
- SSH access to the remote server.
- Basic knowledge of YAML and Ansible playbooks.

---

## Project Structure

student-software-lab/
├── ansible.cfg
├── inventory/
│ └── hosts.ini
├── playbooks/
│ └── install_software.yml
└── roles/
├── vim/
│ └── tasks/main.yml
├── nginx/
│ └── tasks/main.yml
├── docker/
│ └── tasks/main.yml
└── python/
└── tasks/main.yml



---

## How to Run the Lab

1. Navigate to the project folder:
```bash
cd student-software-lab


Run the Ansible playbook:

ansible-playbook -i inventory/hosts.ini playbooks/install_software.yml --ask-become-pass

