[SecureEdge-Lab-01.docx](https://github.com/user-attachments/files/36700810/SecureEdge-Lab-01.docx)# 07 | SIEM Deployment and Security Monitoring

**Wazuh · Ubuntu Server · SIEM · Log Analysis · Threat Detection**

## Objective

Deploy a centralised Security Information and Event
Management (SIEM) solution using Wazuh to collect,
monitor and analyse security events across the
SecureEdge environment.

## Infrastructure

| Component | Configuration |
|---|---|
| SIEM Server | SIEM01-Wazuh |
| Operating System | Ubuntu Server 24.04 LTS |
| Virtualisation | Hyper-V |
| IP Address (Planned) | 10.10.10.40 |
| Virtual Processors | 4 |
| Memory | 8 GB |
| Storage | 120 GB |
| SIEM Platform | Wazuh |
| Domain | secureedge.test |

## Implementation

- Configure a dedicated Ubuntu Server virtual machine.
- Deploy the Wazuh central components.
- Configure endpoint monitoring agents.
- Collect Windows security event logs.
- Investigate authentication and account management events.
- Validate centralised security monitoring.

## Technical Evidence

### 1. Ubuntu Server Deployment

Configured a dedicated Linux virtual machine to host
the Wazuh security monitoring platform.

<img width="725" height="350" alt="1  Ubuntu Server Deployment" src="https://github.com/user-attachments/assets/239b5ef4-46f1-4231-801f-c26f4ce0c5a5" />



### 2. Wazuh Installation

Deployed Wazuh using the all-in-one installation
architecture on Ubuntu Server.

Verified that the Wazuh Manager, Indexer and
Dashboard services were active and running
using systemctl.

<img width="1018" height="132" alt="2  Wazuh-Installation" src="https://github.com/user-attachments/assets/81f42885-80ed-4033-9d5f-b1f45b7d849a" />


### 3. Wazuh Dashboard

Successfully accessed the Wazuh web dashboard
through HTTPS and authenticated using the
administrator account.

Verified the availability of the centralised
security monitoring interface in preparation
for endpoint integration and security event analysis.

<img width="1686" height="1203" alt="3 Wazuh-dashboard" src="https://github.com/user-attachments/assets/6f054cdc-5ddd-49c5-b0b0-cf5de862fbf2" />

### Network Configuration and Connectivity

Configured a static IPv4 address on the Ubuntu
SIEM server using Netplan and connected it to
the isolated SecureEdge-LAN virtual switch.

Validated network connectivity using ICMP and
confirmed DNS resolution of the domain controller.

<img width="611" height="333" alt="4 Validation-Wazuh-controller" src="https://github.com/user-attachments/assets/2906d527-40b0-44af-b362-c0b6737bd12e" />



### 4. Endpoint Agent Deployment

Installed and enrolled the Wazuh Agent on WS01
using an enrolment token.

Verified successful communication between the
Windows workstation and the Wazuh Manager through
the centralised dashboard.

<img width="1308" height="199" alt="5  Agent deployment wazuh" src="https://github.com/user-attachments/assets/dcb1a3d6-9dc9-4d16-8521-e4b00a7f406e" />




### 5. Security Event Investigation

### Detection Scenario — Repeated Authentication Failures

**Objective**

Detect potentially suspicious authentication activity
on a monitored Windows workstation.

**Detection Configuration**

|<img width="1308" height="199" alt="5  Monitoring-Alert" src="https://github.com/user-attachments/assets/908a9796-6ef4-4f1b-8797-9923f97f095b" />


**Simulation**

Generated controlled failed authentication attempts
on WS01 to simulate suspicious login activity.

**Investigation**

Reviewed authentication failure findings through
the Threat Hunting dashboard and correlated them
with the custom monitor alert.

**Result**

Successfully triggered a high-severity alert after
the configured detection threshold was reached.

**Security Recommendation**

Implement an appropriate account lockout policy
and investigate repeated authentication failures
for potential brute-force activity.

## Validation

| Test | Result |
|---|---|
| Ubuntu Server deployment | Passed |
| Wazuh service availability | Passed |
| Dashboard accessibility | Passed |
| Endpoint connectivity | Passed |
| Security event collection | Passed |
| Custom alert generation | Passed |
| Authentication event investigation | Passed |

## Outcome

Successfully deployed a centralised SIEM solution,
integrated a Windows endpoint and implemented a
custom detection rule for repeated authentication
failures.

Demonstrated practical skills in Linux administration,
endpoint monitoring, log analysis, detection engineering
and security event investigation.
