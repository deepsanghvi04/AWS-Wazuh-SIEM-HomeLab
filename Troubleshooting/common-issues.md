# AWS Wazuh SIEM Lab – Troubleshooting Guide

## 1. Overview

This document records common infrastructure, connectivity, and service-related troubleshooting procedures encountered while deploying Wazuh on AWS EC2.

The objective is to understand how to identify, investigate, and resolve issues affecting the SIEM environment.

## 2. System Resource Issues

### Problem

Wazuh services fail to start or become unresponsive because of insufficient system resources.

### Investigation

Check available memory:

```bash
free -h
```

Check disk usage:

```bash
df -h
```

Check CPU and running processes:

```bash
top
```

### Possible Causes

- Insufficient RAM.
- Insufficient disk space.
- High CPU utilization.
- Multiple resource-intensive services.

### Resolution

- Identify resource-intensive processes.
- Remove unnecessary files and packages.
- Increase allocated storage when required.
- Use an EC2 instance with sufficient resources.

---

## 3. Wazuh Service Failure

### Problem

One or more Wazuh components fail to start.

### Investigation

Check service status:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

Check service logs:

```bash
sudo journalctl -u wazuh-manager -n 50
sudo journalctl -u wazuh-indexer -n 50
sudo journalctl -u wazuh-dashboard -n 50
```

### Possible Causes

- Configuration errors.
- Insufficient system resources.
- Certificate problems.
- Port conflicts.
- Incorrect service dependencies.

### Resolution

- Review the service logs.
- Identify the failing component.
- Correct the configuration issue.
- Restart only the affected service after verifying the correction.

---

## 4. Dashboard Connectivity Issues

### Problem

The Wazuh Dashboard does not open in a browser.

### Investigation

Check whether port 443 is listening:

```bash
sudo ss -lntp | grep 443
```

Check dashboard service status:

```bash
sudo systemctl status wazuh-dashboard
```

Check dashboard logs:

```bash
sudo journalctl -u wazuh-dashboard -n 50
```

### Possible Causes

- Dashboard service is stopped.
- AWS Security Group blocks HTTPS traffic.
- Incorrect network configuration.
- Certificate or HTTPS configuration problems.
- Insufficient system resources.

### Resolution

- Verify the dashboard service.
- Verify the AWS Security Group inbound rules.
- Check HTTPS configuration.
- Inspect dashboard logs for errors.

---

## 5. Windows Agent Connectivity Issues

### Problem

The Windows Wazuh Agent appears disconnected from the Wazuh Manager.

### Investigation

Check Windows agent service:

```powershell
Get-Service WazuhSvc
```

Check agent logs:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

Test connectivity to the manager:

```powershell
Test-NetConnection YOUR_EC2_PUBLIC_IP -Port 1517
```

### Possible Causes

- Incorrect manager IP address.
- Agent service is stopped.
- AWS Security Group restrictions.
- Windows Firewall restrictions.
- Agent enrollment problems.
- Network connectivity issues.

### Resolution

- Verify the manager address.
- Check the agent configuration.
- Verify the required network ports.
- Inspect agent logs.
- Restart the agent after correcting the issue.

---

## 6. Agent Enrollment Issues

### Problem

A Windows endpoint fails to register with the Wazuh Manager.

### Investigation

Check the enrollment service:

```bash
sudo systemctl status wazuh-manager
```

Check whether enrollment port 1515 is listening:

```bash
sudo ss -lntp | grep 1517
```

### Possible Causes

- Enrollment service unavailable.
- Incorrect enrollment configuration.
- Network restrictions.
- Invalid enrollment credentials.
- Agent registration problems.

### Resolution

- Verify the Wazuh Manager status.
- Check port 1515 connectivity.
- Review the enrollment configuration.
- Verify enrollment credentials.

---

## 7. SSL Certificate and HTTPS Issues

### Problem

The Dashboard displays certificate warnings or fails to establish a secure connection.

### Investigation

Check dashboard logs:

```bash
sudo journalctl -u wazuh-dashboard -n 50
```

Inspect the certificate:

```bash
sudo openssl x509 -in /path/to/certificate.pem -noout -subject -issuer -dates
```

### Possible Causes

- Expired certificates.
- Incorrect certificate paths.
- Certificate hostname mismatch.
- Incorrect certificate permissions.
- Missing certificate chain.

### Resolution

- Verify certificate validity.
- Check certificate configuration.
- Verify hostname compatibility.
- Review the relevant Wazuh certificate documentation.

---

## 8. General Troubleshooting Methodology

The following approach was used to investigate infrastructure issues:

1. Identify the observed problem.
2. Check the affected service.
3. Inspect relevant system logs.
4. Verify network connectivity.
5. Identify the root cause.
6. Apply a corrective action.
7. Recheck service availability.
8. Document the outcome.

## 9. Key Learning Outcomes

- Linux service management.
- System resource monitoring.
- AWS networking and Security Groups.
- Wazuh service troubleshooting.
- Windows agent connectivity.
- Log-based problem investigation.
- Basic SSL certificate troubleshooting.

## 10. References

- [https://documentation.wazuh.com/](https://documentation.wazuh.com/)
- [https://docs.aws.amazon.com/ec2/](https://docs.aws.amazon.com/ec2/)
- [https://documentation.wazuh.com/current/user-manual/agent/agent-management/troubleshooting.html](https://documentation.wazuh.com/current/user-manual/agent/agent-management/troubleshooting.html)

---

**Note:** This document describes troubleshooting procedures. Record actual errors, root causes, and successful resolutions only after reproducing or verifying them in the lab.
