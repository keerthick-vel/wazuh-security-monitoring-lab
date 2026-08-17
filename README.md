# Wazuh Security Monitoring & Threat Hunting Lab

## Project Overview

This project demonstrates a practical endpoint security monitoring and incident-investigation workflow using **Wazuh**.

The lab was built to practice how a SOC analyst can:

- Collect endpoint logs and security telemetry.
- Detect suspicious or security-relevant activity.
- Investigate Wazuh alerts.
- Correlate alerts with Linux endpoint logs.
- Perform threat hunting using Wazuh event data.
- Document incidents using an L1 SOC investigation approach.
- Classify activity as benign/authorized or potentially malicious.
- Perform cleanup after controlled security tests.

> **Lab note:** The incidents in this repository were intentionally generated as controlled security-monitoring exercises. They are not real-world attacks.

---

## Project Objectives

1. Build a working Wazuh Manager and endpoint-agent environment.
2. Monitor a Kali Linux endpoint from the Wazuh Manager.
3. Collect Linux `journald` events.
4. Monitor file integrity with Wazuh Syscheck/FIM.
5. Monitor system inventory with Wazuh Syscollector.
6. Investigate authentication, account-management, file-integrity and privileged-activity events.
7. Practice L1 alert triage and incident documentation.
8. Preserve evidence through screenshots and incident reports.

---

## Lab Architecture

```text
                 Wazuh Manager
                  Ubuntu VM
                       |
                       | Wazuh Agent Communication
                       |
                       v
                 Kali Linux
                  kali_2
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
     Journald        Syscheck     Syscollector
       Logs            FIM          Inventory
        |              |              |
        +--------------+--------------+
                       |
                       v
                 Wazuh Manager
                       |
                Decoders / Rules
                       |
                       v
                 Wazuh Alerts
                       |
                       v
             Threat Hunting / L1
                 Investigation
```

### Public repository note

The public version of this project should use **sanitized/example IP addresses and environment identifiers**. Actual private lab addresses, personal usernames, credentials, tokens, authentication keys and other sensitive information should not be published.

---

## Lab Environment

| Component | Role |
|---|---|
| Wazuh Manager | Central monitoring, analysis and alert management |
| Ubuntu VM | Wazuh Manager host |
| Kali Linux | Monitored endpoint |
| `kali_2` | Wazuh agent |
| VMware | Virtualization platform |
| Linux journald | Endpoint log source |
| Syscheck / FIM | File integrity monitoring |
| Syscollector | System inventory |

The captured lab used Wazuh agent ID `001` for `kali_2`.

---

## Wazuh Agent & Manager

The Kali endpoint was registered with the Wazuh Manager and monitored using the Wazuh agent service.

The agent service was verified during the project with:

```bash
sudo systemctl status wazuh-agent --no-pager
```

The Manager agent list was checked with:

```bash
sudo /var/ossec/bin/agent_control -l
```

The project also verified connectivity between the agent and Manager using ICMP and the Wazuh communication/enrollment ports.

---

## Log Collection

### Journald

The agent was configured to collect systemd journal events:

```xml
<localfile>
    <log_format>journald</log_format>
    <location>journald</location>
</localfile>
```

This provided endpoint evidence for events including:

- SSH authentication
- User creation
- User deletion
- Sudo activity

Recent journal events were investigated using commands such as:

```bash
sudo journalctl --since "10 minutes ago" --no-pager
```

SSH-specific activity was reviewed with:

```bash
sudo journalctl -u ssh --since "5 minutes ago" --no-pager
```

---

## File Integrity Monitoring

Wazuh Syscheck/FIM was enabled on the Kali endpoint.

The monitored configuration included system directories and the user's home directory, with realtime monitoring enabled for:

```text
/home/keerthick
```

The controlled FIM test used:

```bash
touch ~/wazuh_fim_test.txt
```

The file was then modified and eventually deleted as part of the test lifecycle.

Wazuh successfully detected:

```text
File added
     ↓
File modified / integrity changed
     ↓
File deleted
```

Relevant Wazuh rules captured in the project:

| Rule | Event |
|---|---|
| 554 | File added |
| 550 | Integrity checksum changed |
| 553 | File deleted |

---

