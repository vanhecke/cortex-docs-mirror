# Suspicious Certutil AD CS contact

ID: analytics/suspicious-certutil-ad-cs-contact
Severity: Low
Type: analytics_bioc
MITRE: System Service Discovery (T1007), Steal or Forge Authentication Certificates (T1649)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent
Tags: Active Directory Certificate Services Analytics

A suspicious occurrence of Certutil attempted to contact the AD CS Request Interface.

## Goal

An attacker might look for AD CS servers, certificate templates or request certificates. With the wrong setting or loose vulnerable templates or enabled enrollment, the attacker will be able to authenticate as users on the network.

## Response

Look at further action done by the user. Investigate whether other non-standard operations were done regarding the AD CS.

## Variation 1: Suspicious Certutil AD CS Admin Interface contact

Name: Suspicious Certutil AD CS Admin Interface contact
Severity: Medium
Description: A suspicious occurrence of Certutil attempted to contact the AD CS Admin Interface.
