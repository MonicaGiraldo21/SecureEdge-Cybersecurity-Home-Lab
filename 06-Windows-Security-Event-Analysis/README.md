# 06 | Windows Security Event Analysis

**Windows Event Viewer · Security Monitoring · Log Analysis · SOC Operations**

## Objective

Investigate Windows security events to identify account
changes, authentication failures and successful logons
within an Active Directory environment.

## Infrastructure

| Component | Configuration |
|---|---|
| Domain Controller | SEC-DC01 |
| Workstation | WS01 |
| Domain | secureedge.test |
| Monitoring Tool | Windows Event Viewer |
| Log Source | Windows Security Logs |

## Investigation Scenario

Following a simulated employee departure, investigate
security logs to verify account deactivation and identify
subsequent authentication activity.

## Events Under Investigation

| Event ID | Description |
|---|---|
| 4725 | User account disabled |
| 4625 | Failed logon |
| 4624 | Successful logon |

## Technical Evidence

### 1. Account Deactivation — Event ID 4725

Investigated an account deactivation event recorded
on the domain controller.

| Field | Finding |
|---|---|
| Subject | SECUREEDGE\Administrator |
| Target Account | SECUREEDGE\juliana |
| Host | SEC-DC01 |
| Timestamp | 21 December 2026, 7:55:19 PM |
| Audit Result | Success |

**Analysis**

The event confirms that the administrator successfully
disabled Juliana's account. The activity is consistent
with the simulated employee offboarding scenario.



### 2. Failed Authentication — Event ID 4625

Investigated a failed interactive logon attempt involving
a previously disabled employee account.


<img width="574" height="555" alt="Screenshot 2026-12-22 140903" src="https://github.com/user-attachments/assets/a819c1db-cd44-4a2f-a684-f5593f83c9fd" />


**Analysis**

Correlated the failed authentication event with the
previous account deactivation event (4725).

The failure code confirmed that authentication was
rejected because the account was disabled, validating
the offboarding control.

### 3. Successful Network Authentication — Event ID 4624

Investigated a successful network logon recorded
on the domain controller.

<img width="573" height="599" alt="image" src="https://github.com/user-attachments/assets/597df33d-af93-4bc9-ade9-a9a698cfb95b" />

**Analysis**

The event confirms that Andrew's account successfully
established a network logon session on the domain
controller.

The elevated token warrants further investigation to
determine whether the account's privileges and activity
were consistent with its intended role.




### 4. Administrative Password Reset — Event ID 4724

Investigated a successful password reset performed
by a domain administrator.

<img width="556" height="544" alt="Screenshot 2026-12-22 142206" src="https://github.com/user-attachments/assets/0992b7ea-6448-40fe-b05f-d01701d91837" />


**Analysis**

The event confirms that a privileged account successfully
reset an employee's password.

**Security Considerations**

Administrative password resets should be monitored to
identify potential account compromise or misuse of
privileged access. Unexpected activity should be
investigated against authorised password reset requests.


## Investigation Summary

| Security Event | Status |
|---|---|
| Account deactivation | Verified |
| Failed authentication | Pending |
| Successful authentication | Pending |

## Skills Demonstrated


- Windows security log analysis
- Security event identification
- Account activity monitoring
- Authentication troubleshooting
- Investigation documentation

## Expected Outcome

Develop practical security monitoring skills by
correlating Windows security events and distinguishing
expected administrative activity from potentially
suspicious behaviour.

---

[Return to Project Portfolio](../README.md)
