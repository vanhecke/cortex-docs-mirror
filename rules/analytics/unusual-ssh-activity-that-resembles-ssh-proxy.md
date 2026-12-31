# Unusual SSH activity that resembles SSH proxy
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Proxy: Internal Proxy (T1090.001)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-ssh-activity-that-resembles-ssh-proxy

## Description

A host initiated and received an unusual SSH connection, which is consistent with being an SSH proxy. This behavior may indicate an attempt to establish covert command and control communication or to exfiltrate data.

## Attacker's goals

Attackers aim to establish a covert command and control channel or relay communications through a compromised SSH connection.

## Investigative actions

Review the SSH connections to identify any unusual proxy activity or traffic patterns. Investigate the user accounts involved in the SSH connections to determine if credentials were compromised. Additionally, examine logs for any unexpected data transfers or commands that may indicate malicious intent.

## Variations (fields that differ from the rule above)

### High Volume Unusual SSH activity that resembles SSH proxy
Sev: Low

### Suspicious SSH activity that resembles SSH proxy
Sev: Low

### Unusual SSH activity that resembles SSH proxy detected
Sev: Low
