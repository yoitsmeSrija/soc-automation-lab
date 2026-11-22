# SOC Automation Lab

## Overview

The SOC Automation Lab is a hands-on cybersecurity project focused on Security Operations Center (SOC) automation, threat detection, security event monitoring, and incident response.

The project aims to integrate **Wazuh Manager, Shuffle SOAR, and TheHive** to build an automated security monitoring and incident response workflow.

Instead of manually investigating every security alert, the lab aims to automate repetitive security operations tasks, reduce manual workload, and improve incident response efficiency.

## Project Objectives

- Set up a functional SOC automation environment.
- Monitor and analyse security events using Wazuh.
- Detect suspicious activities and generate security alerts.
- Integrate Wazuh with Shuffle for workflow automation.
- Automate alert processing and incident creation.
- Integrate TheHive for centralized incident and case management.
- Explore automated threat investigation and response.
- Understand how different SOC tools communicate and work together.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wazuh Manager | Security monitoring, log analysis and threat detection |
| Shuffle SOAR | Security workflow automation and orchestration |
| TheHive | Security incident and case management |
| Draw.io | Architecture and workflow diagrams |
| GitHub | Version control and project documentation |

Additional tools and integrations may be introduced as the project develops.

## Proposed Architecture

The lab follows this general workflow:

1. Security events are generated on monitored endpoints.
2. Wazuh collects and analyses the events.
3. Wazuh generates alerts when configured detection rules match.
4. Shuffle receives alerts and initiates automated workflows.
5. Shuffle processes and enriches alert information where integrations are configured.
6. TheHive receives relevant incident information and creates cases.
7. A SOC analyst reviews the incident and determines the appropriate response.

## Project Workflow

**Endpoint Monitoring → Threat Detection → Alert Generation → SOAR Automation → Incident Creation → Analyst Investigation**

## Repository Structure

```text
soc-automation-lab/
│
├── README.md
│
├── documentation/
│   ├── architecture-diagram.png
│   ├── workflow-diagram.png
│   └── project-overview.md
│
├── wazuh/
│   └── configuration.md
│
├── shuffle/
│   └── workflows.md
│
├── thehive/
│   └── configuration.md
│
├── screenshots/
│
└── notes/
    └── learning-log.md
```

## Implementation Progress

| Phase | Task | Status |
|---|---|---|
| 1 | Project planning and architecture design | In Progress |
| 2 | Wazuh Manager setup and configuration | Planned |
| 3 | Endpoint monitoring and alert generation | Planned |
| 4 | Shuffle SOAR setup | Planned |
| 5 | Wazuh-Shuffle integration | Planned |
| 6 | TheHive setup and configuration | Planned |
| 7 | Shuffle-TheHive integration | Planned |
| 8 | Automated incident response workflow | Planned |
| 9 | Testing and documentation | Planned |

## Expected Outcome

A functional SOC automation lab demonstrating how security monitoring, alert detection, workflow orchestration, and incident management can work together.

The final implementation will demonstrate an end-to-end security incident handling workflow with reduced manual intervention.

## Learning Outcomes

Through this project, we aim to gain practical experience in:

- Security Information and Event Management (SIEM)
- Security Orchestration, Automation and Response (SOAR)
- Threat detection and analysis
- Incident response and management
- Security tool integrations and API communication
- SOC workflows and automation

## Project Status

🚧 Currently under development.

This repository will be updated throughout the implementation process with configurations, architecture diagrams, workflow documentation, screenshots, testing results, and project progress.

---

**Disclaimer:** This project is developed for educational and cybersecurity learning purposes in a controlled lab environment.
