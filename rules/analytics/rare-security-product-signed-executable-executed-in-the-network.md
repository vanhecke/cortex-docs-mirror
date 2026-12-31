# Rare security product signed executable executed in the network
Sev: Low
Tactic: Stealth (TA0005)
Tech: Exploitation for Stealth (T1211)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-security-product-signed-executable-executed-in-the-network

## Description

Attackers may attempt to install a security product with a known vulnerability to bypass security features.

## Attacker's goals

Adversaries may exploit the application vulnerability to bypass security features.

## Investigative actions

Check if the security product was installed by a legitimate user and intentionally.
