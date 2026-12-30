# AI-determined combination of risky alerts under the same causality

ID: analytics/ai-determined-combination-of-risky-alerts-under-the-same-causality
Severity: Informational
Type: analytics
MITRE: User Execution (T1204), Native API (T1106)
Tactics: Execution (TA0002)
Data sources: Palo Alto Networks Platform Alerts
Tags: AI Insight Fusion Analytics

Multiple alerts likely to be associated with an incident were identified under the same causality.

## Goal

Perform multiple activities to achieve the attacker's goals in the target environment.

## Response

Investigate the causality of these alerts. Track down other suspicious activity under this causality.

## Variation 1: AI-determined combination of risky alerts under the same causality: new service created via command line, suspicious powershell command line, powershell calling invoke expression argument

Name: AI-determined combination of risky alerts under the same causality: new service created via command line, suspicious powershell command line, powershell calling invoke expression argument
Severity: High
Description: A combination of alerts (new service created via command line, suspicious powershell command line, powershell calling invoke expression argument) detected under the same causality chain.

## Variation 2: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, possible arp reconnaissance, unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, possible arp reconnaissance, unsigned process running from a temporary directory
Severity: High
Description: A combination of alerts (active directory enumeration using built in nltest exe, possible arp reconnaissance, unsigned process running from a temporary directory) detected under the same causality chain.

## Variation 3: AI-determined combination of risky alerts under the same causality: powershell running with download in the command line, suspicious powershell command line, powershell calling invoke expression argument

Name: AI-determined combination of risky alerts under the same causality: powershell running with download in the command line, suspicious powershell command line, powershell calling invoke expression argument
Severity: High
Description: A combination of alerts (powershell running with download in the command line, suspicious powershell command line, powershell calling invoke expression argument) detected under the same causality chain.

## Variation 4: AI-determined combination of risky alerts under the same causality: RAR archive creation with password protection and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: RAR archive creation with password protection and unsigned temp process
Severity: High
Description: Command-line creation of a RAR archive with password protection parameters, combined with an unsigned process running from a temporary directory under the same causality chain.

## Variation 5: AI-determined combination of risky alerts under the same causality: file permission changes with boot config modification and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: file permission changes with boot config modification and unsigned temp process
Severity: High
Description: Changing file or folder permissions, modification of Windows boot configuration using bcdedit.exe, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 6: AI-determined combination of risky alerts under the same causality: manipulation of mmc registry configuration, powershell possibly attempting to execute as administrator

Name: AI-determined combination of risky alerts under the same causality: manipulation of mmc registry configuration, powershell possibly attempting to execute as administrator
Severity: High
Description: A combination of alerts (manipulation of mmc registry configuration, powershell possibly attempting to execute as administrator) detected under the same causality chain.

## Variation 7: AI-determined combination of risky alerts under the same causality: mshta exe launched with suspicious arguments, unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same causality: mshta exe launched with suspicious arguments, unsigned process running from a temporary directory
Severity: High
Description: A combination of alerts (mshta exe launched with suspicious arguments, unsigned process running from a temporary directory) detected under the same causality chain.

## Variation 8: AI-determined combination of risky alerts under the same causality: AD enumeration with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with shadow copy access
Severity: High
Description: Active directory enumeration using nltest.exe combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 9: AI-determined combination of risky alerts under the same causality: AD enumeration with AV/FW products enumeration

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with AV/FW products enumeration
Severity: High
Description: Active directory enumeration using nltest.exe combined with enumeration of installed AV or FW products using WMIC under the same causality chain.

## Variation 10: AI-determined combination of risky alerts under the same causality: AD enumeration with MSBuild execution

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with MSBuild execution
Severity: High
Description: Active directory enumeration using nltest.exe combined with MSBuild execution under the same causality chain.

## Variation 11: AI-determined combination of risky alerts under the same causality: unsigned temp process with WMI shadow copy access

Name: AI-determined combination of risky alerts under the same causality: unsigned temp process with WMI shadow copy access
Severity: High
Description: An unsigned process running from a temporary directory combined with WMI access to the shadow copy interface was detected under the same causality chain.

