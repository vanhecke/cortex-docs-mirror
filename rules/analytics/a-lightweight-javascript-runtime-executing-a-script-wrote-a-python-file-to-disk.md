# A lightweight JavaScript runtime executing a script wrote a Python file to disk

ID: analytics/a-lightweight-javascript-runtime-executing-a-script-wrote-a-python-file-to-disk
Severity: Low
Type: analytics_bioc
MITRE: Create or Modify System Process (T1543), Command and Scripting Interpreter: Python (T1059.006), Command and Scripting Interpreter: JavaScript (T1059.007)
Tactics: Persistence (TA0003), Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A lightweight JavaScript runtime (Bun or Deno) executing a .js file wrote a Python file to disk.

## Goal

Deploy a Python daemon to disk to maintain persistence on the compromised host.

## Response

Determine whether it is legitimate for this JavaScript runtime to write Python files on the host. Analyze the executed .js file and the written Python file for malicious content. Check whether the written Python file was subsequently executed or registered for persistence. Review the npm package/command line that invoked the JavaScript runtime for supply-chain compromise.
