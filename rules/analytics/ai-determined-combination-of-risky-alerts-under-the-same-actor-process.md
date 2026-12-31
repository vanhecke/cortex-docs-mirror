# AI-determined combination of risky alerts under the same actor process
Sev: Informational
Tactic: Execution (TA0002)
Tech: User Execution (T1204); Native API (T1106)
ReqData: Palo Alto Networks Platform Alerts
Tags: AI Insight Fusion Analytics
ActP: 14 Days
TestP: 12 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ai-determined-combination-of-risky-alerts-under-the-same-actor-process

## Description

Multiple alerts likely to be associated with an incident were identified under the same actor process.

## Attacker's goals

Perform multiple activities to achieve the attacker's goals in the target environment.

## Investigative actions

Investigate the actor process of these alerts. Track down other suspicious activity under this actor process.

## Variations (fields that differ from the rule above)

### AI-determined combination of risky alerts under the same actor process: wscript cscript executed from a temporary directory and wscript exe connects to an external network and unsigned process running from a temporary directory
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: Wscript / Cscript executed from a temporary directory, Wscript.exe connects to an external network, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and microsoft html application host spawns from cmd or powershell
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: Active directory enumeration using built-in nltest.exe, Microsoft HTML Application Host spawns from CMD or PowerShell.

### AI-determined combination of risky alerts under the same actor process: new service created via command line and vbscript execution from the command line
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: New service created via command line, VBScript execution from the command line.

### AI-determined combination of risky alerts under the same actor process: commonly abused process launched as a system service and elevation to system via service creation
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: Commonly abused process launched as a system service, Elevation to SYSTEM via service creation.

### AI-determined combination of risky alerts under the same actor process: new service created via command line and powershell calling invoke expression argument
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: New service created via command line, PowerShell calling Invoke-Expression argument.

### AI-determined combination of risky alerts under the same actor process: globally uncommon high entropy module was loaded and image file execution options ifeo registry key set
Sev: High

**Description:**
A combination of the following alerts detected under the same actor process: Globally uncommon high entropy module was loaded, Image file execution options (IFEO) registry key set.

### AI-determined combination of risky alerts under the same actor process: rare process execution by user and powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: Rare process execution by user, PowerShell possibly attempting to execute as administrator, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: LDAP traffic from non-standard process with SMB traffic from non-standard process
Sev: Medium

**Description:**
A non-standard process communicated over LDAP ports, combined with SMB traffic from a non-standard process under the same actor process. This combination may indicate an attacker performing Active Directory enumeration while leveraging SMB for lateral movement or discovery.

### AI-determined combination of risky alerts under the same actor process: possible arp reconnaissance and unsigned process running from a temporary directory
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: Possible ARP reconnaissance, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: a scripting engine was called to run in command line and unsigned process running from a temporary directory
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: A scripting engine was called to run in command line, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: powershell possibly attempting to execute as administrator and unsigned process running from a temporary directory
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: PowerShell possibly attempting to execute as administrator, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: suspicious process loads amsi dll and suspicious amsi decode attempt
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: Suspicious process loads AMSI DLL, Suspicious AMSI decode attempt.

### AI-determined combination of risky alerts under the same actor process: active directory enumeration using built in nltest exe and unsigned process running from a temporary directory
Sev: Medium

**Description:**
A combination of the following alerts detected under the same actor process: Active directory enumeration using built-in nltest.exe, Unsigned process running from a temporary directory.

### AI-determined combination of risky alerts under the same actor process: non browser failed access and access to pastebin
Sev: Medium

**Description:**
Non-browser failed access to a pastebin-like site combined with non-browser access to a pastebin-like site under the same actor process.

### AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and abnormal communication to a rare domain to a suspicious autonomous system as and a non browser process accessed a website ui
Sev: Low

**Description:**
A combination of the following alerts detected under the same actor process: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server, Abnormal Communication to a Rare Domain to a Suspicious Autonomous System (AS), A non-browser process accessed a website UI.

### AI-determined combination of risky alerts under the same actor process: abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal network communication with a rare combination of http user agent and http server and a process connected to an atypical rare cloud resource and a non browser process accessed a website ui
Sev: Low

**Description:**
A combination of the following alerts detected under the same actor process: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server, A process connected to an atypical rare cloud resource, A non-browser process accessed a website UI.

### AI-determined combination of risky alerts under the same actor process: non browser process downloads content from GitHub and abnormal network communication with a rare combination of http user agent and http server where both the user agent and the http server are rare and abnormal communication to a rare domain to a suspicious autonomous system as
Sev: Low

**Description:**
A combination of the following alerts detected under the same actor process: Non-browser process downloads content from GitHub, Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare, Abnormal Communication to a Rare Domain to a Suspicious Autonomous System (AS).
