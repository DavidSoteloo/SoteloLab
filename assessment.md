[SoteloLab](README.md) / SL-001

# Assessing a legacy FTP service

**Scope** · A deliberately vulnerable Metasploitable2 VM in my own training lab.

I used Nmap to identify a service reporting vsftpd 2.3.4. The version led me to investigate CVE-2011-2523. I treated the banner as a lead and checked what the validation tool actually reported.

| Observation | Conclusion |
| --- | --- |
| Metasploit reported `uid=0(root) gid=0(root)` | The result supports command execution with root privileges during the test. |
| A later connection was refused | I did not establish a persistent interactive session. The refusal does not demonstrate remediation. |

**Recommendation.** Retire the affected build, replace it from a trusted source if FTP is required, and verify the replacement. Remediation and retesting remain open.

**Scope limitation.** The saved virtual adapter settings differ from the original topology notes. I have not verified current isolation or independently correlated the result with host logs. This assessment is a historical lab finding.
