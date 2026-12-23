# Browser-Session-Account-Takeover-Analysis
Investigation Overview
# Browser Session Account Takeover Analysis

## Project Overview

This project documents a hands-on Security Operations Center (SOC) investigation completed using LetsDefend.

The investigation examines a suspected mailbox account takeover involving malicious browser activity, session-cookie theft, and suspicious network connections.

The purpose of this project is to practice analyzing security alerts, reviewing endpoint activity, identifying suspicious processes, and understanding how attackers can compromise web sessions.

## Skills Practiced

- Security alert investigation
- Endpoint process-tree analysis
- Network connection analysis
- Identifying suspicious domains
- Understanding browser-based attacks
- Recognizing session-cookie theft
- Reviewing MITRE ATT&CK techniques

## Investigation Progress

### Part 1 – Initial Investigation
- Identified the affected endpoint.
- Reviewed browser activity involving a suspicious SVG file.
- Examined network connections associated with Microsoft Edge and PhantomJS.
- Identified the suspicious destination domain.


### Part 2 – Attack Analysis
- Reviewed security detection alerts.
- Examined suspicious process activity.
- Investigated browser automation activity.
- Began connecting the endpoint and network evidence to the suspected account compromise.

## Tools and Environment

- LetsDefend
- Windows endpoint telemetry
- SIEM investigation
- XDR process-tree analysis
- Network flow analysis

## Disclaimer

This is an educational cybersecurity investigation using a simulated environment. No real company, employee, or customer information is included.
