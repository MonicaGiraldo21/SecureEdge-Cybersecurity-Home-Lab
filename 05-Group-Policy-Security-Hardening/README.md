**Active Directory · Group Policy · Endpoint Security · System Hardening**

## Objective

Implement centralised workstation security controls through
Group Policy to reduce unauthorised access, data leakage
and endpoint security risks.

## Infrastructure

| Component | Configuration |
|---|---|
| Domain Controller | SEC-DC01 |
| Target Workstation | WS01 |
| Domain | secureedge.test |
| Target OU | Workstations |
| GPO | GPO-Workstation-Security-Hardening |

## Security Control Design

| Security Control | Configuration |
|---|---|
| Automatic Screen Lock | 300 seconds |
| Removable Storage | Deny read, write and execute |
| Windows Firewall | Enable all three profiles |

## Implementation

- Created a dedicated workstation security GPO.
- Linked the GPO to the Workstations OU.
- Configured computer-based security policies.
- Scoped security controls to employee workstations.

## Technical Evidence

### 1. Automatic Screen Lock

Configured a five-minute inactivity limit to reduce
the risk of unauthorised access to unattended workstations.

<img width="586" height="419" alt="10-Automatic-screen-locked" src="https://github.com/user-attachments/assets/4a322cee-55cc-41c9-a56d-c2422a06c7f0" />


### 2. Removable Storage Restrictions

Restrict read, write and execution permissions on
removable disks to reduce the risk of data exfiltration
and malware introduction.

<img width="808" height="425" alt="11-USB-Group-Policy" src="https://github.com/user-attachments/assets/078d52d6-0b99-4b0d-9235-467527d290b7" />


### 3. Windows Firewall Enforcement

Verified Windows Defender Firewall enforcement across
Domain, Private and Public profiles using netsh.

All profiles were enabled with default inbound traffic
blocked and outbound traffic allowed.


<img width="958" height="670" alt="Screenshot 2026-12-22 135424" src="https://github.com/user-attachments/assets/0ab9fbaa-4cd1-422b-a5f2-d373df03b19e" />


<img width="921" height="347" alt="Screenshot 2026-12-22 135446" src="https://github.com/user-attachments/assets/05e1d81b-d138-4386-b8fb-a782e3c163ee" />



## Validation

Verified the application of workstation security policies
using command-line tools and Windows Registry queries.

| Security Control | Validation Method | Result |
|---|---|---|
| Group Policy application | gpresult | Applied |
| Automatic screen lock | Registry query | 300 seconds |
| Removable storage restrictions | Registry query | Enabled |
| Windows Firewall | netsh advfirewall | All profiles enabled |

<img width="1020" height="124" alt="Screenshot 2026-12-22 135623" src="https://github.com/user-attachments/assets/a784f52b-7b54-40fb-bc47-5d639b75aeee" />

<img width="1015" height="172" alt="Screenshot 2026-12-22 135706" src="https://github.com/user-attachments/assets/5d7dd124-06fa-4e75-9c6f-b6b6b7de5127" />



## Security Principles

- Defence in depth
- Centralised security management
- Attack surface reduction
- Data protection

## Outcome

Implemented and verified a centrally managed workstation
security baseline using Group Policy, covering automatic
session locking, removable storage restrictions and
firewall enforcement.



---

[Return to Project Portfolio](../README.md)
