# Shuffle SOAR Workflow Configuration

## Overview

Shuffle is used as the automation platform between Wazuh Manager and TheHive.

It receives security alerts from Wazuh through a webhook, processes the alert information, and forwards the relevant details to TheHive.

## Workflow Components

### 1. Webhook Trigger

- Receives incoming alerts from Wazuh.
- Accepts JSON-formatted alert information.
- Starts the automation workflow.

### 2. HTTP Action

- Uses an HTTP POST request.
- Sends processed alert information to TheHive.
- Uses the TheHive alert API endpoint.

### 3. Alert Processing

The workflow extracts relevant information, including:

- Event name
- Source
- Destination
- Port
- Rule ID
- Description
- Severity

### 4. TheHive Integration

The processed information is sent to TheHive using its REST API.

TheHive receives the JSON payload and creates an alert in the SOC-Lab organization.

## Workflow Sequence

Wazuh Manager
     |
     v
Shuffle Webhook
     |
     v
Alert Processing
     |
     v
HTTP POST Request
     |
     v
TheHive API
     |
     v
Automated Alert Creation

## HTTP Configuration

Method: POST

URL:
YOUR_THEHIVE_URL/api/v1/alert

Headers:

Content-Type: application/json

Authorization: Bearer YOUR_THEHIVE_API_KEY

Note: Replace the placeholders with your actual local configuration when setting up the integration. Never publish real credentials.


{
  "type": "wazuh",
  "source": "Wazuh Manager",
  "sourceRef": "$exec.rule_id",
  "title": "$exec.event",
  "description": "$exec.description | Source: $exec.source | Destination: $exec.destination | Port: $exec.port",
  "severity": 3,
  "tlp": 2,
  "pap": 2,
  "tags": [
    "SOC-Lab",
    "Wazuh",
    "Shuffle",
    "SSH Brute Force"
  ]
}

