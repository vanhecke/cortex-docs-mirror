# Abusable command-line activity by untrusted causality actor

ID: analytics/abusable-command-line-activity-by-untrusted-causality-actor
Severity: Informational
Type: analytics_bioc
MITRE: System Information Discovery (T1082)
Tactics: Discovery (TA0007)
Data sources: XDR Agent

Abusable command-line activity was detected on this host. The observed command pattern is consistent with reconnaissance, defense evasion, or persistence techniques.

## Goal

The command pattern observed is consistent with reconnaissance, defense evasion, or persistence techniques an adversary would perform.

## Response

Investigate the causality chain to determine whether this activity is expected. Cross-reference with the originating process and any related alerts on the host.

## Variation 1: Password policy discovery via net accounts

Name: Password policy discovery via net accounts
Severity: Low
MITRE: System Information Discovery (T1082), Password Policy Discovery (T1201)

## Variation 2: SMB session enumeration via net session

Name: SMB session enumeration via net session
Severity: Low
MITRE: System Information Discovery (T1082), System Network Connections Discovery (T1049)

## Variation 3: Server configuration discovery via net config

Name: Server configuration discovery via net config
Severity: Low
MITRE: System Information Discovery (T1082), System Information Discovery (T1082)

## Variation 4: Network share enumeration via net share

Name: Network share enumeration via net share
Severity: Low
MITRE: System Information Discovery (T1082), Network Share Discovery (T1135)

## Variation 5: Local account discovery via net user

Name: Local account discovery via net user
Severity: Low
MITRE: System Information Discovery (T1082), Account Discovery: Local Account (T1087.001)

## Variation 6: Local account discovery via net users

Name: Local account discovery via net users
Severity: Low
MITRE: System Information Discovery (T1082), Account Discovery: Local Account (T1087.001)

## Variation 7: Local group enumeration via net localgroup

Name: Local group enumeration via net localgroup
Severity: Low
MITRE: System Information Discovery (T1082), Permission Groups Discovery: Local Groups (T1069.001)

## Variation 8: Domain group enumeration via net group

Name: Domain group enumeration via net group
Severity: Low
MITRE: System Information Discovery (T1082), Permission Groups Discovery: Domain Groups (T1069.002)

## Variation 9: Service stop via net stop

Name: Service stop via net stop
Severity: Low
MITRE: System Information Discovery (T1082), Service Stop (T1489)
Tactics: Discovery (TA0007), Impact (TA0040)

## Variation 10: Remote Desktop session enumeration via qwinsta

Name: Remote Desktop session enumeration via qwinsta
Severity: Low
MITRE: System Information Discovery (T1082), System Owner/User Discovery (T1033)

## Variation 11: Full network configuration dump via ipconfig /all

Name: Full network configuration dump via ipconfig /all
Severity: Low
MITRE: System Information Discovery (T1082), System Network Configuration Discovery (T1016)

## Variation 12: Network configuration discovery via ipconfig

Name: Network configuration discovery via ipconfig
Severity: Low
MITRE: System Information Discovery (T1082), System Network Configuration Discovery (T1016)

## Variation 13: Verbose process listing via tasklist /v

Name: Verbose process listing via tasklist /v
Severity: Low
MITRE: System Information Discovery (T1082), Process Discovery (T1057)

## Variation 14: Legacy firewall state query via netsh

Name: Legacy firewall state query via netsh
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery: Security Software Discovery (T1518.001)

## Variation 15: Firewall rule manipulation via netsh advfirewall

Name: Firewall rule manipulation via netsh advfirewall
Severity: Low
MITRE: System Information Discovery (T1082), Disable or Modify System Firewall (T1686)
Tactics: Discovery (TA0007), Defense Impairment (TA0112)

## Variation 16: System event log enumeration via Get-EventLog

Name: System event log enumeration via Get-EventLog
Severity: Low
MITRE: System Information Discovery (T1082), Log Enumeration (T1654)

## Variation 17: Installed hotfix enumeration via Get-HotFix

Name: Installed hotfix enumeration via Get-HotFix
Severity: Low
MITRE: System Information Discovery (T1082), System Information Discovery (T1082)

## Variation 18: LSA registry key reconnaissance via Get-ItemProperty

