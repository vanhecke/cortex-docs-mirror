# Discovery of misconfigured certificate templates using LDAP
Sev: Medium
Tactic: Discovery (TA0007)
Tech: File and Directory Discovery (T1083)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/discovery-of-misconfigured-certificate-templates-using-ldap

## Description

An LDAP query searching for misconfigured certificate templates was executed.

## Attacker's goals

An attacker can use misconfigured certificate templates for escalation and authentication.

## Investigative actions

Check if the LDAP search query was allowed for the user (logged on at event time) or process. Investigate the LDAP search query for any suspicious indicators.

## Variations (fields that differ from the rule above)

### Frequent LDAP discovery of misconfigured certificate templates by a common process
Sev: Low

**Description:**
An LDAP query searching for misconfigured certificate templates was executed regularly by a common process.
