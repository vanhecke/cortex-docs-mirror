# Modification of NTLM restrictions in the Registry

ID: analytics/modification-of-ntlm-restrictions-in-the-registry
Severity: Low
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Allowing the transmission of NTLM could be part of an NTLM downgrade or an Internal Monologue attack.

## Goal

Downgrading to a lower NTLM version gives the attacker an easy way to retrieve NTLM hashes from a Windows machine.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
