# A user established an SMB connection to multiple hosts

ID: analytics/a-user-established-an-smb-connection-to-multiple-hosts
Severity: Informational
Type: analytics
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user established an SMB connection to multiple hosts. This might indicate an enumeration attempt by a compromised account.

## Goal

Adversaries can effectively map out and strategize their lateral movement within a network by leveraging diverse protocols for reconnaissance.

## Response

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts. Look for the process that initiated this activity on the remote host. Check if the user is authorized to perform such activity.

## Variation 1: A user established an SMB connection to multiple hosts for the first time

Name: A user established an SMB connection to multiple hosts for the first time
Severity: Medium

## Variation 2: A user performed an abnormal SMB activity to multiple hosts

Name: A user performed an abnormal SMB activity to multiple hosts
Severity: Low
