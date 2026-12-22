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

<!-- Screenshot: Event 4725 -->

### 2. Failed Authentication — Event ID 4625

Investigate failed authentication attempts and analyse
the associated failure reason, status codes, logon type
and affected account.

<!-- Screenshot: Event 4625 -->

### 3. Successful Authentication — Event ID 4624

Review successful authentication events to establish
a baseline for legitimate user activity and compare
successful and failed logon attempts.

<!-- Screenshot: Event 4624 -->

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
