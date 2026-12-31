# Successful unusual guest user invitation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/successful-unusual-guest-user-invitation

## Description

An identity successfully invited a guest user to the tenant with unusual characteristics.

## Attacker's goals

An attacker can invite users to for evasion.

## Investigative actions

Check who is the invited guest user. Check whether the inviter is permitted to perform such actions. Check if the domain of the invited guest is allowed for invitations in the organization.

## Variations (fields that differ from the rule above)

### Rare successful guest invitation in the organization
Sev: Low

**Description:**
An identity successfully invited a suspicious guest user to the tenant.
