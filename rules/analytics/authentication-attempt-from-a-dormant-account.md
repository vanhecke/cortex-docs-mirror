# Authentication Attempt From a Dormant Account
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Valid Accounts (T1078)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 31 Days
src: analytics-alerts/alerts-by-name/authentication-attempt-from-a-dormant-account

## Description

A dormant user account tried to authenticate to a service using a TGS after having been unused for a year or more. This may indicate the account is misused by an attacker.

## Attacker's goals

Use a compromised user account that has not been used in a long time and therefore less likely to be noticed.

## Investigative actions

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variations (fields that differ from the rule above)

### Authentication Attempt From a Dormant Account to a sensitive server
Sev: Low

**Description:**
A dormant user account tried to authenticate to a service using a TGS after having been unused for a year or more. This may indicate the account is misused by an attacker on a sensitive server.