## Variation 12: AI-determined combination of risky alerts under the same causality: boot config modification with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: boot config modification with shadow copy access
Severity: High
Description: Modification of Windows boot configuration using bcdedit.exe combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 13: AI-determined combination of risky alerts under the same causality: ping executed with loopback address, msbuild execution, registration of uncommon net services and or assemblies, unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same causality: ping executed with loopback address, msbuild execution, registration of uncommon net services and or assemblies, unsigned process running from a temporary directory
Severity: Medium
Description: A combination of alerts (ping executed with loopback address, msbuild execution, registration of uncommon net services and or assemblies, unsigned process running from a temporary directory) detected under the same causality chain.

## Variation 14: AI-determined combination of risky alerts under the same causality: powershell running with download in the command line, powershell calling invoke expression argument, query startup programs using wmic exe

Name: AI-determined combination of risky alerts under the same causality: powershell running with download in the command line, powershell calling invoke expression argument, query startup programs using wmic exe
Severity: Medium
Description: A combination of alerts (powershell running with download in the command line, powershell calling invoke expression argument, query startup programs using wmic exe) detected under the same causality chain.

## Variation 15: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, powershell running with download in the command line, msbuild execution

Name: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, powershell running with download in the command line, msbuild execution
Severity: Medium
Description: A combination of alerts (task scheduled by commonly abused host process, powershell running with download in the command line, msbuild execution) detected under the same causality chain.

## Variation 16: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, a scripting engine was called to run in command line, new service created via command line

Name: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, a scripting engine was called to run in command line, new service created via command line
Severity: Medium
Description: A combination of alerts (task scheduled by commonly abused host process, a scripting engine was called to run in command line, new service created via command line) detected under the same causality chain.

## Variation 17: AI-determined combination of risky alerts under the same causality: commonly abused process executed with obfuscated characters, unsigned process running from a temporary directory, manipulation of Windows defender configuration

Name: AI-determined combination of risky alerts under the same causality: commonly abused process executed with obfuscated characters, unsigned process running from a temporary directory, manipulation of Windows defender configuration
Severity: Medium
Description: A combination of alerts (commonly abused process executed with obfuscated characters, unsigned process running from a temporary directory, manipulation of Windows defender configuration) detected under the same causality chain.

## Variation 18: AI-determined combination of risky alerts under the same causality: uncommon ip configuration listing via ipconfig exe, uncommon arp cache listing via arp exe, new service created via command line

Name: AI-determined combination of risky alerts under the same causality: uncommon ip configuration listing via ipconfig exe, uncommon arp cache listing via arp exe, new service created via command line
Severity: Medium
Description: A combination of alerts (uncommon ip configuration listing via ipconfig exe, uncommon arp cache listing via arp exe, new service created via command line) detected under the same causality chain.

## Variation 19: AI-determined combination of risky alerts under the same causality: interface enumeration using netsh, possible arp reconnaissance, new service created via command line

Name: AI-determined combination of risky alerts under the same causality: interface enumeration using netsh, possible arp reconnaissance, new service created via command line
Severity: Medium
Description: A combination of alerts (interface enumeration using netsh, possible arp reconnaissance, new service created via command line) detected under the same causality chain.

## Variation 20: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, powershell running with download in the command line, powershell calling invoke expression argument

Name: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, powershell running with download in the command line, powershell calling invoke expression argument
Severity: Medium
Description: A combination of alerts (task scheduled by commonly abused host process, powershell running with download in the command line, powershell calling invoke expression argument) detected under the same causality chain.

## Variation 21: AI-determined combination of risky alerts under the same causality: Defender manipulation with new service creation and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: Defender manipulation with new service creation and unsigned temp process
Severity: Medium
Description: Manipulation of Windows Defender configuration, a new service created via command line, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 22: AI-determined combination of risky alerts under the same causality: PowerShell download with suspicious command line and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: PowerShell download with suspicious command line and unsigned temp process
Severity: Medium
Description: PowerShell running with download in the command line, combined with a suspicious PowerShell command line and an unsigned process running from a temporary directory under the same causality chain.

