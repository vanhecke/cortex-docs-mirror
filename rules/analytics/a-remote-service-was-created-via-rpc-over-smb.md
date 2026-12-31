# A remote service was created via RPC over SMB
Sev: Low
Tactic: Lateral Movement (TA0008); Execution (TA0002)
Tech: Remote Services: SMB/Windows Admin Shares (T1021.002); System Services: Service Execution (T1569.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Impacket Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-remote-service-was-created-via-rpc-over-smb

## Description

A remote service was created via RPC over SMB.

## Attacker's goals

Process creation on a remote host.

## Investigative actions

Check whether the new process is benign and that the new process is not doing suspicious activity.

## Variations (fields that differ from the rule above)

### A remote service with an uncommon name was created via RPC over SMB
Sev: Medium
