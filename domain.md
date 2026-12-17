[SoteloLab](README.md) / AD-001 · AD-002 · October 2026

# Joining a workstation and validating trust

I promoted a Windows Server 2025 VM to the first domain controller in a new forest and configured AD-integrated DNS. I pointed the Windows 11 Pro client at that DNS service before joining it to the domain.

## A misleading diagnostic

I initially ran `Test-ComputerSecureChannel` on the domain controller and got an error. The question I needed to answer was whether the **workstation** had a working trust relationship. I moved the check to the member computer, where it returned `True`.

| Question | Result recorded in the deployment notes |
| --- | --- |
| Was the controller advertising? | DCDiag passed Connectivity, Advertising and SysVolCheck. |
| Could the client locate it? | The LDAP SRV lookup resolved to the controller and client discovery with nltest succeeded. |
| Did the join hold? | PartOfDomain and the client secure-channel check both returned True. |

## Separate policy scope from file access

I placed the computer in the Workstations OU and linked a policy with a 600-second inactivity limit there. The client reported policy application. I have yet to observe the screen lock after ten minutes.

For user access, I checked the employee’s global security group in AD and in the signed-in session. The session showed medium integrity. I used that account for the [file-share test](access.md).

## What reached the event collector?

On October 14, I queried the collector with PowerShell. The following query is transcribed from the capture.

```powershell
Get-WinEvent -LogName ForwardedEvents -MaxEvents 30 |
    Select-Object TimeCreated, Id, ProviderName, MachineName
```

| Time shown | Provider | ID | Source role |
| --- | --- | --- | --- |
| 22:46:07 | SoteloLab | 100 | Workstation |
| 22:38:51 | SoteloLab | 100 | Workstation |
| 22:32:11 | SoteloLab | 100 | Workstation |
| 22:31:56 | Microsoft-Windows-EventForwarder | 111 | Workstation |

These rows establish receipt of workstation events. The file server’s 5145 record came from a separate local log query. I would need a matching collector record to demonstrate delivery of that event.
