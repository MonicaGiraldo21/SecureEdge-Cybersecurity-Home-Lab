# 02 | Active Directory and DNS Deployment

**Windows Server 2022 · AD DS · DNS · Domain Authentication**

## Objective

Deploy a Windows Server domain controller to centralise
identity management, authentication and internal DNS
resolution within the SecureEdge environment.

## Server Configuration

| Parameter | Configuration |
|---|---|
| Hostname | SEC-DC01 |
| Operating System | Windows Server 2022 |
| Domain | secureedge.test |
| IPv4 Address | 10.10.10.10 |
| Server Roles | AD DS and DNS |

## Implementation

- Installed Active Directory Domain Services.
- Promoted SEC-DC01 to a domain controller.
- Created the secureedge.test forest and domain.
- Configured internal DNS resolution.
- Joined WS01 and FS01 to the domain.
- Tested domain user authentication.

## Security Considerations

Centralised authentication enables consistent identity
management, security policy enforcement and access
revocation across domain-joined devices.

## Technical Evidence

### 1. Domain Controller Configuration

### 2. Active Directory Structure

### 3. DNS Configuration and Resolution

### 4. Domain Authentication Validation
