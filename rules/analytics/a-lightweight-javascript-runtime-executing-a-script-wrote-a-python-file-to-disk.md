# A lightweight JavaScript runtime executing a script wrote a Python file to disk
Sev: Low
Tactic: Persistence (TA0003); Execution (TA0002)
Tech: Create or Modify System Process (T1543); Command and Scripting Interpreter: Python (T1059.006); Command and Scripting Interpreter: JavaScript (T1059.007)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-lightweight-javascript-runtime-executing-a-script-wrote-a-python-file-to-disk

## Description

A lightweight JavaScript runtime (Bun or Deno) executing a .js file wrote a Python file to disk.

## Attacker's goals

Deploy a Python daemon to disk to maintain persistence on the compromised host.

## Investigative actions

Determine whether it is legitimate for this JavaScript runtime to write Python files on the host. Analyze the executed .js file and the written Python file for malicious content. Check whether the written Python file was subsequently executed or registered for persistence. Review the npm package/command line that invoked the JavaScript runtime for supply-chain compromise.
