# SOC Automation Lab

## Project Overview

The SOC Automation Lab is a hands-on cybersecurity project designed to demonstrate security monitoring, threat detection, and automated incident response using open-source security tools.

The project aims to simulate security attacks, detect suspicious activities, and eventually automate incident handling through an integrated security workflow.

## Objectives

- Set up a local Security Operations Center (SOC) environment.
- Monitor system security events using Wazuh.
- Simulate attacks in a controlled lab environment.
- Detect suspicious login activity.
- Automate security workflows using Shuffle.
- Manage security incidents using TheHive.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh | Security monitoring and threat detection |
| TheHive | Security incident management |
| Shuffle | Security workflow automation |
| Kali Linux | Controlled attack simulation |
| Hydra | SSH brute-force simulation |
| Ubuntu | SOC infrastructure |
| Windows 11 | Endpoint monitoring |
| Sysmon | Windows system event monitoring |
| VirtualBox | Virtual lab environment |

## Project Architecture

The planned workflow is:

Kali Linux / Windows Endpoint → Wazuh → Shuffle → TheHive

Wazuh collects and analyzes security events. Shuffle will automate the response workflow, while TheHive will be used to manage detected security incidents.

## Implementation Progress

### Day 1 – Lab Setup and Attack Detection

**Completed:**

- Installed and configured Wazuh Manager on Ubuntu.
- Installed TheHive on Ubuntu.
- Set up Kali Linux as the attack machine.
- Performed an SSH brute-force simulation against the Ubuntu machine using Hydra.
- Tested Wazuh's detection of suspicious SSH login activity.
- Installed Sysmon on the Windows 11 endpoint.
- Started configuring Windows endpoint monitoring with Wazuh Agent.

**In Progress:**

- Resolving Windows Wazuh Agent connectivity.
- Completing endpoint event forwarding and verification.

### Upcoming Work

- Day 2: Set up Shuffle.
- Day 3: Integrate Wazuh with Shuffle.
- Day 4: Integrate Shuffle with TheHive.
- Day 5: Perform end-to-end testing and complete documentation.

## Project Status

The core monitoring and incident management components have been installed. Attack simulation and Wazuh detection have been tested. Security workflow automation and tool integrations are the next stages.

## Learning Outcomes

- SIEM fundamentals
- Security event monitoring
- Attack simulation
- Log analysis and threat detection
- Security workflow automation
- Incident response management
