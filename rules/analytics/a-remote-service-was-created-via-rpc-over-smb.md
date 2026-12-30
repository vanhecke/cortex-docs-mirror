# A remote service was created via RPC over SMB

ID: analytics/a-remote-service-was-created-via-rpc-over-smb
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: SMB/Windows Admin Shares (T1021.002), System Services: Service Execution (T1569.002)
Tactics: Lateral Movement (TA0008), Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics

A remote service was created via RPC over SMB.

## Goal

Process creation on a remote host.

## Response

Check whether the new process is benign and that the new process is not doing suspicious activity.

## Variation 1: A remote service with an uncommon name was created via RPC over SMB

Name: A remote service with an uncommon name was created via RPC over SMB
Severity: Medium
