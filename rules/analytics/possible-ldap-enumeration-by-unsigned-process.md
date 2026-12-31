# Possible LDAP enumeration by unsigned process
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client)
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-ldap-enumeration-by-unsigned-process

## Description

An unsigned process performed multiple different LDAP search queries. This may be indicative of LDAP enumeration.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Check if the process executes LDAP search queries as part of its normal behavior. Investigate the LDAP search query for any suspicious indicators. Determine whether the search query is generic. Generic search queries (often using wildcards) tend to be more suspicious.

## Variations (fields that differ from the rule above)

### Possible LDAP enumeration by unsigned process
Sev: Medium

### Possible LDAP enumeration by unsigned process
Sev: Low
