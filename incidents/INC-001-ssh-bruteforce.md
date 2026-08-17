# INC-001 — SSH Brute-Force Detection Against Non-Existent User

## Ticket Information

- **Ticket ID:** INC-001
- **Title:** SSH Brute-Force Detection — Non-Existent User
- **Status:** Closed
- **Severity:** Medium
- **Affected Asset:** `kali_2`
- **Service:** SSH
- **Wazuh Rule ID:** 5712
- **Wazuh Rule Level:** 10
- **Detection:** `sshd: brute force trying to get access to the system. Non existent user.`
- **MITRE ATT&CK:** T1110 — Brute Force
- **MITRE Tactic:** Credential Access

## 1. Alert Summary

Wazuh detected repeated SSH authentication attempts against a non-existent user account on the monitored Kali Linux endpoint.

## 2. Observed Evidence

The Wazuh event showed:

- **Agent:** `kali_2`
- **Target IP:** `<TARGET_IP>`
- **Source IP:** `<SOURCE_IP>`
- **Source user:** `wronguser`
- **Decoder:** `sshd`
- **Location:** `journald`
- **Rule ID:** `5712`
- **Rule level:** `10`
- **Rule frequency:** `8`
- **Rule description:** `sshd: brute force trying to get access to the system. Non existent user.`
- **MITRE technique:** `T1110`
- **MITRE tactic:** `Credential Access`

The corresponding endpoint log recorded repeated failed authentication attempts for the non-existent user.

## 3. L1 Investigation

The source-specific Wazuh search showed multiple authentication failures associated with the same source IP.

A search for successful authentication from the same source during the investigated period did **not** identify a successful login.

A search for the username showed that the activity was associated with the same non-existent test account, `wronguser`.

The activity was generated intentionally as part of the controlled Wazuh security-monitoring laboratory.

## 4. L1 Assessment

**Classification:** Benign / Controlled Security Test

Although Wazuh correctly detected the behavior as a brute-force pattern, the activity was known laboratory activity rather than an actual attack.

## 5. Response

No containment or remediation was required because the activity was intentionally generated for testing.

## 6. Disposition

**Closed — Benign / Controlled Security Test**

## 7. Evidence

Recommended evidence for this ticket:

1. Wazuh Events view showing repeated SSH authentication failures.
2. Expanded Wazuh Rule 5712 event showing source, target, rule, and MITRE information.
3. Source-specific investigation showing the authentication events.
4. Username-specific investigation showing activity for `wronguser`.

> Before publishing evidence to GitHub, sanitize private IP addresses, hostnames, usernames, timestamps if necessary, and other environment-specific information.
