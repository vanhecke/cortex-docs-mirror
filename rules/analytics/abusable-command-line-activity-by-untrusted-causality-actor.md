# Abusable command-line activity by untrusted causality actor
Sev: Informational
Tactic: Discovery (TA0007)
Tech: System Information Discovery (T1082)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abusable-command-line-activity-by-untrusted-causality-actor

## Description

Abusable command-line activity was detected on this host. The observed command pattern is consistent with reconnaissance, defense evasion, or persistence techniques.

## Attacker's goals

The command pattern observed is consistent with reconnaissance, defense evasion, or persistence techniques an adversary would perform.

## Investigative actions

Investigate the causality chain to determine whether this activity is expected. Cross-reference with the originating process and any related alerts on the host.

## Variations (fields that differ from the rule above)

### Password policy discovery via net accounts
Sev: Low
Tech: System Information Discovery (T1082); Password Policy Discovery (T1201)

### SMB session enumeration via net session
Sev: Low
Tech: System Information Discovery (T1082); System Network Connections Discovery (T1049)

### Server configuration discovery via net config
Sev: Low
Tech: System Information Discovery (T1082); System Information Discovery (T1082)

### Network share enumeration via net share
Sev: Low
Tech: System Information Discovery (T1082); Network Share Discovery (T1135)

### Local account discovery via net user
Sev: Low
Tech: System Information Discovery (T1082); Account Discovery: Local Account (T1087.001)

### Local account discovery via net users
Sev: Low
Tech: System Information Discovery (T1082); Account Discovery: Local Account (T1087.001)

### Local group enumeration via net localgroup
Sev: Low
Tech: System Information Discovery (T1082); Permission Groups Discovery: Local Groups (T1069.001)

### Domain group enumeration via net group
Sev: Low
Tech: System Information Discovery (T1082); Permission Groups Discovery: Domain Groups (T1069.002)

### Service stop via net stop
Sev: Low
Tactic: Discovery (TA0007); Impact (TA0040)
Tech: System Information Discovery (T1082); Service Stop (T1489)

### Remote Desktop session enumeration via qwinsta
Sev: Low
Tech: System Information Discovery (T1082); System Owner/User Discovery (T1033)

### Full network configuration dump via ipconfig /all
Sev: Low
Tech: System Information Discovery (T1082); System Network Configuration Discovery (T1016)

### Network configuration discovery via ipconfig
Sev: Low
Tech: System Information Discovery (T1082); System Network Configuration Discovery (T1016)

### Verbose process listing via tasklist /v
Sev: Low
Tech: System Information Discovery (T1082); Process Discovery (T1057)

### Legacy firewall state query via netsh
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery: Security Software Discovery (T1518.001)

### Firewall rule manipulation via netsh advfirewall
Sev: Low
Tactic: Discovery (TA0007); Defense Impairment (TA0112)
Tech: System Information Discovery (T1082); Disable or Modify System Firewall (T1686)

### System event log enumeration via Get-EventLog
Sev: Low
Tech: System Information Discovery (T1082); Log Enumeration (T1654)

### Installed hotfix enumeration via Get-HotFix
Sev: Low
Tech: System Information Discovery (T1082); System Information Discovery (T1082)

### LSA registry key reconnaissance via Get-ItemProperty
Sev: Low
Tech: System Information Discovery (T1082); Query Registry (T1012)

### File permission modification via icacls
Sev: Low
Tactic: Discovery (TA0007); Defense Impairment (TA0112)
Tech: System Information Discovery (T1082); File and Directory Permissions Modification: Windows Permissions (T1222.001)

### Masquerading binary execution from Temp directory
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); Masquerading: Match Legitimate Resource Name or Location (T1036.005)

### Kerberoasting attack via Invoke-Kerberoast
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Information Discovery (T1082); Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)

### Credential dumping via Invoke-Mimikatz
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Information Discovery (T1082); OS Credential Dumping: LSASS Memory (T1003.001)

### Reflective PE injection via PowerShell
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); Reflective Code Loading (T1620)

### Process hollowing via Start-Hollow
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); Process Injection: Process Hollowing (T1055.012)

### Domain fronting probe via Invoke-WebRequest
Sev: Low
Tactic: Discovery (TA0007); Command and Control (TA0011)
Tech: System Information Discovery (T1082); Application Layer Protocol: Web Protocols (T1071.001); Proxy: Domain Fronting (T1090.004)

