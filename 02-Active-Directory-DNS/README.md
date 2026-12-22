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
Configured SEC-DC01 as the primary domain controller
for the secureedge.test domain, providing centralised
authentication and internal DNS services.

<img width="696" height="431" alt="06-Network-Configuration-Verification" src="https://github.com/user-attachments/assets/5bc8aced-82cf-4dd8-a48a-08f5eac55b85" />




### 2. Active Directory Structure

Verified SEC-DC01 as a domain controller and Global Catalog
server within the secureedge.test domain.

Organised departmental and infrastructure objects into
dedicated OUs to support administrative delegation and
targeted Group Policy deployment.

<img width="663" height="392" alt="04- Active-Directory structure and domain controller" src="https://github.com/user-attachments/assets/82d13137-c90f-4123-9a4a-02e4623ab4e3" />


### 3. DNS Configuration and Resolution

Verified the secureedge.test forward lookup zone and
confirmed that all domain-joined systems had the expected
IPv4 host (A) records.

Internal DNS supports hostname resolution and Active
Directory service discovery.

<img width="663" height="392" alt="05-DNS-Forward-Lookup-Zone" src="https://github.com/user-attachments/assets/a5f54955-b134-420c-9422-39c30a026794" />


### 4. Domain Authentication Validation

Verified domain authentication from WS01 using a standard
domain user account. Confirmed the authenticated identity,
logon server and DNS domain through command-line validation.

<img width="491" height="363" alt="05-Domain-validation" src="https://github.com/user-attachments/assets/f6e680ca-ba43-493c-a480-7d0594fcb930" />





| Validation | Result |
|---|---|
| Workstation | WS01 |
| Domain User | SECUREEDGE\andrew |
| Logon Server | SEC-DC01 |
| Domain | secureedge.test |


### 5. Active Directory Service Discovery

Validated DNS SRV records using nslookup to confirm
that domain clients can discover the domain controller
providing LDAP services over TCP port 389.

<img width="741" height="280" alt="06-DNS-Service-Discovery" src="https://github.com/user-attachments/assets/ac493db7-5bad-4a72-87b3-6f2cf9b6fc36" />


## Security and Privacy

All demonstrations are conducted in an isolated virtual
lab using simulated organisational data. Sensitive
identifiers and credentials are redacted from published
technical evidence.
