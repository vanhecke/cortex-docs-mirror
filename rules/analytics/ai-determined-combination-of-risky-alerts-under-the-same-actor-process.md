# AI-determined combination of risky alerts under the same actor process

ID: analytics/ai-determined-combination-of-risky-alerts-under-the-same-actor-process
Severity: Informational
Type: analytics
MITRE: User Execution (T1204), Native API (T1106)
Tactics: Execution (TA0002)
Data sources: Palo Alto Networks Platform Alerts
Tags: AI Insight Fusion Analytics

Multiple alerts likely to be associated with an incident were identified under the same actor process.

## Goal

Perform multiple activities to achieve the attacker's goals in the target environment.

## Response

Investigate the actor process of these alerts. Track down other suspicious activity under this actor process.

## Variation 1: AI-determined combination of risky alerts under the same actor process: wscript cscript executed from a temporary directory and wscript exe connects to an external network and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: wscript cscript executed from a temporary directory and wscript exe connects to an external network and unsigned process running from a temporary directory
Severity: High
Description: A combination of the following alerts detected under the same actor process: Wscript / Cscript executed from a temporary directory, Wscript.exe connects to an external network, Unsigned process running from a temporary directory.

## Variation 2: AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and microsoft html application host spawns from cmd or powershell

Name: AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and microsoft html application host spawns from cmd or powershell
Severity: High
Description: A combination of the following alerts detected under the same actor process: Active directory enumeration using built-in nltest.exe, Microsoft HTML Application Host spawns from CMD or PowerShell.

## Variation 3: AI-determined combination of risky alerts under the same actor process: new service created via command line and vbscript execution from the command line

Name: AI-determined combination of risky alerts under the same actor process: new service created via command line and vbscript execution from the command line
Severity: High
Description: A combination of the following alerts detected under the same actor process: New service created via command line, VBScript execution from the command line.

## Variation 4: AI-determined combination of risky alerts under the same actor process: commonly abused process launched as a system service and elevation to system via service creation

Name: AI-determined combination of risky alerts under the same actor process: commonly abused process launched as a system service and elevation to system via service creation
Severity: High
Description: A combination of the following alerts detected under the same actor process: Commonly abused process launched as a system service, Elevation to SYSTEM via service creation.

## Variation 5: AI-determined combination of risky alerts under the same actor process: new service created via command line and powershell calling invoke expression argument

Name: AI-determined combination of risky alerts under the same actor process: new service created via command line and powershell calling invoke expression argument
Severity: High
Description: A combination of the following alerts detected under the same actor process: New service created via command line, PowerShell calling Invoke-Expression argument.

## Variation 6: AI-determined combination of risky alerts under the same actor process: globally uncommon high entropy module was loaded and image file execution options ifeo registry key set

Name: AI-determined combination of risky alerts under the same actor process: globally uncommon high entropy module was loaded and image file execution options ifeo registry key set
Severity: High
Description: A combination of the following alerts detected under the same actor process: Globally uncommon high entropy module was loaded, Image file execution options (IFEO) registry key set.

## Variation 7: AI-determined combination of risky alerts under the same actor process: rare process execution by user and powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: rare process execution by user and powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: Rare process execution by user, PowerShell possibly attempting to execute as administrator, Unsigned process running from a temporary directory.

## Variation 8: AI-determined combination of risky alerts under the same actor process: LDAP traffic from non-standard process with SMB traffic from non-standard process

Name: AI-determined combination of risky alerts under the same actor process: LDAP traffic from non-standard process with SMB traffic from non-standard process
Severity: Medium
Description: A non-standard process communicated over LDAP ports, combined with SMB traffic from a non-standard process under the same actor process. This combination may indicate an attacker performing Active Directory enumeration while leveraging SMB for lateral movement or discovery.

## Variation 9: AI-determined combination of risky alerts under the same actor process: possible arp reconnaissance and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: possible arp reconnaissance and unsigned process running from a temporary directory
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: Possible ARP reconnaissance, Unsigned process running from a temporary directory.

## Variation 10: AI-determined combination of risky alerts under the same actor process: a scripting engine was called to run in command line and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: a scripting engine was called to run in command line and unsigned process running from a temporary directory
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: A scripting engine was called to run in command line, Unsigned process running from a temporary directory.

## Variation 11: AI-determined combination of risky alerts under the same actor process: powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: PowerShell possibly attempting to execute as administrator, Unsigned process running from a temporary directory.

## Variation 12: AI-determined combination of risky alerts under the same actor process: suspicious process loads amsi dll and suspicious amsi decode attempt

Name: AI-determined combination of risky alerts under the same actor process: suspicious process loads amsi dll and suspicious amsi decode attempt
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: Suspicious process loads AMSI DLL, Suspicious AMSI decode attempt.

## Variation 13: AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and unsigned process running from a temporary directory

Name: AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and unsigned process running from a temporary directory
Severity: Medium
Description: A combination of the following alerts detected under the same actor process: Active directory enumeration using built-in nltest.exe, Unsigned process running from a temporary directory.

## Variation 14: AI-determined combination of risky alerts under the same actor process: non browser failed access and access to pastebin

Name: AI-determined combination of risky alerts under the same actor process: non browser failed access and access to pastebin
Severity: Medium
Description: Non-browser failed access to a pastebin-like site combined with non-browser access to a pastebin-like site under the same actor process.

## Variation 15: AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and abnormal communication to a rare domain to a suspicious autonomous system as and a non browser process accessed a website ui

Name: AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and abnormal communication to a rare domain to a suspicious autonomous system as and a non browser process accessed a website ui
Severity: Low
Description: A combination of the following alerts detected under the same actor process: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server, Abnormal Communication to a Rare Domain to a Suspicious Autonomous System (AS), A non-browser process accessed a website UI.

## Variation 16: AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and a process connected to an atypical rare cloud resource and a non browser process accessed a website ui

Name: AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and a process connected to an atypical rare cloud resource and a non browser process accessed a website ui
Severity: Low
Description: A combination of the following alerts detected under the same actor process: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server, A process connected to an atypical rare cloud resource, A non-browser process accessed a website UI.

## Variation 17: AI-determined combination of risky alerts under the same actor process: non browser process downloads content from GitHub and abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal communication to a rare domain to a suspicious autonomous system as

Name: AI-determined combination of risky alerts under the same actor process: non browser process downloads content from GitHub and abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal communication to a rare domain to a suspicious autonomous system as
Severity: Low
Description: A combination of the following alerts detected under the same actor process: Non-browser process downloads content from GitHub, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal Communication to a Rare Domain to a Suspicious Autonomous System (AS).
