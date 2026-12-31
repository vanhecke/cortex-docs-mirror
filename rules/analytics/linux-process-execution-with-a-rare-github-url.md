# Linux process execution with a rare GitHub URL
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter (T1059)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/linux-process-execution-with-a-rare-github-url

## Description

A process was executed with an uncommon GitHub URL in its command line. This may have legitimate uses, but it might also be used by attackers to download malicious payloads.

## Attacker's goals

Download a second stage payload for execution.

## Investigative actions

Check if the initiator process is malicious. Check the user activity on the same agent at that time. Check if the host is a development server. Check if this installation was related to more installations at the same time. Check for additional file/network operations by the same process instance.
