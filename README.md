# SecureEdge | Cybersecurity Home Lab

**Active Directory · Network Security · Identity and Access Management**

A simulated enterprise environment built with Microsoft Hyper-V
to develop practical experience in infrastructure security,
access control and security operations.

## Environment Architecture

```mermaid
flowchart TD
    A["SecureEdge-LAN — 10.10.10.0/24"]
    A --- B["SEC-DC01 — Active Directory & DNS"]
    A --- C["WS01 — Windows 11"]
    A --- D["FS01 — File Server"]

    style A fill:#16324F,color:#ffffff
    style B fill:#176B87,color:#ffffff
    style C fill:#176B87,color:#ffffff
    style D fill:#176B87,color:#ffffff
```

## Project Portfolio

| Lab | Technical Focus | Status |
|---|---|---|
| 01 | [Network Infrastructure and Isolation](./01-Network-Infrastructure/) | Completed |
| 02 | Active Directory and DNS | Implemented |
| 03 | Identity and Group Management | Implemented |
| 04 | File Server and Access Control | In progress |
| 05 | Group Policy and Security Hardening | Planned |
| 06 | Windows Security Event Analysis | Planned |
| 07 | SIEM Deployment and Monitoring | Planned |

## Featured Troubleshooting

### Investigating a File Access Restriction

**Problem:** An authorised Finance employee could read
files but could not create or modify them.

**Investigation:** Reviewed Active Directory group membership,
NTFS permissions and Effective Access.

**Root cause:** Missing security group permissions at the
SMB share level.

**Resolution:** Granted the Finance security group Change
and Read permissions, restoring authorised write access
while maintaining least privilege.

## Technical Skills

| Area | Technologies and Concepts |
|---|---|
| Infrastructure | Hyper-V, Windows Server 2022, Windows 11 |
| Networking | IPv4, DNS, Network Isolation |
| Identity | Active Directory, Security Groups, OUs |
| Access Control | RBAC, NTFS, SMB, Least Privilege |
| Troubleshooting | Effective Access, Permissions Analysis |

## Author

**Monica Giraldo**  
Cyber Security Student | Perth, Western Australia

[GitHub Profile](https://github.com/MonicaGiraldo21)
