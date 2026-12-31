# Suspicious proxy environment variable setting
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Proxy: Internal Proxy (T1090.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/suspicious-proxy-environment-variable-setting

## Description

Suspicious proxy environment variable change or definition with a rare command line.

## Attacker's goals

Adversaries may use an internal proxy to direct command and control traffic between two or more systems in a compromised environment.

## Investigative actions

Investigate the process activities and try to understand the network impact os the new proxy setting.
