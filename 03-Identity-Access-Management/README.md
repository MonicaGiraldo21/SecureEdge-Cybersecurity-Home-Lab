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

<img width="439" height="387" alt="06-Employees-Finance " src="https://github.com/user-attachments/assets/2e228d38-7965-4050-87c9-c5a89bab9955" />

### 2. Employee Offboarding

Simulate an employee departure by disabling Juliana
Martin's Active Directory account and removing her
membership from GG_Finance.

Retain the disabled account for auditing and
administrative review.

<img width="444" height="415" alt="07- Employee-Offboarding" src="https://github.com/user-attachments/assets/33497587-fb38-45e9-9645-534589e9afc5" />


### 3. Access Revocation Validation

Attempt a new domain sign-in from WS01 using the
former employee's credentials to verify that
authentication is denied following account deactivation.


<img width="586" height="532" alt="08-Account-Disabled" src="https://github.com/user-attachments/assets/23871b14-8481-4860-a256-6e0ad99219ff" />




## Validation

| Security Control | Status |
|---|---|
| Security group membership | Verified |
| Authorised Finance folder access | Pending |
| Account deactivation | Pending |
| Departmental access removal | Pending |
| Authentication denial | Pending |

## Expected Outcome

Demonstrate centralised identity administration,
role-based access provisioning and effective access
revocation throughout the employee lifecycle.

---

[Return to Project Portfolio](../README.md)
