# 🔧 Ansible AWS Server Configuration

A complete Ansible project that automates the configuration of multiple AWS EC2 servers simultaneously. This project installs Nginx, configures web servers and deploys custom web pages using Jinja2 templates — all with a single command.

---

## 🏗️ Architecture
```
Ansible Control Node (Local Machine)
    ↓
SSH Connection
    ↓
EC2 Instance 1          EC2 Instance 2
(AnsibleServer1)        (AnsibleServer2)
    ↓                       ↓
Nginx Installed         Nginx Installed
    ↓                       ↓
Custom Web Page         Custom Web Page
Deployed ✅             Deployed ✅
```

---

## 🚀 Technologies Used

| Technology | Purpose |
|------------|---------|
| **Ansible** | Configuration management |
| **AWS EC2** | Cloud servers |
| **Nginx** | Web server |
| **Jinja2** | Dynamic templates |
| **SSH** | Secure server connection |
| **Terraform** | Infrastructure provisioning |

---

## 📁 Project Structure
```
ansible-aws/
├── host-inventory       # List of servers to configure
├── test.yml             # Ansible playbook
└── index.html.j2        # Jinja2 HTML template
```

---

## ⚙️ Prerequisites

- Ansible installed
- AWS CLI configured
- EC2 key pair (.pem file)
- EC2 instances running

---

## 🚀 How to Run

**1. Clone the repository:**
```bash
git clone https://github.com/vames1/ansible-aws.git
cd ansible-aws
```

**2. Update inventory with your EC2 IPs:**
```bash
nano host-inventory
```
```ini
[webserver]
ec2-1 ansible_host=YOUR_EC2_IP_1 ansible_user=ec2-user ansible_ssh_private_key_file=/path/to/key.pem instance_name="Instance 1"
ec2-2 ansible_host=YOUR_EC2_IP_2 ansible_user=ec2-user ansible_ssh_private_key_file=/path/to/key.pem instance_name="Instance 2"
```

**3. Test connectivity:**
```bash
ansible -i host-inventory webserver -m ping
```

**4. Run the playbook:**
```bash
ansible-playbook -i host-inventory test.yml
```

---

## 📋 What the Playbook Does

| Task | Description |
|------|-------------|
| **Enable EPEL repo** | Enables nginx package repository on Amazon Linux |
| **Install Nginx** | Installs Nginx web server |
| **Start Nginx** | Starts and enables Nginx on boot |
| **Deploy web page** | Deploys custom HTML page using Jinja2 template |

---

## 🌍 Jinja2 Template

The `index.html.j2` template dynamically generates different content for each server:
```html
<h1>Welcome to {{ instance_name }}!</h1>
<h2>{{ ansible_host }}</h2>
```

| Variable | Server 1 | Server 2 |
|----------|----------|----------|
| `instance_name` | Instance 1 | Instance 2 |
| `ansible_host` | 32.195.63.248 | 98.92.203.76 |

---

## 🌍 Key Features

- ✅ Configures multiple servers simultaneously
- ✅ Idempotent — safe to run multiple times
- ✅ Dynamic web pages with Jinja2 templates
- ✅ Amazon Linux compatible
- ✅ SSH key authentication
- ✅ Single command deployment

---

## 👨‍💻 Author

**Victor Oluwaseyi Akindiose**
Cloud Engineer | Lagos, Nigeria
- 🌍 Portfolio: https://vames1.github.io
- 📧 Email: victoroluwaseyi2018@gmail.com
- 🐙 GitHub: https://github.com/vames1
