# Self-Healing Server Monitoring and Automated Recovery System

## 📌 Project Overview

The **Self-Healing Server Monitoring and Automated Recovery System** is a DevOps-based project designed to automatically detect and recover from server service failures.

The project integrates AWS, Nagios, Puppet, Ansible, and Terraform to provide automated monitoring, configuration management, infrastructure management, and service recovery.

Nagios monitors Apache HTTP services on target EC2 instances. When a service failure reaches a HARD CRITICAL state, Nagios triggers an event handler that securely communicates with the Ansible server. Ansible then executes a recovery playbook to restore the Apache service automatically.

This reduces manual intervention, minimizes downtime, and improves server availability.

## 🎯 Objectives

- Automate server monitoring and service recovery.
- Detect Apache service failures using Nagios.
- Automatically recover failed services using Ansible.
- Maintain consistent configurations using Puppet.
- Manage AWS infrastructure using Terraform.
- Reduce manual intervention and improve server reliability.

## 🏗️ System Architecture

The project uses five EC2 instances, each assigned a specific responsibility.

| EC2 Instance | Role |
|---|---|
| EC2-1 | Nagios Monitoring Server |
| EC2-2 | Puppet Master |
| EC2-3 | Ansible Automation Server and Terraform |
| EC2-4 | Puppet Agent 1 and Apache Web Server |
| EC2-5 | Puppet Agent 2 and Apache Web Server |

### Architecture Diagram

```mermaid
flowchart TD
    A[AWS Cloud Infrastructure]
    A --> B[Nagios Monitoring Server]
    A --> C[Puppet Master]
    A --> D[Ansible Server]
    A --> E[Target Server 1]
    A --> F[Target Server 2]

    C --> E
    C --> F

    E --> G[Apache Service]
    F --> H[Apache Service]

    B --> G
    B --> H

    B -->|HARD CRITICAL Event Handler| D
    D -->|Ansible Recovery Playbook| E
    D -->|Ansible Recovery Playbook| F

    I[Terraform] --> A
```

## 🛠️ Tools and Technologies

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud-based virtual servers |
| Terraform | Infrastructure as Code and infrastructure management |
| Nagios | Server and Apache service monitoring |
| Puppet | Configuration management |
| Ansible | Automated service recovery |
| Apache2 | Web server monitored by Nagios |
| Ubuntu Linux | Operating system |
| Bash Scripting | Event handler and recovery integration |
| SSH | Secure communication between servers |
| YAML | Ansible playbook configuration |

## ⚙️ Implementation

### 1. AWS Infrastructure Setup
- Created and configured EC2 instances on AWS.
- Assigned separate roles to monitoring, configuration management, automation, and target servers.
- Used Terraform to import and manage the existing EC2 infrastructure.
- Verified the infrastructure using Terraform plan.

### 2. Configuration Management Using Puppet
- Configured Puppet Master and Puppet Agents.
- Connected both target servers to the Puppet Master.
- Created Puppet manifests to install Apache2 and ensure the service remains enabled and running.
- Verified successful configuration management on the target servers.

### 3. Server Monitoring Using Nagios
- Installed and configured Nagios on a dedicated EC2 instance.
- Added both target servers to Nagios monitoring.
- Configured Apache HTTP service checks.
- Verified service availability through the Nagios dashboard.

### 4. Automated Recovery Using Ansible
- Installed Ansible on a dedicated EC2 instance.
- Configured SSH connectivity with both target servers.
- Created an Ansible inventory containing the target servers.
- Developed an Apache recovery playbook to ensure the service is started and enabled.

### 5. Nagios and Ansible Integration
- Configured a Nagios event handler for Apache service failures.
- Enabled automatic recovery when the service reaches a HARD CRITICAL state.
- Established secure SSH communication between Nagios and the Ansible server.
- Restricted the recovery SSH command to approved target servers and recovery operations.

## 🔄 Working Process

1. Nagios continuously monitors Apache HTTP services on both target servers.
2. When Apache becomes unavailable, Nagios detects the failure.
3. Nagios identifies the service state as HARD CRITICAL.
4. The configured event handler securely connects to the Ansible server through SSH.
5. Ansible executes the Apache recovery playbook on the affected target.
6. Apache is automatically started if it is stopped.
7. Nagios performs another service check.
8. After successful recovery, Nagios reports the service status as OK.

## 📸 Project Screenshots

The following screenshots demonstrate the implementation and successful testing of the project.

### 1. AWS EC2 Infrastructure
![Screenshot Example](Screenshots/Screenshot%20(16178).png)

*Shows the five EC2 instances and their assigned roles.*

### 2. Terraform Infrastructure Management
![Screenshot Example](Screenshots/Screenshot%20(16168).png)

*Shows Terraform successfully importing and verifying the existing infrastructure with no pending changes.*

### 3. Puppet Configuration Management
![Screenshot Example](Screenshots/Screenshot%20(16169).png)





![Screenshot Example](Screenshots/Screenshot%20(16170).png)


*Shows successful Puppet Agent execution and configuration management.*

### 4. Nagios Monitoring Dashboard
![Screenshot Example](Screenshots/Screenshot%20(15748).png)

*Shows both target servers and their Apache HTTP service monitoring status.*

### 5. Ansible Recovery Playbook
![Screenshot Example](Screenshots/Screenshot%20(16171).png)

*Shows the Apache recovery playbook used to restore the service.*

### 6. Automated Recovery Demonstration
![Screenshot Example](Screenshots/Screenshot%20(16172).png)

*Shows the successful execution of the automated recovery process.*

### 7. Final Service Status
![Screenshot Example](Screenshots/Screenshot%20(15748).png)

*Shows Apache running successfully after recovery and Nagios reporting OK.*

## 🧪 Testing and Validation

The following tests were performed:

- Verified Terraform infrastructure state and confirmed no pending infrastructure changes.
- Verified Puppet Agent communication and configuration management.
- Checked Apache HTTP service availability through Nagios.
- Tested Ansible connectivity to both target servers.
- Tested Apache recovery by stopping the service on a target server.
- Verified that Nagios triggered the recovery event handler.
- Confirmed that Ansible successfully restored Apache.
- Verified that Nagios reported the service status as OK after recovery.

## ✅ Outcomes

- Successful integration of AWS, Terraform, Nagios, Puppet, and Ansible.
- Automated detection of Apache service failures.
- Successful automated recovery through Ansible.
- Consistent Apache configuration using Puppet.
- Reduced manual intervention and minimized service downtime.
- Improved server availability and reliability.

## 🚀 Future Enhancements

- Extend monitoring to additional services such as MySQL and SSH.
- Implement email or SMS alerts for critical failures.
- Add monitoring dashboards and performance analytics.
- Extend automated recovery to additional failure scenarios.
- Integrate CI/CD pipelines for automated configuration deployment.

## 👨‍💻 Author

**Name:** Ansh Bhatia

**Project:** Self-Healing Server Monitoring and Automated Recovery System

**Technologies:** AWS, Terraform, Nagios, Puppet, Ansible, Apache2

---
