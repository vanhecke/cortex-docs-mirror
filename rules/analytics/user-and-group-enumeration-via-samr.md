# User and Group Enumeration via SAMR

ID: analytics/user-and-group-enumeration-via-samr
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Permission Groups Discovery (T1069)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

The endpoint performed unfamiliar SAMR querying activity to a domain controller.

## Goal

An adversary may enumerate users and groups to gain information and plan its lateral movement over the network.

## Response

Check if the host is a newly deployed server that provides RPC-based services to multiple hosts. Check if there are any other suspicious activities originating from the same machine.
