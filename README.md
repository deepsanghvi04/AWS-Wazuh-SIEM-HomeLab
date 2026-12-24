# AWS Wazuh SIEM Home Lab

**A Cloud-Based Security Information and Event Management (SIEM) Lab Using AWS EC2 and Wazuh**

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Focus](https://img.shields.io/badge/Focus-SOC%20%7C%20Blue%20Team-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## 1. Project Overview

This project focuses on building a cloud-based Security Information and Event Management (SIEM) environment using **Wazuh and AWS EC2**.

The objective is to understand how security monitoring works in a real-world environment by deploying Wazuh components on an AWS virtual machine and configuring endpoint monitoring.

The lab is designed to explore security event collection, centralized log monitoring, endpoint visibility, and the fundamentals of SOC operations.

## 2. Project Objectives

- Deploy a Wazuh SIEM environment on AWS EC2.
- Understand cloud-based security monitoring.
- Configure a Windows endpoint for security event collection.
- Explore centralized security event monitoring.
- Understand how SOC analysts investigate security alerts.
- Document installation, configuration, and troubleshooting procedures.

## 3. Architecture

The lab follows a centralized SIEM architecture.

![Wazuh SIEM Architecture](Architecture/architecture.png)

### Architecture Components

| Component | Purpose |
|---|---|
| AWS EC2 | Hosts the Wazuh server environment |
| Ubuntu Server | Operating system for the SIEM deployment |
| Wazuh Manager | Processes and analyzes security events |
| Wazuh Indexer | Stores and indexes security data |
| Wazuh Dashboard | Provides a visual interface for security monitoring |
| Windows Endpoint | Source of endpoint security events |
| Wazuh Agent | Collects and forwards endpoint events |

*Note: The architecture diagram represents the intended lab design. Refer to the installation documentation and screenshots for the components actually deployed and verified.*

## 4. Technologies Used

- **Cloud Platform:** Amazon Web Services (AWS)
- **Cloud Service:** Amazon EC2
- **Operating System:** Ubuntu Server
- **SIEM Platform:** Wazuh
- **Endpoint:** Windows
- **Security Monitoring:** Wazuh Agent
- **Remote Administration:** SSH
- **Networking:** TCP/IP, Security Groups
- **Documentation:** Markdown, Git, GitHub

## 5. Repository Structure

```text
AWS-Wazuh-SIEM-HomeLab/
│
├── Architecture/
│   └── architecture.png
│
├── Detection-Rules/
│   └── detection-scenarios.md
│
├── Installation/
│   ├── AWS-EC2-Setup.md
│   ├── Wazuh-Installation.md
│   └── Agent-Configuration.md
│
├── Screenshotes/
│   └── [Project screenshots]
│
├── Troubleshooting/
│   └── common-issues.md
│
└── README.md
```

## 6. Implementation

### Phase 1: AWS EC2 Setup

- Created an AWS EC2 instance.
- Configured Ubuntu Server.
- Configured instance storage.
- Reviewed and configured AWS Security Groups.
- Established remote access through SSH.

### Phase 2: Wazuh Deployment

- Prepared the Ubuntu environment.
- Installed and configured Wazuh components.
- Worked with the Wazuh Manager, Indexer, and Dashboard services.
- Investigated service and resource-related issues during deployment.

### Phase 3: Windows Endpoint Configuration

- Prepared a Windows endpoint.
- Installed the Wazuh Agent.
- Configured the agent to communicate with the Wazuh server.
- Investigated agent connectivity and enrollment configuration.

### Phase 4: Security Monitoring

The next stage focuses on validating endpoint event collection and investigating security events through the Wazuh Dashboard.

Planned monitoring scenarios include:

- Windows failed login attempts.
- Successful authentication events.
- Suspicious process execution.
- Account creation and privilege-related events.

**Note:** These are planned investigation scenarios, not claims that custom detection rules have already been implemented or tested.

## 7. Project Screenshots

Screenshots documenting the deployment and configuration process are available in the repository:

- [AWS EC2 Configuration](Screenshotes/)
- [Wazuh Dashboard](Screenshotes/)
- [Wazuh Agent Configuration](Screenshotes/)

*Add screenshots of verified results as the implementation progresses.*

## 8. Documentation

Detailed documentation is organized into separate sections:

| Documentation | Description |
|---|---|
| [AWS EC2 Setup](Installation/AWS-EC2-Setup.md) | Cloud instance setup and configuration |
| [Wazuh Installation](Installation/Wazuh-Installation.md) | Wazuh installation procedure |
| [Agent Configuration](Installation/Agent-Configuration.md) | Windows agent configuration |
| [Troubleshooting](Troubleshooting/common-issues.md) | Deployment and connectivity troubleshooting |
| [Detection Scenarios](Detection-Rules/detection-scenarios.md) | Planned security monitoring scenarios |

## 9. Challenges and Learning

During this project, I explored several practical challenges:

- Understanding AWS EC2 deployment and configuration.
- Managing Linux services and system resources.
- Configuring network connectivity between cloud and endpoint systems.
- Understanding Wazuh component communication.
- Troubleshooting agent enrollment and connectivity.
- Learning how centralized security monitoring supports SOC operations.

These activities helped me develop practical experience with cloud infrastructure, endpoint monitoring, and security operations fundamentals.

## 10. Future Improvements

The following improvements are planned:

- Verify stable communication between the Windows Agent and Wazuh Manager.
- Monitor Windows authentication events.
- Implement and test custom Wazuh detection rules.
- Investigate suspicious PowerShell activity.
- Develop practical SOC investigation case studies.
- Document alert analysis and incident response workflows.
- Explore threat intelligence integration.

## 11. Learning Outcomes

Through this project, I aim to strengthen my understanding of:

- SIEM architecture and deployment.
- AWS cloud infrastructure.
- Linux administration.
- Windows endpoint monitoring.
- Security event analysis.
- Network communication and troubleshooting.
- SOC operations and Blue Team fundamentals.

## 12. Disclaimer

This project is developed as an educational cybersecurity home lab for learning and experimentation.

All security testing is conducted in an authorized lab environment. No unauthorized systems are targeted.

---

**Author:** Deep Sanghvi

**Domain:** Cybersecurity | SOC Operations | Blue Team

**GitHub:** [github.com/deepsanghvi04](https://github.com/deepsanghvi04)

**Project Repository:** [AWS-Wazuh-SIEM-HomeLab](https://github.com/deepsanghvi04/AWS-Wazuh-SIEM-HomeLab)
