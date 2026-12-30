# A Possible crypto miner was detected on a host

ID: analytics/a-possible-crypto-miner-was-detected-on-a-host
Severity: Medium
Type: analytics_bioc
MITRE: Resource Hijacking (T1496)
Tactics: Impact (TA0040)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent

The host produced traffic consistent with the crypto mining.

## Goal

Abuse resources to mine crypto coins.

## Response

Check the host for crypto mining client software. Look for differences in the resource consumption from this host. Examine the client's network traffic for suspicious domains affiliated with mining or mining pools.