## System Inventory

Wazuh Syscollector was enabled for endpoint inventory. The captured configuration included monitoring for:

- Hardware
- Operating system
- Network
- Packages
- Ports
- Processes
- Users
- Groups
- Services
- Browser extensions

This provides additional endpoint context during investigation.

---

# Threat Hunting & Incident Investigation

The investigation workflow used in this project was:

```text
Endpoint Activity
       ↓
Wazuh Agent
       ↓
Log Collection / FIM
       ↓
Wazuh Manager
       ↓
Decoder + Detection Rule
       ↓
Wazuh Alert
       ↓
Threat Hunting
       ↓
L1 Investigation
       ↓
Classification
       ↓
Resolution / Cleanup
```

During investigations, Wazuh event details were reviewed for fields such as:

- Agent
- Timestamp
- Source / destination
- Username
- Command
- Rule ID
- Rule level
- Decoder
- Log location
- File path
- MITRE ATT&CK information where available

Linux journal events were correlated with Wazuh alerts to validate what occurred on the endpoint.

---

# Incident Investigations

## INC-001 — SSH Brute-Force Detection

**Detection:** SSH brute-force pattern against a non-existent user.

| Field | Value |
|---|---|
| Wazuh Rule | 5712 |
| Rule Level | 10 |
| Service | SSH |
| Detection | Brute-force attempt against non-existent user |
| MITRE ATT&CK | T1110 — Brute Force |
| Tactic | Credential Access |
| Classification | Benign / Controlled Security Test |
| Status | Closed |

The investigation correlated repeated authentication failures, source information and the tested username.

**Evidence:** `evidence/event-01/`

**Report:** `incidents/INC-001-ssh-bruteforce.md`

---

## INC-002 — Successful SSH Authentication

**Detection:** Successful SSH authentication.

| Field | Value |
|---|---|
| Wazuh Rule | 5715 |
| Rule Level | 3 |
| Service | SSH |
| Detection | `sshd: authentication success` |
| Classification | Benign / Expected Activity |
| Status | Closed |

The endpoint journal confirmed that the SSH session was opened successfully.

**Evidence:** `evidence/event-02/`

**Report:** `incidents/INC-002-successful-ssh-authentication.md`

---

## INC-003 — New User Account Created

**Detection:** Creation of a new local user account.

| Field | Value |
|---|---|
| Wazuh Rule | 5902 |
| Rule Level | 8 |
| Detection | New user added to the system |
| Test Account | `wazuh_test` |
| MITRE ATT&CK | Create Account — Persistence |
| Classification | Benign / Authorized Test Activity |
| Status | Closed |

The investigation confirmed the account creation event, including UID/GID, home directory and shell information.

The temporary test account was removed after investigation.

**Evidence:** `evidence/event-03/`

**Report:** `incidents/INC-003_Wazuh_User_Account_Creation.docx`

---

## INC-004 — File Integrity Monitoring

**Detection:** Controlled file lifecycle monitored by Wazuh FIM.

| Rule | Event | Level |
|---|---|---:|
| 554 | File added | 5 |
| 550 | Integrity checksum changed | 7 |
| 553 | File deleted | 7 |

Test file:

```text
/home/keerthick/wazuh_fim_test.txt
```

The complete lifecycle was:

```text
Created
  ↓
Modified
  ↓
Deleted
```

The activity was intentionally generated for the laboratory exercise and was classified as benign/authorized.

**Evidence:** `evidence/event-04/`

**Report:** `incidents/INC-004-FIM-Incident-Report.docx`

---

## INC-005 — Successful Sudo to ROOT

**Detection:** Successful sudo execution as root.

| Field | Value |
|---|---|
| Wazuh Rule | 5402 |
| Rule Level | 3 |
| Source User | `keerthick` |
| Target User | `root` |
| Command | `/usr/bin/id` |
| Classification | Benign / Authorized Administrative Activity |
| Status | Closed |

The event demonstrated Wazuh's ability to detect successful sudo-to-root activity from journald.

**Evidence:** `evidence/event-05/`

**Report:** `incidents/INC-005-Successful-Sudo-to-ROOT.docx`

---

# MITRE ATT&CK Coverage