## Variation 23: AI-determined combination of risky alerts under the same causality: ping loopback with PowerShell admin attempt and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: ping loopback with PowerShell admin attempt and unsigned temp process
Severity: Medium
Description: Ping executed with loopback address, PowerShell possibly attempting to execute as administrator, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 24: AI-determined combination of risky alerts under the same causality: AD enumeration with new service creation and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with new service creation and unsigned temp process
Severity: Medium
Description: Active directory enumeration using nltest.exe, a new service created via command line, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 25: AI-determined combination of risky alerts under the same causality: AD enumeration with PsExec remote execution and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with PsExec remote execution and unsigned temp process
Severity: Medium
Description: Active directory enumeration using nltest.exe, PsExec executing a command from a remote host, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 26: AI-determined combination of risky alerts under the same causality: MSBuild execution with boot config modification and unsigned temp process

Name: AI-determined combination of risky alerts under the same causality: MSBuild execution with boot config modification and unsigned temp process
Severity: Medium
Description: MSBuild execution, modification of Windows boot configuration using bcdedit.exe, and an unsigned process running from a temporary directory under the same causality chain.

## Variation 27: AI-determined combination of risky alerts under the same causality: modification of Windows boot configuration using bcdedit exe, execution of regsvcs regasm with uncommon paths

Name: AI-determined combination of risky alerts under the same causality: modification of Windows boot configuration using bcdedit exe, execution of regsvcs regasm with uncommon paths
Severity: Medium
Description: A combination of alerts (modification of Windows boot configuration using bcdedit exe, execution of regsvcs regasm with uncommon paths) detected under the same causality chain.

## Variation 28: AI-determined combination of risky alerts under the same causality: rundll32 loads a known abused dll, execution of regsvcs regasm with uncommon paths

Name: AI-determined combination of risky alerts under the same causality: rundll32 loads a known abused dll, execution of regsvcs regasm with uncommon paths
Severity: Medium
Description: A combination of alerts (rundll32 loads a known abused dll, execution of regsvcs regasm with uncommon paths) detected under the same causality chain.

## Variation 29: AI-determined combination of risky alerts under the same causality: changing permissions or ownership of a file or folder, bitsadmin exe used to download data

Name: AI-determined combination of risky alerts under the same causality: changing permissions or ownership of a file or folder, bitsadmin exe used to download data
Severity: Medium
Description: A combination of alerts (changing permissions or ownership of a file or folder, bitsadmin exe used to download data) detected under the same causality chain.

## Variation 30: AI-determined combination of risky alerts under the same causality: new service created via command line, powershell creates a new service

Name: AI-determined combination of risky alerts under the same causality: new service created via command line, powershell creates a new service
Severity: Medium
Description: A combination of alerts (new service created via command line, powershell creates a new service) detected under the same causality chain.

## Variation 31: AI-determined combination of risky alerts under the same causality: a scripting engine was called to run in command line, suspicious powershell command line

Name: AI-determined combination of risky alerts under the same causality: a scripting engine was called to run in command line, suspicious powershell command line
Severity: Medium
Description: A combination of alerts (a scripting engine was called to run in command line, suspicious powershell command line) detected under the same causality chain.

## Variation 32: AI-determined combination of risky alerts under the same causality: modification of Windows boot configuration using bcdedit.exe and msbuild.exe execution

Name: AI-determined combination of risky alerts under the same causality: modification of Windows boot configuration using bcdedit.exe and msbuild.exe execution
Severity: Medium
Description: A combination of alerts (modification of Windows boot configuration using bcdedit.exe and msbuild.exe execution) detected under the same causality chain.

## Variation 33: AI-determined combination of risky alerts under the same causality: manipulation of bootexecute registry run key, dumping registry hives with passwords

Name: AI-determined combination of risky alerts under the same causality: manipulation of bootexecute registry run key, dumping registry hives with passwords
Severity: Medium
Description: A combination of alerts (manipulation of bootexecute registry run key, dumping registry hives with passwords) detected under the same causality chain.

## Variation 34: AI-determined combination of risky alerts under the same causality: uncommon local scheduled task creation via schtasks exe, suspicious powershell command line

