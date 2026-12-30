# Multiple uncommon SSH Servers with the same Server host key

ID: analytics/multiple-uncommon-ssh-servers-with-the-same-server-host-key
Severity: Low
Type: analytics_bioc
MITRE: Adversary-in-the-Middle (T1557)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

Multiple uncommon SSH servers were observed using the same host key.

## Goal

Attackers may attempt to move laterally within the network by exploiting and relaying stolen client credentials to another SSH server.

## Response

Audit the authentication attempts to the SSH server using the same key. Look for unusual or repeated connections from the same or unexpected hosts. Audit Client Credentials, check for any signs of compromised client credentials being used on different SSH servers.