The project contains the following explicit MITRE ATT&CK mapping in the captured incident documentation:

| Incident | Technique | Tactic |
|---|---|---|
| INC-001 | T1110 — Brute Force | Credential Access |
| INC-003 | Create Account | Persistence |

For the other incidents, the repository documents the Wazuh detection and L1 investigation without assigning an unsupported technique.

---

# Evidence Structure

```text
evidence/
├── event-01/
├── event-02/
├── event-03/
├── event-04/
└── event-05/
```

Each event directory contains screenshots supporting the corresponding incident investigation.

The incident reports are stored under:

```text
incidents/
├── INC-001-ssh-bruteforce.md
├── INC-002-successful-ssh-authentication.md
├── INC-003_Wazuh_User_Account_Creation.docx
├── INC-004-FIM-Incident-Report.docx
└── INC-005-Successful-Sudo-to-ROOT.docx
```

---

# Wazuh Dashboard

The project can include sanitized screenshots of the Wazuh dashboard and Threat Hunting views as visual evidence.

Recommended public screenshots:

1. Wazuh dashboard overview.
2. Agent status / agent list.
3. Threat Hunting event view.
4. FIM event timeline.

Dashboard screenshots should be reviewed before publication to ensure that private IP addresses, personal usernames, tokens, credentials or other sensitive information are not visible.

---

# L1 SOC Investigation Approach

The project follows a basic L1 SOC workflow:

### 1. Detect

Identify a Wazuh alert or security-relevant event.

### 2. Validate

Open the event and verify the timestamp, user, source, target, command, file path or other relevant fields.

### 3. Correlate

Compare the Wazuh event with endpoint journal/log evidence.

### 4. Assess

Determine whether the behavior is expected, suspicious or malicious.

### 5. Respond

Perform appropriate containment or cleanup when required.

### 6. Document

Record the evidence, investigation, classification and final disposition.

---

# Key Findings

The lab demonstrated that Wazuh can provide useful endpoint visibility for:

- SSH authentication activity.
- Repeated SSH authentication failures.
- Local account creation.
- Local account deletion.
- File creation, modification and deletion.
- File integrity changes and checksum changes.
- Successful sudo-to-root activity.
- Endpoint system inventory.

The project also demonstrated an important SOC principle:

> **An alert is not automatically a security incident.**

Several alerts in this lab were intentionally generated. The L1 investigation therefore focused on validating the activity and determining whether escalation was required.

---

# Lessons Learned

### 1. Alert triage requires context

A high-severity rule does not automatically mean that an attack occurred. Analyst context and supporting evidence are required.

### 2. Endpoint logs are important

Wazuh alerts were correlated with Linux journald events to understand what actually happened on the endpoint.

### 3. FIM provides event sequences

File integrity monitoring can show a complete lifecycle rather than only a single event.

### 4. Connectivity matters

The Wazuh agent must be able to communicate with the Manager for centralized monitoring. Network routing problems can cause an otherwise healthy agent service to appear disconnected.

### 5. Cleanup is part of a controlled security lab

Temporary test accounts and files were removed after investigation so the endpoint could return to its expected state.

---

# Project Status

**Status: Completed**

Completed areas:

- Wazuh Manager and agent setup
- Endpoint log collection
- Journald monitoring
- File Integrity Monitoring
- System inventory
- Threat hunting
- Five controlled incident investigations
- L1 alert triage
- Incident documentation
- Evidence collection

---

# Public Repository Security

Before publishing this project to GitHub, review every file and screenshot.

Do **not** publish:

- Passwords
- API keys
- Access tokens
- Wazuh agent authentication keys
- SSH private keys
- Secrets
- Credentials
- Sensitive company information
- Personal information that is not required for the project

Private lab IP addresses and environment-specific details should preferably be sanitized in the public version.

A `.gitignore` file should also be used to prevent accidental publication of local secrets and temporary files.

---

# Conclusion

This project demonstrates a practical Wazuh-based SOC workflow from endpoint monitoring through alert detection, threat hunting, L1 investigation and incident documentation.

The five investigations provide coverage across authentication attacks, successful authentication, account management, file integrity and privileged activity while keeping the project focused on practical SOC analysis rather than adding unnecessary components.

---
