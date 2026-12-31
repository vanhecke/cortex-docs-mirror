# Extracting credentials from Unix files
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/extracting-credentials-from-unix-files

## Description

Suspicious Unix files containing insecurely stored credentials were accessed.

## Attacker's goals

Adversaries may search local file systems and remote file shares for files containing insecurely stored credentials.

## Investigative actions

Investigate the process activities and use of the extracted credentials.