### Scheduled task enumeration via Get-ScheduledTask
Sev: Low
Tactic: Discovery (TA0007); Execution (TA0002)
Tech: System Information Discovery (T1082); Scheduled Task/Job: Scheduled Task (T1053.005)

### Firewall profile discovery via Get-NetFirewallProfile
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery: Security Software Discovery (T1518.001)

### Windows Defender status query via Get-MpComputerStatus
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery: Security Software Discovery (T1518.001)

### Device Guard status query via Get-CimInstance
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery: Security Software Discovery (T1518.001)

### BitLocker encryption status query via Get-BitLockerVolume
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery (T1518)

### Windows Update history retrieval via Get-WindowsUpdateLog
Sev: Low
Tech: System Information Discovery (T1082); System Information Discovery (T1082)

### System information discovery via Get-ComputerInfo
Sev: Low
Tech: System Information Discovery (T1082); System Information Discovery (T1082)

### Security provider enumeration via Get-SecurityPackages
Sev: Low
Tech: System Information Discovery (T1082); Software Discovery: Security Software Discovery (T1518.001)

### Secure Boot configuration query via Get-SecureBootPolicy
Sev: Low
Tech: System Information Discovery (T1082); System Information Discovery (T1082)

### Security event log enumeration via Get-EventLog
Sev: Low
Tech: System Information Discovery (T1082); Log Enumeration (T1654)

### PowerShell stealth execution with hidden/bypass flags
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005); Execution (TA0002)
Tech: System Information Discovery (T1082); Hide Artifacts: Hidden Window (T1564.003); Command and Scripting Interpreter: PowerShell (T1059.001)

### Windows service configuration modification via sc config
Sev: Low
Tactic: Discovery (TA0007); Persistence (TA0003)
Tech: System Information Discovery (T1082); Create or Modify System Process: Windows Service (T1543.003)

### Registry modification via regini
Sev: Low
Tactic: Discovery (TA0007); Defense Impairment (TA0112)
Tech: System Information Discovery (T1082); Modify Registry (T1112)

### Current user identity discovery via whoami
Sev: Low
Tech: System Information Discovery (T1082); System Owner/User Discovery (T1033)

### Routing table discovery via route print
Sev: Low
Tech: System Information Discovery (T1082); System Network Configuration Discovery (T1016)

### Registry credential search via reg query
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Information Discovery (T1082); Unsecured Credentials: Credentials in Registry (T1552.002)

### SAM registry hive dump via reg save
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Information Discovery (T1082); OS Credential Dumping: Security Account Manager (T1003.002)

### LSASS memory dump via rundll32 comsvcs.dll
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Information Discovery (T1082); OS Credential Dumping: LSASS Memory (T1003.001)

### Audit policy clearing via auditpol /clear
Sev: Low
Tactic: Discovery (TA0007); Defense Impairment (TA0112)
Tech: System Information Discovery (T1082); Disable or Modify Tools: Disable or Modify Windows Event Log (T1685.001)

### CMSTP proxy execution
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); System Binary Proxy Execution: CMSTP (T1218.003)

### Signed binary proxy execution via regsvr32
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); System Binary Proxy Execution: Regsvr32 (T1218.010)

### DLL injection via mavinject
Sev: Low
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: System Information Discovery (T1082); System Binary Proxy Execution: Mavinject (T1218.013)

### BITS job execution via bitsadmin
Sev: Low
Tactic: Discovery (TA0007); Persistence (TA0003); Stealth (TA0005)
Tech: System Information Discovery (T1082); BITS Jobs (T1197)

### Scheduled task management via schtasks
Sev: Low
Tactic: Discovery (TA0007); Persistence (TA0003); Execution (TA0002)
Tech: System Information Discovery (T1082); Scheduled Task/Job: Scheduled Task (T1053.005)

### Windows Defender signature removal via MpCmdRun
Sev: Low
Tactic: Discovery (TA0007); Defense Impairment (TA0112)
Tech: System Information Discovery (T1082); Disable or Modify Tools (T1685)

### WMI command-line discovery via wmic
Sev: Low
Tactic: Discovery (TA0007); Execution (TA0002)
Tech: System Information Discovery (T1082); Windows Management Instrumentation (T1047)

### DNS zone enumeration via dnscmd
Sev: Low
Tech: System Information Discovery (T1082); Remote System Discovery (T1018)
