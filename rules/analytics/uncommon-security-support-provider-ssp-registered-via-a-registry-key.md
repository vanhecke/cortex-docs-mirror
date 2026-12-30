# Uncommon Security Support Provider (SSP) registered via a registry key

ID: analytics/uncommon-security-support-provider-ssp-registered-via-a-registry-key
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Autostart Execution: Security Support Provider (T1547.005)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Security Support Provider (SSP) exposes a number of callbacks to be invoked during certain authentication and authorization events. An attacker may register SSP to try and gain access to clear text passwords.

## Goal

Gain clear text passwords and persistency in the network.

## Response

Audit the specific key values to verify that the additional values are trusted.
