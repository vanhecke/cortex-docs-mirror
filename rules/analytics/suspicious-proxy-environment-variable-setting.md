# Suspicious proxy environment variable setting

ID: analytics/suspicious-proxy-environment-variable-setting
Severity: Informational
Type: analytics_bioc
MITRE: Proxy: Internal Proxy (T1090.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

Suspicious proxy environment variable change or definition with a rare command line.

## Goal

Adversaries may use an internal proxy to direct command and control traffic between two or more systems in a compromised environment.

## Response

Investigate the process activities and try to understand the network impact os the new proxy setting.
