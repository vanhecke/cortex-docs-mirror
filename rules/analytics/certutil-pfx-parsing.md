# Certutil pfx parsing
Sev: Low
Tactic: Collection (TA0009)
Tech: Data from Local System (T1005)
ReqData: XDR Agent
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/certutil-pfx-parsing

## Description

Certutil was used to parse a pfx certificate file.

## Attacker's goals

Attackers want to check pfx details. If details suffice, the correct certificate can be used for authentication, persistence or NTLM extraction.

## Investigative actions

Check if the pfx parsing is legitimate for the user (Testing, IT, etc.). Follow further actions done by the user (ex. authentication using certificates).
