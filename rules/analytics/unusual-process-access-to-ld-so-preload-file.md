# Unusual process access to ld.so.preload file

ID: analytics/unusual-process-access-to-ld-so-preload-file
Severity: Medium
Type: analytics_bioc
MITRE: Hijack Execution Flow: Dynamic Linker Hijacking (T1574.006)
Tactics: Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers can modify ld.so.preload to inject malicious code into every dynamically linked process, enabling persistence and code execution. This detected operation is considered atypical in terms of access.

## Goal

This allows attackers to inject malicious code into system processes, gain persistence, code injection, evade detection, and potentially escalate privileges.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Download the /etc/ld.so.preload file from the host and see if and what libraries are specified there. Download any library specified and see if it's benign.
