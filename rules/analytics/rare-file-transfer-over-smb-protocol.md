# Rare file transfer over SMB protocol

ID: analytics/rare-file-transfer-over-smb-protocol
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: NDR Lateral Movement Analytics

The endpoint performed an abnormal file transfer over SMB to a remote host.

## Goal

Attackers may attempt to gain persistence or move laterally over the network by dropping executable files and scripts on remote hosts using the SMB protocol.

## Response

Inspect the file that was transferred to the remote host. Verify that this isn't IT activity.
