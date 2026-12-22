# 03 | Identity and Access Management

**Active Directory · RBAC · Least Privilege · Identity Lifecycle**

## Objective

Implement centralised identity management and role-based
access control using Active Directory security groups,
including employee access provisioning and offboarding.

## Identity Architecture

| Department | Security Group |
|---|---|
| Finance | GG_Finance |
| Human Resources | GG_HR |
| Management | GG_Management |
| Sales | GG_Sales |

## Implementation

- Organised user accounts into departmental OUs.
- Created global security groups.
- Assigned group membership according to job roles.
- Implemented group-based access management.

## Security Principles

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Centralised Identity Management

## Technical Evidence

### 1. Access Provisioning

Assigned Finance employees to the GG_Finance security
group to manage departmental resource access centrally
and minimise individual permission assignments.

Verified group membership before initiating the
simulated employee offboarding process.

<img width="570" height="358" alt="10- Security-Group" src="https://github.com/user-attachments/assets/fcbe536f-0ecc-4633-82b7-5b6b9df1c820" />


### 2. Employee Offboarding

Simulate an employee departure by disabling Juliana
Martin's Active Directory account and removing her
membership from GG_Finance.

Retain the disabled account for auditing and
administrative review.

<img width="444" height="415" alt="07- Employee-Offboarding" src="https://github.com/user-attachments/assets/33497587-fb38-45e9-9645-534589e9afc5" />


### 3. Access Revocation Validation

Attempted a new domain sign-in from WS01 using
the former employee's credentials.

Windows denied authentication, confirming that
account deactivation prevented a new domain session.


<img width="586" height="532" alt="08-Account-Disabled" src="https://github.com/user-attachments/assets/23871b14-8481-4860-a256-6e0ad99219ff" />

## Validation

| Security Control | Result |
|---|---|
| Finance security group membership | Verified |
| Active Directory account deactivation | Passed |
| Disabled account authentication attempt | Access denied |

## Outcome

Successfully demonstrated centralised identity management,
role-based access provisioning and employee offboarding
within an Active Directory environment.

Validated that disabling an employee account prevents
new domain authentication while preserving the account
for administrative review and auditing.

---

[Return to Project Portfolio](../README.md)



[Return to Project Portfolio](../README.md)