Name: LSA registry key reconnaissance via Get-ItemProperty
Severity: Low
MITRE: System Information Discovery (T1082), Query Registry (T1012)

## Variation 19: File permission modification via icacls

Name: File permission modification via icacls
Severity: Low
MITRE: System Information Discovery (T1082), File and Directory Permissions Modification: Windows Permissions (T1222.001)
Tactics: Discovery (TA0007), Defense Impairment (TA0112)

## Variation 20: Masquerading binary execution from Temp directory

Name: Masquerading binary execution from Temp directory
Severity: Low
MITRE: System Information Discovery (T1082), Masquerading: Match Legitimate Resource Name or Location (T1036.005)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 21: Kerberoasting attack via Invoke-Kerberoast

Name: Kerberoasting attack via Invoke-Kerberoast
Severity: Low
MITRE: System Information Discovery (T1082), Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
Tactics: Discovery (TA0007), Credential Access (TA0006)

## Variation 22: Credential dumping via Invoke-Mimikatz

Name: Credential dumping via Invoke-Mimikatz
Severity: Low
MITRE: System Information Discovery (T1082), OS Credential Dumping: LSASS Memory (T1003.001)
Tactics: Discovery (TA0007), Credential Access (TA0006)

## Variation 23: Reflective PE injection via PowerShell

Name: Reflective PE injection via PowerShell
Severity: Low
MITRE: System Information Discovery (T1082), Reflective Code Loading (T1620)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 24: Process hollowing via Start-Hollow

Name: Process hollowing via Start-Hollow
Severity: Low
MITRE: System Information Discovery (T1082), Process Injection: Process Hollowing (T1055.012)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 25: Domain fronting probe via Invoke-WebRequest

Name: Domain fronting probe via Invoke-WebRequest
Severity: Low
MITRE: System Information Discovery (T1082), Application Layer Protocol: Web Protocols (T1071.001), Proxy: Domain Fronting (T1090.004)
Tactics: Discovery (TA0007), Command and Control (TA0011)

## Variation 26: Scheduled task enumeration via Get-ScheduledTask

Name: Scheduled task enumeration via Get-ScheduledTask
Severity: Low
MITRE: System Information Discovery (T1082), Scheduled Task/Job: Scheduled Task (T1053.005)
Tactics: Discovery (TA0007), Execution (TA0002)

## Variation 27: Firewall profile discovery via Get-NetFirewallProfile

Name: Firewall profile discovery via Get-NetFirewallProfile
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery: Security Software Discovery (T1518.001)

## Variation 28: Windows Defender status query via Get-MpComputerStatus

Name: Windows Defender status query via Get-MpComputerStatus
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery: Security Software Discovery (T1518.001)

## Variation 29: Device Guard status query via Get-CimInstance

Name: Device Guard status query via Get-CimInstance
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery: Security Software Discovery (T1518.001)

## Variation 30: BitLocker encryption status query via Get-BitLockerVolume

Name: BitLocker encryption status query via Get-BitLockerVolume
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery (T1518)

## Variation 31: Windows Update history retrieval via Get-WindowsUpdateLog

Name: Windows Update history retrieval via Get-WindowsUpdateLog
Severity: Low
MITRE: System Information Discovery (T1082), System Information Discovery (T1082)

## Variation 32: System information discovery via Get-ComputerInfo

Name: System information discovery via Get-ComputerInfo
Severity: Low
MITRE: System Information Discovery (T1082), System Information Discovery (T1082)

## Variation 33: Security provider enumeration via Get-SecurityPackages

Name: Security provider enumeration via Get-SecurityPackages
Severity: Low
MITRE: System Information Discovery (T1082), Software Discovery: Security Software Discovery (T1518.001)

## Variation 34: Secure Boot configuration query via Get-SecureBootPolicy

Name: Secure Boot configuration query via Get-SecureBootPolicy
Severity: Low
MITRE: System Information Discovery (T1082), System Information Discovery (T1082)

## Variation 35: Security event log enumeration via Get-EventLog

Name: Security event log enumeration via Get-EventLog
Severity: Low
MITRE: System Information Discovery (T1082), Log Enumeration (T1654)

## Variation 36: PowerShell stealth execution with hidden/bypass flags

