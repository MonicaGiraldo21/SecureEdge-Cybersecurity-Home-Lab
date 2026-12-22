# 04 | File Server and Access Control

**Windows Server · NTFS · SMB · RBAC · Least Privilege**

## Objective

Implement secure departmental file sharing using
Active Directory security groups, NTFS permissions
and SMB share permissions.

## Infrastructure

| Component | Configuration |
|---|---|
| File Server | FS01 |
| IP Address | 10.10.10.30 |
| Domain | secureedge.test |
| Shared Folder | \\FS01\Finance |
| Security Group | GG_Finance |

## Implementation

- Deployed a dedicated Windows file server.
- Created departmental shared folders.
- Configured group-based NTFS permissions.
- Applied SMB share permissions.
- Investigated and resolved an access restriction.

## Access Control Configuration

| Security Principal | NTFS | Share |
|---|---|---|
| Administrators | Full Control | Full Control |
| GG_Finance | Modify | Change and Read |
| SYSTEM | Full Control | N/A |

## Technical Evidence

### 1. NTFS Permissions

Configured departmental permissions through GG_Finance
to allow authorised employees to read, create, modify
and delete files.

<img width="721" height="272" alt="11-NTFS Permissions" src="https://github.com/user-attachments/assets/3b52d9f2-7ecb-4703-b96d-f8c06a78babd" />


### 2. Share Permissions

Configured SMB share permissions to support authorised
network access while maintaining least privilege.

<img width="360" height="345" alt="09-Sharing-permissions" src="https://github.com/user-attachments/assets/191da2fc-09ed-4fe8-816d-381f84bce7bc" />


### 3. Troubleshooting and Remediation

**Issue**

An authorised Finance employee could read existing
documents but could not create new files.

<img width="756" height="556" alt="20- Finance Shared Folder Access Issue" src="https://github.com/user-attachments/assets/18c6b287-0bee-4fc5-acc7-250f803eadba" />

**Investigation**

Reviewed Active Directory group membership, NTFS
permissions and Effective Access.

<img width="762" height="540" alt="21-IssueFound" src="https://github.com/user-attachments/assets/a3295676-ffce-466d-86c4-fd3b25b1c7bf" />



**Root Cause**

The Finance security group was missing from the
SMB share permissions.

**Resolution**

Added GG_Finance to the share permissions and
granted Change and Read access.

## Validation



| Test | Result |
|---|---|
| NTFS permission configuration | Verified |
| Share permission configuration | Verified |
| Authorised file creation | Passed |
| Permission issue remediation | Successful |

## Outcome

Implemented group-based file access controls and
resolved a permission conflict without granting
unnecessary administrative privileges.

---

[Return to Project Portfolio](../README.md)
