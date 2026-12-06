# SOC Automation Lab

## Project overview
This project demonstrates a small SOC automation workflow using **Wazuh**, **Shuffle SOAR**, and **TheHive**. A controlled SSH authentication-failure test is performed against an Ubuntu virtual machine. Wazuh detects the activity and forwards an event to a Shuffle webhook. Shuffle processes the event and sends an HTTP request to TheHive, where an alert is created in the `SOC-Lab` organisation.

The project focuses on learning how detection, automation, and incident alert management can be connected. It is a student lab, not a production SOC deployment.

## Objectives
- Monitor Ubuntu security events with Wazuh.
- Detect SSH authentication failures.
- Receive Wazuh events in Shuffle through a webhook.
- Send event details to TheHive through its alert API.
- Verify that the resulting alert appears in TheHive.

## Tools used
| Tool | Purpose |
|---|---|
| Wazuh Manager | Security monitoring and alert generation |
| Shuffle SOAR | Webhook-based workflow automation |
| TheHive | Security alert and incident management |
| Cassandra and Elasticsearch-compatible storage | Supporting services for the local TheHive deployment |
| Cloudflare Tunnel | Temporary HTTPS connectivity to local TheHive |
| Ubuntu VM | Monitored SSH server and local services |
| Kali Linux VM | Controlled SSH authentication-failure testing |
| Windows 11 + Sysmon | Additional Windows telemetry component |
| Draw.io | Architecture diagram |

## Architecture / workflow
1. Kali Linux generates controlled repeated SSH login attempts against Ubuntu.
2. Ubuntu records the authentication failures.
3. Wazuh analyses the events and generates an alert.
4. Wazuh sends the event to a Shuffle webhook.
5. Shuffle runs the workflow and prepares an HTTP POST request.
6. The request reaches TheHive through the Cloudflare tunnel.
7. TheHive creates an alert in the `SOC-Lab` organisation.

Add your Draw.io diagram here, for example: `docs/architecture.png`.

## Test evidence
The final demonstrated test produced a Wazuh event with rule ID `2502` and the title `syslog: User missed the password more than one time`. The event was visible in the Shuffle execution output and a corresponding new alert appeared in TheHive with Wazuh Manager as its source.

Earlier tests also showed SSH brute-force-related Wazuh events, including rule ID `5760`. Rule IDs depend on the event and matching detection rule.

## Configuration notes
- Shuffle uses a webhook node connected to an HTTP request node.
- The HTTP request uses `POST` and TheHive's alert endpoint: `/api/v1/alert`.
- The request body includes event fields such as the event ID, title and log text.
- TheHive API authentication is sent in an Authorization header.
- A Cloudflare quick tunnel forwards traffic to the locally hosted TheHive service on port `9000`. Its hostname is temporary and may change when restarted.

**Never put real API keys, passwords, webhook URLs, or other secrets in this repository.** Use placeholders in examples and keep credentials private. Revoke and regenerate any key that has already been exposed.

## Limitations
- The demonstrated end-to-end use case is SSH authentication-failure detection on Ubuntu.
- The Windows Sysmon component is included as additional telemetry, but a separate Windows-to-TheHive automated test is not claimed in this demonstration.
- The workflow creates alerts; it does not automatically investigate, contain hosts, block source IPs, or close incidents.
- Cloudflare quick tunnels are for temporary testing and are not a production availability solution.

## Possible future improvements
- Add and validate a Windows Sysmon detection workflow.
- Map event severity dynamically.
- Add error handling for duplicate alerts and temporary connection failures.
- Add safe enrichment and a basic analyst investigation process.
- Use a stable and appropriately secured deployment for longer-term use.

## Repository structure
```text
soc-automation-lab/
├── README.md
├── docs/
│   ├── project-documentation.docx
│   ├── architecture.png
│   └── screenshots/
├── configs/
│   └── sample-configs/
└── tests/
    └── test-scenarios.md
```

## Disclaimer
All testing should be performed only on systems you own or have explicit permission to test. This project is for educational purposes.
