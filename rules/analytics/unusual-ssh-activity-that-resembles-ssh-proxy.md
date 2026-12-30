# Unusual SSH activity that resembles SSH proxy

ID: analytics/unusual-ssh-activity-that-resembles-ssh-proxy
Severity: Informational
Type: analytics_bioc
MITRE: Proxy: Internal Proxy (T1090.001)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

A host initiated and received an unusual SSH connection, which is consistent with being an SSH proxy. This behavior may indicate an attempt to establish covert command and control communication or to exfiltrate data.

## Goal

Attackers aim to establish a covert command and control channel or relay communications through a compromised SSH connection.

## Response

Review the SSH connections to identify any unusual proxy activity or traffic patterns. Investigate the user accounts involved in the SSH connections to determine if credentials were compromised. Additionally, examine logs for any unexpected data transfers or commands that may indicate malicious intent.

## Variation 1: High Volume Unusual SSH activity that resembles SSH proxy

Name: High Volume Unusual SSH activity that resembles SSH proxy
Severity: Low

## Variation 2: Suspicious SSH activity that resembles SSH proxy

Name: Suspicious SSH activity that resembles SSH proxy
Severity: Low

## Variation 3: Unusual SSH activity that resembles SSH proxy detected

Name: Unusual SSH activity that resembles SSH proxy detected
Severity: Low
