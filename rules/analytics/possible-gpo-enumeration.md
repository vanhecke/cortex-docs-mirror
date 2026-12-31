# Possible GPO Enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Group Policy Discovery (T1615)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: LDAP Analytics (Client), LDAP Analytics (Server)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-gpo-enumeration

## Description

A possible GPO enumeration via LDAP was performed. Such enumeration may be used during attacks against the organization.

## Attacker's goals

An attacker is attempting to enumerate Active Directory.

## Investigative actions

Investigate the LDAP search query for any suspicious indicators. Look for additional LDAP queries the user executed that might be suspicious. Determine whether the search query is generic. Wide search queries (often using wildcards) tend to be more suspicious. In our case, we are looking for targeted search queries. Check if the process executes LDAP search queries as part of its normal behavior.

## Variations (fields that differ from the rule above)

### Suspicious GPO Enumeration by an LDAP tool
Sev: Medium

### Possible GPO Enumeration by a Suspicious Process
Sev: Low
