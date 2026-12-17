[SoteloLab](README.md) / AD-003 · October 13, 2026

# Investigating a denied SMB request

I wanted employees to be able to modify shared files without assigning permissions to individual accounts. I joined a Windows Server 2025 file server to the domain and published the Company share.

## Trace the permission

I checked the membership of both groups with `Get-ADGroupMember`. The employee belonged to the global group, which in turn belonged to the domain local group. This is the AGDLP pattern.

```text
Employee account
  └── GG-Employees                Global group
        └── DL-Company-Modify     Domain local group
              ├── SMB             Change
              └── NTFS            Modify
```

I used `Get-SmbShareAccess` to inspect the share and `icacls` to inspect the folder. The same domain local group appears in both outputs. This lets me manage employee membership separately from the folder permissions.

![Original file server output showing Change on the share and Modify on the folder](permissions.png)

## Compare the two sessions

**Employee.** I confirmed the identity with `whoami`. My lab notes record creating the test file. The screenshot captures the subsequent read with `Get-Content`.

![Employee reading the test file in PowerShell](employee.png)

**Contractor.** I signed in with a second domain account outside the access groups. Running `Get-ChildItem` against the share returned `PermissionDenied`, followed by a path error. The second message alone could have sent me looking for a missing share.

## Check the server record

The file server’s Security log showed the same contractor identity and share. These are selected fields from the original event screenshot, with the account represented by role.

| Event field | Observed value |
| --- | --- |
| Event ID | 5145 |
| Account | Contractor |
| Share | Company |
| Relative target | Share root |
| Access mask | 0x80 |
| Requested access | ReadAttributes |
| Access check | **Not granted** |

The account could sign in, but the server declined the attribute request. That explains why I would check group membership before resetting a password. The record does not establish that NTFS alone caused the failure.

**Test limit.** Reading a known file and listing a directory are different operations. My next test would repeat the same list, read and write operations under both accounts and match each result to a server timestamp.

[See the workstation forwarding evidence](domain.md)