Name: AI-determined combination of risky alerts under the same causality: uncommon local scheduled task creation via schtasks exe, suspicious powershell command line
Severity: Medium
Description: A combination of alerts (uncommon local scheduled task creation via schtasks exe, suspicious powershell command line) detected under the same causality chain.

## Variation 35: AI-determined combination of risky alerts under the same causality: ping loopback with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: ping loopback with shadow copy access
Severity: Medium
Description: Ping with loopback address combined with WMI shadow copy access under the same causality chain.

## Variation 36: AI-determined combination of risky alerts under the same causality: Defender manipulation with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: Defender manipulation with shadow copy access
Severity: Medium
Description: Manipulation of Windows Defender configuration combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 37: AI-determined combination of risky alerts under the same causality: AD enumeration with Windows Defender manipulation

Name: AI-determined combination of risky alerts under the same causality: AD enumeration with Windows Defender manipulation
Severity: Medium
Description: Active directory enumeration using nltest.exe combined with manipulation of Windows Defender configuration under the same causality chain.

## Variation 38: AI-determined combination of risky alerts under the same causality: new service creation with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: new service creation with shadow copy access
Severity: Medium
Description: A new service created via command line combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 39: AI-determined combination of risky alerts under the same causality: PowerShell download with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: PowerShell download with shadow copy access
Severity: Medium
Description: PowerShell running with download in the command line combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 40: AI-determined combination of risky alerts under the same causality: BootExecute manipulation with shadow copy access

Name: AI-determined combination of risky alerts under the same causality: BootExecute manipulation with shadow copy access
Severity: Medium
Description: Manipulation of the BootExecute Registry run key combined with WMI access to the shadow copy interface under the same causality chain.

## Variation 41: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, commonly abused process executed with obfuscated characters, powershell running with download in the command line, suspicious powershell command line

Name: AI-determined combination of risky alerts under the same causality: task scheduled by commonly abused host process, commonly abused process executed with obfuscated characters, powershell running with download in the command line, suspicious powershell command line
Severity: Low
Description: A combination of alerts (task scheduled by commonly abused host process, commonly abused process executed with obfuscated characters, powershell running with download in the command line, suspicious powershell command line) detected under the same causality chain.

## Variation 42: AI-determined combination of risky alerts under the same causality: powershell script executed from a temporary directory, possible arp reconnaissance, unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same causality: powershell script executed from a temporary directory, possible arp reconnaissance, unsigned process running from a temporary directory
Severity: Low
Description: A combination of alerts (powershell script executed from a temporary directory, possible arp reconnaissance, unsigned process running from a temporary directory) detected under the same causality chain.

## Variation 43: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, suspicious setspn exe execution

Name: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, suspicious setspn exe execution
Severity: Low
Description: A combination of alerts (active directory enumeration using built in nltest exe, suspicious setspn exe execution) detected under the same causality chain.

## Variation 44: AI-determined combination of risky alerts under the same causality: suspicious powershell command line, unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same causality: suspicious powershell command line, unsigned process running from a temporary directory
Severity: Low
Description: A combination of alerts (suspicious powershell command line, unsigned process running from a temporary directory) detected under the same causality chain.

## Variation 45: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, powershell running with download in the command line

Name: AI-determined combination of risky alerts under the same causality: active directory enumeration using built in nltest exe, powershell running with download in the command line
Severity: Low
Description: A combination of alerts (active directory enumeration using built in nltest exe, powershell running with download in the command line) detected under the same causality chain.

## Variation 46: AI-determined combination of risky alerts under the same causality: suspicious powershell command line, powershell calling invoke expression argument

Name: AI-determined combination of risky alerts under the same causality: suspicious powershell command line, powershell calling invoke expression argument
Severity: Low
Description: A combination of alerts (suspicious powershell command line, powershell calling invoke expression argument) detected under the same causality chain.

## Variation 47: AI-determined combination of risky alerts under the same causality: user and group reconnaissance and management

Name: AI-determined combination of risky alerts under the same causality: user and group reconnaissance and management
Severity: Low
Description: A combination of alerts (uncommon user management via net command, uncommon net localgroup execution) detected under the same causality chain.
