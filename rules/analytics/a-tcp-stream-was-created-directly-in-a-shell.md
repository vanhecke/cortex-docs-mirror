# A TCP stream was created directly in a shell
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004)
ReqData: XDR Agent
Tags: Shell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-tcp-stream-was-created-directly-in-a-shell

## Description

Attackers may create a TCP stream using the shell command line to generate a reverse shell, enabling remote access to the endpoint.

## Attacker's goals

Attackers may use this device file to create sockets through shell commands as part of a reverse shell.

## Investigative actions

Review the command line used. Search for the corresponding network event. Check the prevalence of the target IP/domain.

## Variations (fields that differ from the rule above)

### A TCP stream was created directly in a shell by a security testing tool
Sev: High

### A TCP stream was created directly in a shell as a reverse shell by a database process or causality
Sev: High
Tactic: Execution (TA0002); Command and Control (TA0011)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Non-Application Layer Protocol (T1095)

### A TCP stream was created directly in a shell as a reverse shell by a web server process or causality
Sev: Medium
Tactic: Execution (TA0002); Command and Control (TA0011)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Non-Application Layer Protocol (T1095)

### A TCP stream was created directly in a shell as a reverse shell
Sev: Medium
Tactic: Execution (TA0002); Command and Control (TA0011)
Tech: Command and Scripting Interpreter: Unix Shell (T1059.004); Non-Application Layer Protocol (T1095)

### A TCP stream was created directly in a shell by a web server or database process or causality
Sev: Medium

### A TCP stream was created directly in a shell as a connectivity probe by a web server or database process or causality

### A TCP stream was created directly in a shell as a connectivity probe
Sev: Informational

### A TCP stream was created directly in a shell by an AI agent
Sev: Medium
