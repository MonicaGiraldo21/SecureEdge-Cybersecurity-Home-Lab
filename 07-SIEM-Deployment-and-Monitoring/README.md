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

### 5. Centralised Log Monitoring

### 6. Security Event Investigation

## Validation

| Test | Result |
|---|---|
| Ubuntu Server deployment | Completed|
| Wazuh service availability | Completed |
| Dashboard accessibility | Dashboard accessed|
| Endpoint connectivity | Pending |
| Security event collection | Pending |
| Security event investigation | Pending |

## Outcome

In progress.

---

[Return to Project Portfolio](../README.md)
