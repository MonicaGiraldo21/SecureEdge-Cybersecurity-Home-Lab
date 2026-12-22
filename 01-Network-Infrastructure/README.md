# 01 | Network Infrastructure and Isolation

**Hyper-V · IPv4 · DNS · Network Isolation**

## Objective

Design and deploy an isolated virtual network to support
enterprise infrastructure and cybersecurity testing.

## Network Configuration

| Parameter | Configuration |
|---|---|
| Virtual switch | SecureEdge-LAN |
| Switch type | Private |
| Network | 10.10.10.0/24 |
| DNS server | 10.10.10.10 |

## Infrastructure

| Hostname | IP Address | Role |
|---|---|---|
| SEC-DC01 | 10.10.10.10 | Domain Controller and DNS |
| WS01 | 10.10.10.20 | Windows 11 Workstation |
| FS01 | 10.10.10.30 | File Server |

## Implementation

- Deployed three virtual machines using Microsoft Hyper-V.
- Configured an isolated private virtual switch.
- Assigned static IPv4 addresses and internal DNS settings.
- Tested network connectivity between virtual machines.

## Security Decision

A private virtual switch was selected to restrict
communication to the lab virtual machines and prevent
direct access to the physical network.

## Technical Evidence

### 1. Network Isolation
Configured a private Hyper-V virtual switch to isolate
the lab environment from the physical network while
allowing communication between connected virtual machines.


<img width="721" height="378" alt="01- Private virtual switch" src="https://github.com/user-attachments/assets/85655e54-0c2c-4bd8-85c0-c8b249966f4e" />

---

[Return to Project Portfolio](../README.md)


### 2. Virtual Machine Deployment
Deployed three virtual machines with dedicated roles
to simulate an enterprise environment. Separating domain
services, file storage and client operations supports
security, manageability and fault isolation.


<img width="623" height="164" alt="02-VM-Deployment" src="https://github.com/user-attachments/assets/0ced8b3d-1a8e-4db4-9e70-66a1e5f38234" />

### 3. IP Addressing and DNS Configuration

Verified the workstation's static IPv4 address, subnet
mask and internal DNS configuration using `ipconfig /all`.


<img width="756" height="484" alt="04-ServerHostname" src="https://github.com/user-attachments/assets/01f3e86f-0a30-45d0-a06f-5806735a64c2" />




### 4. Connectivity Validation

Verified connectivity from WS01 to the domain controller
and file server using ICMP. Confirmed internal DNS resolution
using `nslookup`.

| Test | Expected Result | Status |
|---|---|---|
| Domain Controller | 10.10.10.10 reachable | Passed |
| File Server | 10.10.10.30 reachable | Passed |
| DNS Resolution | FS01 resolves to 10.10.10.30 | Passed |



<img width="519" height="522" alt="image" src="https://github.com/user-attachments/assets/1e60c794-7c14-4dc7-9ca3-a201db796590" />

## Outcome

Established an isolated virtual infrastructure supporting
centralised authentication, file services and future
security monitoring activities.

