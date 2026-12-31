# Suspicious Certutil AD CS contact
Sev: Low
Tactic: Discovery (TA0007); Credential Access (TA0006)
Tech: System Service Discovery (T1007); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-certutil-ad-cs-contact

## Description

A suspicious occurrence of Certutil attempted to contact the AD CS Request Interface.

## Attacker's goals

An attacker might look for AD CS servers, certificate templates or request certificates. With the wrong setting or loose vulnerable templates or enabled enrollment, the attacker will be able to authenticate as users on the network.

## Investigative actions

Look at further action done by the user. Investigate whether other non-standard operations were done regarding the AD CS.

## Variations (fields that differ from the rule above)

### Suspicious Certutil AD CS Admin Interface contact
Sev: Medium

**Description:**
A suspicious occurrence of Certutil attempted to contact the AD CS Admin Interface.
