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

### 2. Virtual Machine Deployment

### 3. Connectivity Validation
