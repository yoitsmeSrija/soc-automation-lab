# SOC Automation Lab

A hands-on Security Operations Center (SOC) automation project that integrates threat detection, security alert processing, and incident management using open-source cybersecurity tools.

## Project Overview

The SOC Automation Lab demonstrates how security monitoring and incident response workflows can be automated using Wazuh, Shuffle SOAR, and TheHive.

The project monitors endpoint activities, detects suspicious behaviour, generates security alerts, and automatically forwards relevant alerts for incident management.

The main objective is to reduce manual security operations workload, improve incident response efficiency, and understand how different SOC tools work together.

## Objectives

- Monitor endpoint activities and collect security logs.
- Detect suspicious activities using Wazuh.
- Generate alerts for potential security incidents.
- Automate alert processing using Shuffle SOAR.
- Forward security alerts to TheHive.
- Create and manage security incidents automatically.
- Understand the practical workflow of a Security Operations Center.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Wazuh | SIEM, endpoint monitoring and threat detection |
| Sysmon | Windows system activity monitoring |
| Shuffle SOAR | Security workflow automation |
| TheHive | Incident response and case management |
| Ubuntu | Virtual machine and SOC server environment |
| Kali Linux | Security testing environment |
| Windows 11 | Monitored endpoint |
| Cloudflare Tunnel | Secure access to locally hosted services |
| Draw.io | Architecture visualization |

## Project Architecture

The project follows this workflow:

1. **Windows Endpoint:** Sysmon and Wazuh Agent collect endpoint activity and security events.
2. **Wazuh Manager:** Analyzes collected logs and identifies suspicious activities using detection rules.
3. **Shuffle SOAR:** Receives Wazuh alerts through a webhook and processes the alert information.
4. **TheHive:** Receives the processed alert through its API and creates an incident alert for investigation.

## Implementation

### 1. Endpoint Monitoring

Installed Sysmon on Windows 11 to monitor system activities and generate event logs.

Configured the Wazuh Agent to forward endpoint events to the Wazuh Manager.

### 2. Threat Detection Using Wazuh

Configured Wazuh to monitor security events and detect suspicious activities.

Tested SSH authentication failures and monitored the resulting security alerts.

### 3. Workflow Automation Using Shuffle

Created a Shuffle workflow using a webhook trigger.

Configured an HTTP action to forward processed security alert information to TheHive.

Alert information includes:
- Event title
- Source information
- Rule ID
- Description
- Severity
- Relevant tags

### 4. Incident Management Using TheHive

Configured TheHive for incident management.

Created a dedicated organization and user account.

Integrated TheHive with Shuffle using its API to automatically create incident alerts.

### 5. Cloudflare Tunnel

Used Cloudflare Tunnel to expose the locally hosted TheHive service through a temporary HTTPS endpoint, allowing Shuffle to communicate with the local environment without manually opening router ports.

## Test Cases

### Test Case 1: SSH Brute-Force Detection

- Generated repeated failed SSH login attempts using Kali Linux.
- Monitored authentication events through Wazuh.
- Observed SSH authentication failure alerts.
- Verified alert forwarding through the automation workflow.

### Test Case 2: PowerShell Activity Monitoring

- Generated PowerShell activity on the Windows endpoint.
- Monitored the corresponding endpoint events.
- Used Wazuh to inspect collected security telemetry.

## Expected Automation Workflow

1. Wazuh detects suspicious activity.
2. Shuffle receives the security alert.
3. Shuffle processes and extracts relevant alert information.
4. Shuffle sends the alert to TheHive through its API.
5. TheHive creates an incident alert in the SOC-Lab organization.

## Project Outcomes

- Successfully configured the core SOC tools.
- Established communication between Wazuh and Shuffle.
- Configured automated alert forwarding from Shuffle to TheHive.
- Successfully tested TheHive alert creation.
- Observed security events generated through SSH authentication testing.
- Gained practical experience with SIEM, SOAR, and incident response workflows.

## Future Improvements

- Develop additional custom Wazuh detection rules.
- Improve alert enrichment and filtering.
- Add more endpoint monitoring test cases.
- Implement automated incident response actions.
- Improve detection accuracy and reduce false positives.
- Add additional dashboards and security reports.

## Repository Structure

```text
SOC-Automation-Lab/
│
├── README.md
├── Architecture/
├── Screenshots/
├── Configuration/
└── Documentation/
```

## Learning Outcomes

This project provided practical experience in:

- Security Information and Event Management (SIEM)
- Security Orchestration, Automation and Response (SOAR)
- Endpoint monitoring and log analysis
- Threat detection and alert investigation
- Incident response and case management
- API and webhook integration
- Linux server administration

## Disclaimer

This project was developed for educational purposes in a controlled virtual lab environment. All security testing was performed on systems used for the lab.

