# A TCP stream was created directly in a shell

ID: analytics/a-tcp-stream-was-created-directly-in-a-shell
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Shell Analytics

Attackers may create a TCP stream using the shell command line to generate a reverse shell, enabling remote access to the endpoint.

## Goal

Attackers may use this device file to create sockets through shell commands as part of a reverse shell.

## Response

Review the command line used. Search for the corresponding network event. Check the prevalence of the target IP/domain.

## Variation 1: A TCP stream was created directly in a shell by a security testing tool

Name: A TCP stream was created directly in a shell by a security testing tool
Severity: High

## Variation 2: A TCP stream was created directly in a shell as a reverse shell by a database process or causality

Name: A TCP stream was created directly in a shell as a reverse shell by a database process or causality
Severity: High
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Non-Application Layer Protocol (T1095)
Tactics: Execution (TA0002), Command and Control (TA0011)

## Variation 3: A TCP stream was created directly in a shell as a reverse shell by a web server process or causality

Name: A TCP stream was created directly in a shell as a reverse shell by a web server process or causality
Severity: Medium
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Non-Application Layer Protocol (T1095)
Tactics: Execution (TA0002), Command and Control (TA0011)

## Variation 4: A TCP stream was created directly in a shell as a reverse shell

Name: A TCP stream was created directly in a shell as a reverse shell
Severity: Medium
MITRE: Command and Scripting Interpreter: Unix Shell (T1059.004), Non-Application Layer Protocol (T1095)
Tactics: Execution (TA0002), Command and Control (TA0011)

## Variation 5: A TCP stream was created directly in a shell by a web server or database process or causality

Name: A TCP stream was created directly in a shell by a web server or database process or causality
Severity: Medium

## Variation 6: A TCP stream was created directly in a shell as a connectivity probe by a web server or database process or causality

Name: A TCP stream was created directly in a shell as a connectivity probe by a web server or database process or causality

## Variation 7: A TCP stream was created directly in a shell as a connectivity probe

Name: A TCP stream was created directly in a shell as a connectivity probe
Severity: Informational

## Variation 8: A TCP stream was created directly in a shell by an AI agent

Name: A TCP stream was created directly in a shell by an AI agent
Severity: Medium
