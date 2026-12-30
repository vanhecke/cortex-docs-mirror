# Credential file discovery from JavaScript scripting runtime

ID: analytics/credential-file-discovery-from-javascript-scripting-runtime
Severity: High
Type: analytics
MITRE: Unsecured Credentials: Credentials In Files (T1552.001), Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: JavaScript (T1059.007)
Tactics: Credential Access (TA0006), Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A JavaScript runtime (Bun or Deno) read credential files from multiple distinct credential families in a short time window, a pattern typical of automated credential harvesting.

## Goal

Harvest developer, cloud, and infrastructure credentials from local files to enable lateral movement and downstream supply-chain compromise.

## Response

Investigate the JS package/script executed by the runtime and determine if it is part of a legitimate workflow. Identify which credential files were read and whether the credentials were exfiltrated or used. Rotate any credentials whose files were accessed. Check for other indicators of a supply-chain attack on the host.
