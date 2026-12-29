# Active Directory: Departmental & Public Shared Folder Permissions

## Overview
Configured centralized network file shares using Windows Server 2022 and Active Directory. Created department-specific and public shared folders with controlled access through Active Directory security groups and NTFS/SMB permissions.

## Lab Environment
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Windows 11 Domain-Joined Client
- File Server: dc-1
- Domain: lab.local

## Folder Structure

```text
D:\Shares
├── HR
└── Public
```

## Configuration

### 1. Active Directory Security Groups
Created security groups in Active Directory Users and Computers (ADUC):

- GG_HR_Users – Controls access to the HR shared folder.
- Domain Users – Provides access to the Public shared folder.

Added appropriate domain user accounts to their respective security groups.

### 2. NTFS Permissions

Configured folder-level permissions to control access:

| Folder | Security Group | Permission |
|---|---|---|
| HR | GG_HR_Users | Modify |
| Public | Domain Users | Modify |
| Both | Domain Admins | Full Control |
| Both | SYSTEM | Full Control |

### 3. SMB Share Configuration

Created network shares on FS01:

| Share Name | Network Path | Access |
|---|---|---|
| HR$ | \\FS01\HR$ | HR group only |
| Public | \\FS01\Public | All domain users |

Configured SMB share permissions separately from NTFS permissions.

### 4. PowerShell Configuration

Used PowerShell to create the shared folders and configure SMB shares.

```powershell
New-Item -Path "D:\Shares\HR" -ItemType Directory -Force
New-Item -Path "D:\Shares\Public" -ItemType Directory -Force

New-SmbShare -Name "HR$" `
    -Path "D:\Shares\HR" `
    -ChangeAccess "HARDWARETECH\GG_HR_Users" `
    -FullAccess "HARDWARETECH\Domain Admins"

New-SmbShare -Name "Public" `
    -Path "D:\Shares\Public" `
    -ChangeAccess "HARDWARETECH\Domain Users" `
    -FullAccess "HARDWARETECH\Domain Admins"
```

*Note: NTFS permissions were configured separately.*

## Testing & Validation

Tested access using multiple domain accounts:

- HR users successfully accessed the HR and Public shares.
- Non-HR users were denied access to the HR share.
- All domain users successfully accessed the Public share.
- Verified folder access and file modification permissions.

## Skills Demonstrated
- Active Directory security group management
- Windows Server file server administration
- NTFS permissions and access control
- SMB network share configuration
- PowerShell administration
- Access control testing and troubleshooting

## Outcome
Successfully deployed centralized file sharing with department-based access restrictions and a shared public directory for domain users.
