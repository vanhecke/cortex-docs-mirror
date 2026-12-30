# A Python process spawned a standalone JavaScript runtime

ID: analytics/a-python-process-spawned-a-standalone-javascript-runtime
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Command and Scripting Interpreter: JavaScript (T1059.007), Command and Scripting Interpreter: Python (T1059.006)
Tactics: Execution (TA0002)
Data sources: XDR Agent

A Python process spawned a standalone JavaScript runtime (Bun or Deno). This cross-runtime execution is uncommon in legitimate workflows and is associated with supply-chain campaigns.

## Goal

Hand execution over from a compromised Python environment to a standalone JavaScript runtime to run a malicious payload and steal developer or cloud credentials.

## Response

Determine whether it is legitimate for this Python environment to invoke a Bun or Deno runtime. Review the JavaScript payload executed by the runtime and the package that triggered it. Inspect the environment for malicious python scripts. Check for follow-on activity such as reading Git authentication tokens or cloud credentials.

## Variation 1: A Python process spawned a standalone JavaScript runtime with an anomalous process chain

Name: A Python process spawned a standalone JavaScript runtime with an anomalous process chain
Severity: Medium
