# A Python process spawned a standalone JavaScript runtime
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059); Command and Scripting Interpreter: JavaScript (T1059.007); Command and Scripting Interpreter: Python (T1059.006)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-python-process-spawned-a-standalone-javascript-runtime

## Description

A Python process spawned a standalone JavaScript runtime (Bun or Deno). This cross-runtime execution is uncommon in legitimate workflows and is associated with supply-chain campaigns.

## Attacker's goals

Hand execution over from a compromised Python environment to a standalone JavaScript runtime to run a malicious payload and steal developer or cloud credentials.

## Investigative actions

Determine whether it is legitimate for this Python environment to invoke a Bun or Deno runtime. Review the JavaScript payload executed by the runtime and the package that triggered it. Inspect the environment for malicious python scripts. Check for follow-on activity such as reading Git authentication tokens or cloud credentials.

## Variations (fields that differ from the rule above)

### A Python process spawned a standalone JavaScript runtime with an anomalous process chain
Sev: Medium
