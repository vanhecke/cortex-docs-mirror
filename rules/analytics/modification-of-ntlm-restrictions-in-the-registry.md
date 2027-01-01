# Modification of NTLM restrictions in the Registry
Sev: Low
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/modification-of-ntlm-restrictions-in-the-registry

## Description

Allowing the transmission of NTLM could be part of an NTLM downgrade or an Internal Monologue attack.

## Attacker's goals

Downgrading to a lower NTLM version gives the attacker an easy way to retrieve NTLM hashes from a Windows machine.

## Investigative actions

[shared B0244]
