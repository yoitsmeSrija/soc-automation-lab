
# TheHive API Integration

## Overview

TheHive is used as the incident response and case management platform in the SOC Automation Lab.

Shuffle communicates with TheHive through its REST API to create alerts automatically.

## API Endpoint

HTTP Method: POST

Endpoint:

http://YOUR_THEHIVE_HOST:9000/api/v1/alert

## Required Headers

Content-Type: application/json

Authorization: Bearer YOUR_THEHIVE_API_KEY

## Request Body

The API request contains:

- Alert type
- Source information
- Source reference
- Alert title
- Description
- Severity
- TLP
- PAP
- Tags

## Integration Process

1. Wazuh detects suspicious activity.
2. The alert is received by Shuffle.
3. Shuffle extracts the relevant information.
4. Shuffle sends an HTTP POST request to TheHive.
5. TheHive validates the request and creates an alert.
6. The alert becomes visible in the SOC-Lab organization.

## Result

The integration successfully created a test alert in TheHive through Shuffle.

This demonstrates automated security alert forwarding and incident management.

## Security Considerations

- API keys must be kept private.
- Use HTTPS for externally exposed communication.
- Do not publish authentication headers.
- Replace example endpoints with the appropriate local endpoint.
