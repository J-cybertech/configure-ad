# Active Directory: Automated Network Drive Mapping Using Group Policy

## Overview
Configured Group Policy Preferences (GPP) to automatically map network shared folders to domain-joined Windows computers. Implemented department-specific drive mapping and a public network drive accessible to all domain users.

## Lab Environment
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Group Policy Management Console (GPMC)
- Windows 11 Domain-Joined Client
- File Server: DC-1
- Domain: LAB.LOCAL

## Drive Mapping Configuration

| Drive Letter | Share Name | Access |
|---|---|---|
| H: | \\DC-1\HR$ | HR users only |
| P: | \\DC-1\Public | All domain users |

## Configuration

### 1. Create Group Policy Object

Opened Group Policy Management Console (GPMC) and created a new GPO:

`GPO - Network Drive Mapping`

Linked the GPO to the appropriate Active Directory domain.

### 2. Configure Public Drive Mapping

Navigated to:

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Drive Maps
```

Created a new mapped drive with the following settings:

- Action: Update
- Location: \\DC-1\Public
- Drive Letter: P:
- Label: Public
- Reconnect: Enabled

Configured the mapping to apply to all domain users receiving the GPO.

### 3. Configure Departmental Drive Mapping

Created a second mapped drive:

- Action: Update
- Location: \\DC-1\HR$
- Drive Letter: H:
- Label: HR Department
- Reconnect: Enabled

Configured Item-Level Targeting under the Common tab:

- Enabled Item-Level Targeting.
- Selected Security Group.
- Specified `Lab\HR Group`.

This ensures the HR drive mapping is applied only to users who belong to the designated Active Directory security group.

### 4. Apply and Update Group Policy

On the domain-joined Windows 11 client, executed:

```cmd
gpupdate /force
```

Signed out and signed back in to refresh the user's session and verify drive mappings.

### 5. Verification & Troubleshooting

Used the following commands to verify Group Policy application and mapped network drives:

```cmd
gpresult /r
```

Displays applied Group Policy Objects.

```cmd
net use
```

Displays currently mapped network drives.

## Testing Results

| Test Account | Public (P:) | HR (H:) |
|---|---|---|
| HR User | Accessible | Accessible |
| Standard Domain User | Accessible | Not mapped |

Verified that the correct network drives appeared automatically based on Active Directory group membership.

## Skills Demonstrated
- Group Policy Management (GPMC)
- Group Policy Preferences (GPP)
- Automated network drive mapping
- Item-Level Targeting
- Active Directory security groups
- Windows Server administration
- Group Policy troubleshooting

## Outcome
Successfully automated network drive deployment through Group Policy, eliminating the need for users to manually connect to network shares.
