# Weakly-Encrypted Kerberos Ticket Requested
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 30 Days
src: analytics-alerts/alerts-by-name/weakly-encrypted-kerberos-ticket-requested

## Description

A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes and is typically a sign of a Kerberoasting attack.

## Attacker's goals

Crack account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### Weakly-Encrypted Kerberos Ticket Requested on a sensitive server
Sev: Medium

**Description:**
A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes and is typically a sign of a Kerberoasting attack. This action occurred on a sensitive server, which may indicate a malicious activity.
