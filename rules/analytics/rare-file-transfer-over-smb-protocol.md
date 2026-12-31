# Rare file transfer over SMB protocol
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: XDR Agent
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/rare-file-transfer-over-smb-protocol

## Description

The endpoint performed an abnormal file transfer over SMB to a remote host.

## Attacker's goals

Attackers may attempt to gain persistence or move laterally over the network by dropping executable files and scripts on remote hosts using the SMB protocol.

## Investigative actions

Inspect the file that was transferred to the remote host. Verify that this isn't IT activity.
