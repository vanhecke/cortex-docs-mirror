# A process connected to a rare external host
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-connected-to-a-rare-external-host

## Description

A process connected to an external host name or directly to an IP address, which is rarely connected to from the organization.

## Attacker's goals

Beacon to C2 server and/or exfiltrate data.

## Investigative actions

Check whether the process was injected or otherwise subverted for malicious use.

## Variations (fields that differ from the rule above)

### MSBuild process connected to a rare external host
Sev: High
Tactic: Stealth (TA0005); Command and Control (TA0011)
Tech: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001); Application Layer Protocol (T1071)

**Description:**
MSBuild normally does not make any network connections. This unusual activity may be malicious since attackers can leverage MSBuild for code execution.

**Investigative actions:**
Check if CGO actor process is not code developing tool (IDE) and whether the actor process subverted for malicious use.

### MSBuild process connected to a rare external host
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001)

**Description:**
MSBuild normally does not make any network connections. This unusual activity may be malicious since attackers can leverage MSBuild for code execution.

**Investigative actions:**
Check if CGO actor process is not code developing tool (IDE) and whether the actor process subverted for malicious use.

### LOLBIN spawned by an Office executable connected to a rare external host
Sev: High

**Description:**
A LOLBIN run by an Office process connected to an external IP address or host, which is rarely connected to from the organization.

### A curl process connected to a rare external host

### VSCode extension process connected to a rare external host
Sev: Low

**Description:**
A VSCode extension connected to an external IP address or host, which is rarely connected to from the organization.

### UNIX LOLBIN process connected to a rare external host
Sev: Low

**Description:**
A UNIX LOLBIN connected to an external IP address or host, which is rarely connected to from the organization.
