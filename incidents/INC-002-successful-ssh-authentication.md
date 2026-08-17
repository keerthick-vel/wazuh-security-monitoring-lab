# INC-002 — Successful SSH Authentication

## Ticket Information

- **Ticket ID:** INC-002
- **Title:** Successful SSH Authentication
- **Status:** Closed
- **Severity:** Low
- **Affected Asset:** `kali_2`
- **Service:** SSH
- **Wazuh Rule ID:** 5715
- **Wazuh Rule Level:** 3
- **Detection:** `sshd: authentication success`
- **MITRE ATT&CK:** No technique identified in the captured event

## 1. Alert Summary

Wazuh detected a successful SSH authentication on the monitored Kali Linux endpoint.

## 2. Observed Evidence

The Kali SSH journal recorded:

```text
Accepted password for keerthick from <SOURCE_IP> port <SOURCE_PORT> ssh2
pam_unix(sshd:session): session opened for user keerthick
```

Wazuh recorded:

- **Agent:** `kali_2`
- **Destination user:** `keerthick`
- **Source IP:** `<SOURCE_IP>`
- **Source port:** `<SOURCE_PORT>`
- **Decoder:** `sshd`
- **Location:** `journald`
- **Rule ID:** `5715`
- **Rule level:** `3`
- **Rule description:** `sshd: authentication success`
- **Rule group:** `authentication_success`

## 3. L1 Investigation

The event represents a successful SSH authentication for the valid account `keerthick`.

The corresponding endpoint journal confirms that the SSH session was opened successfully.

The source IP in the Wazuh event was correlated with the source used during the controlled lab SSH test.

No evidence in this event indicated a failed authentication sequence, brute-force detection, or unauthorized account usage.

## 4. L1 Assessment

**Classification:** Benign / Expected Activity

The successful authentication was intentionally generated as part of the controlled Wazuh security-monitoring laboratory.

## 5. Response

No containment or remediation was required.

## 6. Disposition

**Closed — Benign / Expected Activity**

## 7. Evidence

Recommended evidence for this ticket:

1. Kali journal showing successful SSH authentication.
2. Wazuh Events view showing Rule 5715.
3. Expanded Wazuh event showing authentication details.

> Before publishing evidence to GitHub, sanitize private IP addresses, hostnames, usernames, timestamps if necessary, and other environment-specific information.
