# Browser-Session-Account-Takeover-Analysis
Investigation Overview
# Browser Session Account Takeover Analysis

**Project Type:** SOC Investigation  
**Platform:** SOC Simulator  
**Investigation Status:** In Progress

## 1. Project Overview

This project documents a hands-on Security Operations Center (SOC) investigation completed using SOC Simulator.

The investigation involves a suspected mailbox account takeover at a fictional company called MegaCorp Logistics.

A finance analyst reported that colleagues were receiving email replies she had never sent. Her mailbox was disabled while the security investigation began.

The objective is to investigate endpoint activity, browser connections, security detections, and suspicious files to understand how the account compromise occurred.

---

## 2. Part 1 – Host Identification

**Objective:** Identify the workstation where the suspicious headless automation program ran.

| Evidence | Finding |
|---|---|
| Hostname | `corp-wks-082` |
| Operating System | Windows 11 |
| Affected User | Amanda Garcia |
| Evidence Source | XDR Process Tree |

**Conclusion:** The affected workstation was identified as `corp-wks-082`.

---

## 3. Part 2 – Browser and Attack Evidence

**Objective:** Investigate suspicious browser connections, identify MITRE ATT&CK techniques, and examine files and processes associated with the attack.

### Findings

| Investigation Item | Finding |
|---|---|
| Suspicious Domain | `ywnjb.com` |
| Connection Alert Technique | `T1557` – Adversary-in-the-Middle |
| Second Detection Technique | `T1539` – Steal Web Session Cookie |
| Shared MITRE Tactic | Credential Access |
| Initial Attack File | `invoice.svg` |
| Headless Automation Program | `phantomjs.exe` |
| Mailbox Change | External Email Forwarding Rule |

### Evidence Sources

- XDR Process Tree
- SIEM Detected Behaviors
- Network Flow
- File System Artifacts

### Network Investigation

The network evidence showed connections to:

- Domain: `ywnjb.com`
- Destination IP: `207.35.10.251`
- Destination Port: `443`
- Protocol: TCP

Both Microsoft Edge and PhantomJS connected to this destination.

### Endpoint Investigation

The XDR Process Tree showed Microsoft Edge opening:

`C:\Users\amanda.garcia\Downloads\invoice.svg`

The suspicious automation program identified was:

`phantomjs.exe`

File system artifacts included:

- `invoice.svg`
- `session_cookies.dat`

### MITRE ATT&CK Analysis

**T1557 – Adversary-in-the-Middle**

The SIEM detected suspicious browser-session traffic involving `207.35.10.251`.

**T1539 – Steal Web Session Cookie**

The SIEM detected a browser cookie-store file being written under the user's Temp directory by the headless automation binary.

Both detections were classified under the Credential Access tactic.

### Mailbox Persistence

An external inbox forwarding rule was created on the compromised mailbox.

The rule contained an external `ForwardTo` destination and had `DeleteMessage` enabled.

Changing the user's password alone does not automatically remove malicious mailbox rules.

### Conclusion

The evidence indicates a browser-based compromise involving a suspicious SVG file, suspicious network activity, headless browser automation, and web session-cookie theft.

An external mailbox forwarding rule was also identified as a persistence mechanism.

---

## 4. Skills Practiced

- SIEM alert investigation
- XDR endpoint investigation
- Process Tree analysis
- Network Flow analysis
- Suspicious domain identification
- MITRE ATT&CK mapping
- File system artifact analysis
- Account takeover investigation
- Web session-cookie theft analysis

-# Part 3 – Adversary-in-the-Middle Detection

**Platform:** SOC Simulator  
**Investigation Type:** XDR Detection Analysis  
**MITRE ATT&CK Technique:** T1557  
**Tactic:** Credential Access

## 1. Investigation Objective

Identify the MITRE ATT&CK technique associated with the suspicious network connection discovered during the previous investigation.

## 2. Evidence Collected

The network investigation identified the following connection:

| Field | Finding |
|---|---|
| Hostname | `corp-wks-082` |
| Process | `msedge.exe` |
| Destination Domain | `ywnjb.com` |
| Destination IP | `207.35.10.251` |
| Destination Port | `443` |
| Protocol | TCP |
| Connection Status | ConnectionSuccess |
| Timestamp | 2025-04-20 10:16:05 |

## 3. XDR Detection

The XDR Detected Behaviors section identified a detection associated with this suspicious connection.

