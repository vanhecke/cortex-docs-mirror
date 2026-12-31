# A user certificate was issued with a mismatch
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004); Credential Access (TA0006)
Tech: Account Manipulation (T1098); Valid Accounts (T1078); Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-certificate-was-issued-with-a-mismatch

## Description

A certificate was issued to a user who was not the requester, this may indicate a certificate manipulation.

## Attacker's goals

Attackers may try to obtain certificates for privileged accounts or systems they do not normally have access to, to gain elevated access and move laterally within the network.

## Investigative actions

Verify the activity with the performing user. Identify if the requester is a user or system that normally requests certificates on behalf of other entities (e.g., a Mobile Device Management system). Search for further indicators of potential compromise, including atypical login behaviors, unauthorized attempts at privilege escalation, or lateral movements within the network attributed to the requester. Examine whether the mismatch between the requester and the subject is consistent with known and anticipated practices, or if it represents an unusual deviation. Check for possible certificate authentications with the subject user.

## Variations (fields that differ from the rule above)

### Suspicious certificate issuance with a mismatch
Sev: Low

**Description:**
A user certificate was issued with a mismatch. This requester doesn't usually ask for a certificates on behalf of another subject. This may indicate a certificate manipulation.
