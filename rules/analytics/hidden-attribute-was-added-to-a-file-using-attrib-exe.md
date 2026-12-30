# Hidden Attribute was added to a file using attrib.exe

ID: analytics/hidden-attribute-was-added-to-a-file-using-attrib-exe
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Files and Directories (T1564.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Hidden attribute was added to a file using attrib.exe, adversaries may set files to be hidden to evade detection mechanisms.

## Goal

Hide malware or staged files from standard file explorers.

## Response

Check if the hidden file is malicious. Verify if the process executing the command is malicious. Check for more suspicious actions done by the user and process.
