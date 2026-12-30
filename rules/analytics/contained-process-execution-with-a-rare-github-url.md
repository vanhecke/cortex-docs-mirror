# Contained process execution with a rare GitHub URL

ID: analytics/contained-process-execution-with-a-rare-github-url
Severity: Low
Type: analytics_bioc
MITRE: User Execution: Malicious Image (T1204.003)
Tactics: Execution (TA0002)
Data sources: XDR Agent

A contained process was executed with a suspicious GitHub url in the command line. This may be a legitimate use, but this technique is frequently used by attackers to download malicious payloads.

## Goal

Download a second stage payload for execution.

## Response

Check if the initiator process is malicious. Check the user activity on the same container at that time. Check if the container is a development container. Check if this installation was related to more installations at the same time. Check for additional file/network operations by the same process instance.
