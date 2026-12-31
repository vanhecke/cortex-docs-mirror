# Hidden Attribute was added to a file using attrib.exe
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Hidden Files and Directories (T1564.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/hidden-attribute-was-added-to-a-file-using-attrib-exe

## Description

Hidden attribute was added to a file using attrib.exe, adversaries may set files to be hidden to evade detection mechanisms.

## Attacker's goals

Hide malware or staged files from standard file explorers.

## Investigative actions

Check if the hidden file is malicious. Verify if the process executing the command is malicious. Check for more suspicious actions done by the user and process.
