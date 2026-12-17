# SoteloLab | Windows infrastructure & security

**Ongoing VMware home lab** · CompTIA Security+ · Cyber Defense student at Saddleback College

I built a Windows domain to answer a common support question. **Why can one user open a shared file while another sees “Access is denied”?** I tested two standard lab identities against the same share, then checked the file server’s audit trail.

| Test | What I observed |
| --- | --- |
| Employee in the access group | PowerShell returned the contents of a test file. |
| Contractor outside the group | Directory listing failed. The server recorded a denied request for file attributes. |

**[Follow the access investigation →](access.md)** · [Domain setup and troubleshooting](domain.md) · [Security assessment](assessment.md)

![Windows 11 uses Windows Server 2025 for directory services, DNS and file sharing. Workstation test events reached a collector.](architecture.svg)

## What I verified

- **Domain services** — Deployed AD DS and DNS, joined a Windows 11 workstation and a file server, and checked the member secure channels.
- **Identity management** — Organized users, groups and workstations into separate OUs. Checked a standard user’s group membership in the Windows session.
- **Monitoring** — Found three workstation test events in the collector’s ForwardedEvents log. Delivery of the file server denial remains unverified.

## Still open

Test the 10-minute idle lock at the console, compare identical file operations across both accounts, and recheck virtual network isolation. The diagram shows the Windows workflows tested in October 2026. It omits physical infrastructure and unrelated adapters.

The screenshots use fictional lab accounts. I transcribed selected audit fields to keep addresses, security identifiers and unrelated desktop information private.
