# Discovery of misconfigured certificate templates using LDAP

ID: analytics/discovery-of-misconfigured-certificate-templates-using-ldap
Severity: Medium
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: LDAP Analytics (Client), LDAP Analytics (Server), Active Directory Certificate Services Analytics

An LDAP query searching for misconfigured certificate templates was executed.

## Goal

An attacker can use misconfigured certificate templates for escalation and authentication.

## Response

Check if the LDAP search query was allowed for the user (logged on at event time) or process. Investigate the LDAP search query for any suspicious indicators.

## Variation 1: Frequent LDAP discovery of misconfigured certificate templates by a common process

Name: Frequent LDAP discovery of misconfigured certificate templates by a common process
Severity: Low
Description: An LDAP query searching for misconfigured certificate templates was executed regularly by a common process.
