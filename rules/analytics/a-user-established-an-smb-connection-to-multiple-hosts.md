# A user established an SMB connection to multiple hosts
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-established-an-smb-connection-to-multiple-hosts

## Description

A user established an SMB connection to multiple hosts. This might indicate an enumeration attempt by a compromised account.

## Attacker's goals

Adversaries can effectively map out and strategize their lateral movement within a network by leveraging diverse protocols for reconnaissance.

## Investigative actions

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts. Look for the process that initiated this activity on the remote host. Check if the user is authorized to perform such activity.

## Variations (fields that differ from the rule above)

### A user established an SMB connection to multiple hosts for the first time
Sev: Medium

### A user performed an abnormal SMB activity to multiple hosts
Sev: Low