**Detection Name:** Adversary-in-the-Middle

**MITRE ATT&CK Technique ID:** T1557

**MITRE ATT&CK Tactic:** Credential Access

**Severity:** Critical

The detection described unusual browser-session traffic involving the destination IP address `207.35.10.251`.

## 4. Understanding T1557

Adversary-in-the-Middle (T1557) is a MITRE ATT&CK technique involving an attacker positioning themselves between two parties or systems to intercept or manipulate communications.

In simple terms, an attacker may attempt to get between a user's browser and the service they are communicating with.

This can expose sensitive information, including authentication data.

## 5. Why This Detection Matters

The suspicious connection is important because it occurred during the browser activity associated with the compromised user's workstation.

The XDR detection mapped this behavior to T1557, under the Credential Access tactic.

This provides another piece of evidence in the investigation of the mailbox account takeover.

## 6. Investigation Conclusion

The suspicious browser connection to `207.35.10.251` was associated with an XDR detection mapped to MITRE ATT&CK T1557 (Adversary-in-the-Middle).

This investigation helped develop my understanding of:

- Network connection analysis
- XDR security detections
- MITRE ATT&CK techniques and tactics
- Adversary-in-the-Middle activity
- Identifying suspicious browser communications

## 7. Skills Practiced

- XDR investigation
- Network traffic analysis
- MITRE ATT&CK mapping
- Security alert interpretation
- Incident investigation documentation

**Disclaimer:** This investigation was performed in the SOC Simulator educational environment. Findings are documented for cybersecurity learning and portfolio development.
# SOC-Simulator-Browser-Session-Theft

Hands-on SOC investigation documenting a phishing-led compromise involving browser session cookies, adversary-in-the-middle activity, and authentication bypass.

## Incident Overview

**Affected endpoint:** `corp-wks-082`

**Operating system:** Windows 11

**Affected user:** `amanda.garcia`

**Incident date:** April 20, 2025

## Investigation Findings

### 1. Initial Access
- Suspicious SVG attachment delivered to Amanda.
- File identified in the process tree: `invoice.svg`.
- Microsoft Edge opened the suspicious file from the Downloads folder.

### 2. Adversary-in-the-Middle
- **MITRE ID:** T1557
- **Tactic:** Credential Access
- Suspicious browser traffic communicated with an external server.
- Request bodies contained unusual U+FFA0 filler characters.

### 3. Browser Session Cookie Theft
- **MITRE ID:** T1539
- **Technique:** Steal Web Session Cookie
- **Tactic:** Credential Access
- A browser cookie store file was written to the user's Temp folder.
- The activity occurred after the sign-in had passed MFA.

### 4. Authentication Material Reuse
- **Technique:** Use Alternate Authentication Material: Web Session Cookie
- **Tactic:** Defense Evasion
- Stolen session information could be reused to access an authenticated session without repeating the normal sign-in process.

## Process Tree Evidence

Suspicious processes observed:

- `msedge.exe` — opened `invoice.svg`.
- `phantomjs.exe` — suspicious headless browser automation.

## Skills Practiced
- XDR process-tree investigation
- SIEM timeline analysis
- Browser session cookie investigation
- MFA bypass concepts
- MITRE ATT&CK mapping
- Phishing attachment analysis
- Identifying suspicious automation

## Learning Objectives
Understand how attackers can steal authenticated browser sessions, why MFA alone does not prevent session-cookie theft, and how endpoint and network evidence help reconstruct an attack.
# SOC Simulator – Shared MITRE ATT&CK Tactic

## Investigation: Amanda Garcia Account Compromise

**Date:** April 20, 2025

**Endpoint:** `corp-wks-082`

**Affected user:** `amanda.garcia`

### Confirmed Findings

**Detection 1: Adversary-in-the-Middle**
- MITRE ID: `T1557`
- Tactic: Credential Access
- Evidence: Suspicious browser traffic containing unusual U+FFA0 filler characters.

**Detection 2: Steal Web Session Cookie**
- MITRE ID: `T1539`
- Tactic: Credential Access
- Evidence: A browser cookie store file was written to the user's Temp folder after MFA authentication.

### Shared MITRE ATT&CK Tactic

**Credential Access**

Both detections belong to Credential Access because the attacker was attempting to obtain authentication material that could provide access to the victim's account.

### What I Learned

