# 08 | SOC Detection and Incident Investigation

**Wazuh · SIEM · Threat Hunting · Detection Engineering · Incident Response**

## Objective

Develop practical Security Operations Centre (SOC) skills
by simulating suspicious activity in a controlled environment,
creating custom detection rules, investigating security
alerts and documenting recommended incident response actions.

## Infrastructure

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh 5.0 |
| SIEM Server | SIEM01 |
| SIEM IP Address | 10.10.10.40 |
| Domain Controller | SEC-DC01 |
| Windows Workstation | WS01 |
| File Server | FS01 |
| Domain | secureedge.test |
| Virtualisation | Hyper-V |
| Network | SecureEdge-LAN |

## Implementation

- Configure custom security detection rules.
- Simulate suspicious activity in an isolated environment.
- Collect and analyse Windows security events.
- Investigate potential indicators of compromise.
- Assess alert severity and potential business impact.
- Document incident response recommendations.
- Validate detection effectiveness.


## Technical Evidence

### 1. Unexpected User Account Creation

**Objective**

Identify unexpected account creation that could indicate
an attempt to establish persistent access.

**Investigation**

Windows Security Event ID 4720 was identified
through Wazuh Threat Hunting following the creation
of a local user account.

|<img width="658" height="342" alt="8 Unexpected-User-Account-Creation" src="https://github.com/user-attachments/assets/277c9dd4-fe91-4d2c-aca3-d9bd88289f01" />


### 2. Privileged Group Membership Modification

**Event Correlation**

Further investigation identified that the newly
created account was added to the local Administrators
group approximately four minutes later.This sequence could indicate an attempt to establish
persistence and escalate privileges.

<img width="777" height="469" alt="9 User-added-to-Administrators" src="https://github.com/user-attachments/assets/7736bd1d-5735-42c4-8844-b21303f53356" />

**Investigation**

<img width="964" height="575" alt="6 detecting-event" src="https://github.com/user-attachments/assets/dbb26de0-7e04-484f-ac47-d124d5b0440b" />

<img width="671" height="562" alt="7 Finding-Alert" src="https://github.com/user-attachments/assets/fb76828b-b29a-4113-b8d3-386e97ff4633" />



**Recommended Response**

- Verify whether the privilege assignment was authorised.
- Identify the account responsible for the modification.
- Review recent activity associated with both accounts.
- Remove unauthorised privileges if confirmed.
---

### 3. Security Event Log Cleared

**Objective**

Detect potential attempts to conceal suspicious activity
through the removal of Windows security audit records.

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Windows Event ID | 1102 |
| Event Source | Windows Security |
| Security Category | Defence Evasion |
| Planned Severity | Critical |

**Investigation**

Pending.

**Recommended Response**

- Identify the account responsible for clearing the log.
- Preserve available centralised security records.
- Review activity preceding the event.
- Investigate potential account compromise.

---

### 4. Suspicious PowerShell Execution

**Objective**

Identify potentially suspicious PowerShell activity
through script block logging and command analysis.

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Windows Event ID | 4104 |
| Event Source | PowerShell Operational |
| Security Category | Execution |
| Planned Severity | High |

**Investigation**

Pending.

**Recommended Response**

- Review the recorded script content.
- Identify the initiating user and process.
- Determine whether execution was authorised.
- Investigate related endpoint activity.

---

### 5. Windows Firewall Disabled

**Objective**

Detect changes to Windows Firewall protection that
could increase endpoint exposure to network threats.

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Windows Event ID | 4950 |
| Event Source | Windows Security |
| Security Category | Defence Evasion |
| Planned Severity | High |

**Investigation**

Pending.

**Recommended Response**

- Confirm the affected firewall profile and setting.
- Identify the origin of the configuration change.
- Restore approved firewall settings if required.
- Review network activity during the exposure period.

---

### 6. Repeated Authentication Failures

**Objective**

Detect repeated failed authentication attempts that
could indicate password guessing or brute-force activity.

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Windows Event ID | 4625 |
| Detection Threshold | 3 failure findings |
| Detection Window | 5 minutes |
| Security Category | Credential Access |
| Planned Severity | High |

