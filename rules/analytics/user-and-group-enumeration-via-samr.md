# User and Group Enumeration via SAMR
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery (T1069)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-and-group-enumeration-via-samr

## Description

The endpoint performed unfamiliar SAMR querying activity to a domain controller.

## Attacker's goals

An adversary may enumerate users and groups to gain information and plan its lateral movement over the network.

## Investigative actions

Check if the host is a newly deployed server that provides RPC-based services to multiple hosts. Check if there are any other suspicious activities originating from the same machine.