- A MITRE technique describes how an attacker performs an action.
- A tactic describes the attacker's objective.
- Multiple techniques can belong to the same tactic.
- MFA does not completely prevent attacks involving stolen browser session cookies.

### Skills Practiced
- MITRE ATT&CK classification
- XDR detection analysis
- SIEM investigation
- Authentication attack investigation
- Understanding session-cookie theft
- # SOC Simulator – Phishing Attachment Investigation

## Incident: Amanda Garcia Account Compromise

**Date:** April 20, 2025

**Endpoint:** `corp-wks-082`

**Affected user:** `amanda.garcia`

### Confirmed Finding: Initial Attack File

<escape>**</escape>Filename:** `invoice.svg`

**File location:**
`C:\Users\amanda.garcia\Downloads\invoice.svg`

### Evidence Observed

The process tree showed Microsoft Edge opening the suspicious file:

`msedge.exe`

Command-line argument:

`--single-argument C:\Users\amanda.garcia\Downloads\invoice.svg`

The detected behavior also identified:
- An SVG email attachment containing an embedded script element.
- The attachment was delivered to Amanda's company email.
- The file was opened shortly before suspicious browser activity.

### Attack Sequence

1. A phishing email delivered the SVG attachment.
2. Amanda opened `invoice.svg` from Downloads.
3. Microsoft Edge opened the file.
4. Suspicious browser activity followed.
5. The attacker attempted to obtain access to Amanda's authenticated session.

### Skills Practiced
- XDR process-tree analysis
- Identifying suspicious file execution
- Understanding phishing attachments
- Examining command-line arguments
- Reconstructing an attack timeline
- Identifying initial access evidence

### Learning Objective

Learn how to trace an attack back to its original file by examining endpoint process trees, file paths, and security detections.
# SOC Simulator – Parent Process Investigation

## Incident: Amanda Garcia Account Compromise

**Date:** April 20, 2025

**Endpoint:** `corp-wks-082`

**Affected user:** `amanda.garcia`

### Confirmed Finding

**Parent process:** `msedge.exe`

**Child process:** `phantomjs.exe`

### Evidence from XDR Process Tree

The process tree showed:

- `msedge.exe` opened `invoice.svg` from Amanda's Downloads folder.
- `phantomjs.exe` appeared as the suspicious headless automation program.
- The parent-child relationship identified Microsoft Edge as the parent process.

### What This Means

A parent process is the program that launches another program.

In this investigation:

- Parent: `msedge.exe` (Microsoft Edge)
- Child: `phantomjs.exe` (headless browser automation)

This connects the suspicious attachment execution to the later browser automation activity.

### Skills Practiced
- XDR process-tree analysis
- Parent and child process identification
- Understanding process relationships
- Investigating suspicious browser automation
- Reconstructing attack execution

### Learning Objective

Learn how to identify which program launched another program by following parent-child relationships in an endpoint process tree.
# SOC Simulator – Malicious Email Forwarding Rule

## Investigation Goal

Identify the mailbox change made by the attacker that remains active even after the user's password is reset.

## Confirmed Finding

**Technique Name:** Email Forwarding Rule

**Affected Mail Server:** `srv-az-mail-01`

**Affected User:** `amanda.garcia@megacorp.com`

## Evidence

The SIEM recorded a successful `New-InboxRule` event on Exchange.

The suspicious rule contained these settings:

- **Rule name:** `Auto-Forward`
- **ForwardTo:** `ap.invoices.archive@proton.me`
- **DeleteMessage:** Enabled

The forwarding destination is an external Proton email address, not an internal company mailbox.

## What This Means

An inbox rule is an instruction stored inside a user's mailbox.

The attacker created a rule that automatically:

1. Forwarded Amanda's emails to an external email address.
2. Deleted the original messages from her mailbox.

This could allow the attacker to keep receiving sensitive company emails without repeatedly signing into Amanda's account.

## Why a Password Reset Is Not Enough

Changing Amanda's password protects her account credentials, but it does not automatically remove rules already saved inside her mailbox.

The malicious forwarding rule could continue operating after the password reset.

## Containment Actions

1. Disable or remove the malicious inbox forwarding rule.
2. Check for other suspicious inbox rules.
3. Investigate whether emails were forwarded to the external address.
4. Reset the compromised account's credentials and revoke active sessions.
5. Review mailbox activity for additional unauthorized changes.

## Key Lesson

**A compromised mailbox can contain persistence mechanisms.**

A password reset does not necessarily remove everything an attacker changed. A
