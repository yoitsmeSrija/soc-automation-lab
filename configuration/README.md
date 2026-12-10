# Configuration Files

This directory contains the configuration examples used in the SOC Automation Lab.

The project integrates Wazuh, Shuffle SOAR, and TheHive to automate security alert processing and incident management.

## Directory Structure

### 1. Wazuh
Contains the Wazuh integration configuration used to forward security alerts to Shuffle through a webhook.

File:
- `ossec-integration-example.xml`

### 2. Shuffle
Contains the workflow overview and sample alert payload used to process incoming security alerts and forward them to TheHive.

Files:
- `workflow-overview.md`
- `alert-payload-example.json`

### 3. TheHive
Contains the JSON payload and API integration details used to create incident alerts automatically.

Files:
- `alert-payload-example.json`
- `api-integration.md`

## Automation Workflow

1. Wazuh detects suspicious system activity.
2. Wazuh forwards the alert to Shuffle through a webhook.
3. Shuffle processes the alert information.
4. Shuffle sends an HTTP POST request to TheHive API.
5. TheHive creates an alert in the SOC-Lab organization.

## Technologies Used

- Wazuh Manager
- Shuffle SOAR
- TheHive
- JSON
- XML
- REST API
- Webhooks

## Security Notice

All configuration examples are sanitized for public sharing.

Actual webhook URLs, API keys, passwords, and other sensitive information must not be uploaded to this repository.

These configurations are intended for educational and demonstration purposes.