Name: PowerShell stealth execution with hidden/bypass flags
Severity: Low
MITRE: System Information Discovery (T1082), Hide Artifacts: Hidden Window (T1564.003), Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Discovery (TA0007), Stealth (TA0005), Execution (TA0002)

## Variation 37: Windows service configuration modification via sc config

Name: Windows service configuration modification via sc config
Severity: Low
MITRE: System Information Discovery (T1082), Create or Modify System Process: Windows Service (T1543.003)
Tactics: Discovery (TA0007), Persistence (TA0003)

## Variation 38: Registry modification via regini

Name: Registry modification via regini
Severity: Low
MITRE: System Information Discovery (T1082), Modify Registry (T1112)
Tactics: Discovery (TA0007), Defense Impairment (TA0112)

## Variation 39: Current user identity discovery via whoami

Name: Current user identity discovery via whoami
Severity: Low
MITRE: System Information Discovery (T1082), System Owner/User Discovery (T1033)

## Variation 40: Routing table discovery via route print

Name: Routing table discovery via route print
Severity: Low
MITRE: System Information Discovery (T1082), System Network Configuration Discovery (T1016)

## Variation 41: Registry credential search via reg query

Name: Registry credential search via reg query
Severity: Low
MITRE: System Information Discovery (T1082), Unsecured Credentials: Credentials in Registry (T1552.002)
Tactics: Discovery (TA0007), Credential Access (TA0006)

## Variation 42: SAM registry hive dump via reg save

Name: SAM registry hive dump via reg save
Severity: Low
MITRE: System Information Discovery (T1082), OS Credential Dumping: Security Account Manager (T1003.002)
Tactics: Discovery (TA0007), Credential Access (TA0006)

## Variation 43: LSASS memory dump via rundll32 comsvcs.dll

Name: LSASS memory dump via rundll32 comsvcs.dll
Severity: Low
MITRE: System Information Discovery (T1082), OS Credential Dumping: LSASS Memory (T1003.001)
Tactics: Discovery (TA0007), Credential Access (TA0006)

## Variation 44: Audit policy clearing via auditpol /clear

Name: Audit policy clearing via auditpol /clear
Severity: Low
MITRE: System Information Discovery (T1082), Disable or Modify Tools: Disable or Modify Windows Event Log (T1685.001)
Tactics: Discovery (TA0007), Defense Impairment (TA0112)

## Variation 45: CMSTP proxy execution

Name: CMSTP proxy execution
Severity: Low
MITRE: System Information Discovery (T1082), System Binary Proxy Execution: CMSTP (T1218.003)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 46: Signed binary proxy execution via regsvr32

Name: Signed binary proxy execution via regsvr32
Severity: Low
MITRE: System Information Discovery (T1082), System Binary Proxy Execution: Regsvr32 (T1218.010)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 47: DLL injection via mavinject

Name: DLL injection via mavinject
Severity: Low
MITRE: System Information Discovery (T1082), System Binary Proxy Execution: Mavinject (T1218.013)
Tactics: Discovery (TA0007), Stealth (TA0005)

## Variation 48: BITS job execution via bitsadmin

Name: BITS job execution via bitsadmin
Severity: Low
MITRE: System Information Discovery (T1082), BITS Jobs (T1197)
Tactics: Discovery (TA0007), Persistence (TA0003), Stealth (TA0005)

## Variation 49: Scheduled task management via schtasks

Name: Scheduled task management via schtasks
Severity: Low
MITRE: System Information Discovery (T1082), Scheduled Task/Job: Scheduled Task (T1053.005)
Tactics: Discovery (TA0007), Persistence (TA0003), Execution (TA0002)

## Variation 50: Windows Defender signature removal via MpCmdRun

Name: Windows Defender signature removal via MpCmdRun
Severity: Low
MITRE: System Information Discovery (T1082), Disable or Modify Tools (T1685)
Tactics: Discovery (TA0007), Defense Impairment (TA0112)

## Variation 51: WMI command-line discovery via wmic

Name: WMI command-line discovery via wmic
Severity: Low
MITRE: System Information Discovery (T1082), Windows Management Instrumentation (T1047)
Tactics: Discovery (TA0007), Execution (TA0002)

## Variation 52: DNS zone enumeration via dnscmd

Name: DNS zone enumeration via dnscmd
Severity: Low
MITRE: System Information Discovery (T1082), Remote System Discovery (T1018)