**Investigation**

Pending.

**Recommended Response**

- Identify targeted user accounts.
- Review authentication sources and timestamps.
- Investigate the frequency of failed attempts.
- Review account lockout controls.

---

### 7. Successful Logon Following Failed Attempts

**Objective**

Correlate failed and successful authentication events
to identify potential account compromise.

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Windows Event IDs | 4625 and 4624 |
| Event Source | Windows Security |
| Detection Type | Event Correlation |
| Planned Severity | High |

**Investigation**

Pending.

**Recommended Response**

- Correlate usernames, timestamps and logon types.
- Validate the successful authentication with the user.
- Review activity following the successful logon.
- Initiate account containment if compromise is confirmed.

---

### 8. Sensitive File Modification

**Objective**

Detect unexpected modifications to sensitive files
using Wazuh File Integrity Monitoring (FIM).

| Detection Parameter | Configuration |
|---|---|
| Target Endpoint | WS01 |
| Detection Source | Wazuh FIM |
| Monitoring Type | File Integrity Monitoring |
| Security Category | Data Integrity |
| Planned Severity | High |

**Investigation**

A controlled payroll manipulation scenario was conducted
to evaluate the effectiveness of File Integrity Monitoring
(FIM) in detecting unauthorised changes to sensitive data.

**Monitoring Configuration**

Configured the Wazuh Agent on WS01 to monitor a dedicated
directory in real time and report changes to file contents.

```xml
<directories realtime="yes" report_changes="yes">C:\SensitiveData</directories>
```

**Investigation Findings**

| Parameter | Finding |
|---|---|
| Affected Endpoint | WS01 |
| Monitored File | `C:\SensitiveData\Payroll.txt` |
| Detection Method | File Integrity Monitoring |
| Monitoring Mode | Real-time |
| Original Salary | $65,000 |
| Modified Salary | $95,000 |
| Financial Difference | $30,000 |
| CIA Triad Principle | Integrity |
| Detection Result | Successful |

The modification was identified through the Wazuh FIM
dashboard. Examination of the `file.diff` field revealed
the original and modified salary values.

**Technical Evidence**

<img width="795" height="422" alt="10 File-Manipulation" src="https://github.com/user-attachments/assets/ed981b6d-dd60-4e54-bb3f-d05841bae486" />

<img width="952" height="562" alt="11 File-Manipulation2" src="https://github.com/user-attachments/assets/a2140f69-2640-4bf9-b4f1-999c9750b9c3" />



**Security Assessment**

Unauthorised modification of payroll information could
result in financial fraud, inaccurate financial reporting
and loss of confidence in business records.

Content change monitoring provided additional context
by identifying the specific information modified during
the simulation.

**Recommended Security Controls**

- Restrict write permissions to authorised personnel.
- Implement approval workflows for payroll modifications.
- Monitor critical files for unexpected changes.
- Investigate the user and process responsible for modifications.
- Restrict access to monitoring logs containing sensitive data.

**Classification**

True Positive — Authorised simulation.

**Recommended Response**

- Identify the modified file and associated user.
- Review file changes and available integrity records.
- Validate whether the modification was authorised.
- Restore a trusted version if necessary.

## Validation

| Detection Test | Result |
|---|---|
| Privileged group modification | Pending |
| User account creation | Pending |
| Security log clearing detection | Pending |
| Suspicious PowerShell detection | Pending |
| Firewall configuration monitoring | Pending |
| Repeated authentication failures | Pending |
| Authentication event correlation | Pending |
| File integrity monitoring | Pending |

## Skills Demonstrated

- Security information and event management
- Security event analysis
- Threat hunting
- Custom detection engineering
- Windows security auditing
- Authentication event correlation
- File integrity monitoring
- Incident triage and response
- Security investigation documentation

## Outcome

In progress.

## Lab Disclaimer

All security scenarios are designed for an isolated
and authorised cybersecurity home lab environment.
Detection severities are assigned for training purposes
and are subject to validation during each investigation.

---

[Return to Project Portfolio](../README.md)
