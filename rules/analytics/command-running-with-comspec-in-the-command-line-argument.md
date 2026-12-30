# Command running with COMSPEC in the command line argument

ID: analytics/command-running-with-comspec-in-the-command-line-argument
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Windows Command Shell (T1059.003)
Tactics: Execution (TA0002)
Data sources: XDR Agent

COMSPEC is an environmental variable that points to cmd.exe. Attackers may use this command to obfuscate their command and avoid detection.

## Goal

Attackers might use environment variables to try and avoid being detected and obfuscate their commands.

## Response

Investigate the actor and the command line that executed with COMSPEC Verify that the command executed from a trusted source.
