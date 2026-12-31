# Multiple uncommon SSH Servers with the same Server host key
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Adversary-in-the-Middle (T1557)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-uncommon-ssh-servers-with-the-same-server-host-key

## Description

Multiple uncommon SSH servers were observed using the same host key.

## Attacker's goals

Attackers may attempt to move laterally within the network by exploiting and relaying stolen client credentials to another SSH server.

## Investigative actions

Audit the authentication attempts to the SSH server using the same key. Look for unusual or repeated connections from the same or unexpected hosts. Audit Client Credentials, check for any signs of compromised client credentials being used on different SSH servers.
