# A Possible crypto miner was detected on a host
Sev: Medium
Tactic: Impact (TA0040)
Tech: Resource Hijacking (T1496)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-possible-crypto-miner-was-detected-on-a-host

## Description

The host produced traffic consistent with the crypto mining.

## Attacker's goals

Abuse resources to mine crypto coins.

## Investigative actions

Check the host for crypto mining client software. Look for differences in the resource consumption from this host. Examine the client's network traffic for suspicious domains affiliated with mining or mining pools.
