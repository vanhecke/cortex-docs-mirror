# Command running with COMSPEC in the command line argument
Sev: Low
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: Windows Command Shell (T1059.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/command-running-with-comspec-in-the-command-line-argument

## Description

COMSPEC is an environmental variable that points to cmd.exe. Attackers may use this command to obfuscate their command and avoid detection.

## Attacker's goals

Attackers might use environment variables to try and avoid being detected and obfuscate their commands.

## Investigative actions

Investigate the actor and the command line that executed with COMSPEC Verify that the command executed from a trusted source.
