# Unusual SSH Activity

ID: analytics/unusual-ssh-activity
Severity: Informational
Type: analytics
MITRE: Protocol Tunneling (T1572)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

Unusual SSH activity was detected that involved a higher than usual volume of data transfer and an abnormally long session.

## Goal

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Response

Review the client IP/Agent for using known intelligence tools. Investigate the user accounts involved in the SSH connections to determine if credentials were compromised, Additionally examine logs for any unexpected data transfers or commands that may indicate malicious intent.

## Variation 1: Unusual, long SSH activity with tunnel characteristics

Name: Unusual, long SSH activity with tunnel characteristics
Severity: Low
Description: Unusual SSH activity was detected that involved a high volume of data transfer and abnormal session duration.

## Variation 2: Unusual SSH activity with tunnel characteristics to external destination

Name: Unusual SSH activity with tunnel characteristics to external destination
Severity: Low
