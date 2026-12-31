# Unusual SSH Activity
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Protocol Tunneling (T1572)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-ssh-activity

## Description

Unusual SSH activity was detected that involved a higher than usual volume of data transfer and an abnormally long session.

## Attacker's goals

Attackers may use SSH or any similar utility to create a network tunnel to allow an attacker to covertly connect to an internal host.

## Investigative actions

Review the client IP/Agent for using known intelligence tools. Investigate the user accounts involved in the SSH connections to determine if credentials were compromised, Additionally examine logs for any unexpected data transfers or commands that may indicate malicious intent.

## Variations (fields that differ from the rule above)

### Unusual, long SSH activity with tunnel characteristics
Sev: Low

**Description:**
Unusual SSH activity was detected that involved a high volume of data transfer and abnormal session duration.

### Unusual SSH activity with tunnel characteristics to external destination
Sev: Low
