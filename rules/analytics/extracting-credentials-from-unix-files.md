# Extracting credentials from Unix files

ID: analytics/extracting-credentials-from-unix-files
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Suspicious Unix files containing insecurely stored credentials were accessed.

## Goal

Adversaries may search local file systems and remote file shares for files containing insecurely stored credentials.

## Response

Investigate the process activities and use of the extracted credentials.
