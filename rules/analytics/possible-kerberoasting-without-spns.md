# Possible Kerberoasting without SPNs
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Kerberos Tickets: Kerberoasting (T1558.003)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-kerberoasting-without-spns

## Description

A user specifically requested weak and deprecated encryption in a Kerberos TGS request. This provides easy-to-crack hashes, and is typically a sign of a Kerberoasting attack. The requested service was specified by using a suspicious SPN type, which is often used by Kerberoasting tools to request by SAN instead of SPN.

## Attacker's goals

Crack service account credentials by obtaining an easy-to-crack Kerberos ticket.

## Investigative actions

Check who used the host at the time of the alert to rule out a benign service or tool requesting weak Kerberos encryption.

## Variations (fields that differ from the rule above)

### Possible Kerberoasting without SPNs on a sensitive server
Sev: Medium
