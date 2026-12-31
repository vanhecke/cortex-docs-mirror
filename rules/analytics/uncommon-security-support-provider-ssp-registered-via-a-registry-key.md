# Uncommon Security Support Provider (SSP) registered via a registry key
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Boot or Logon Autostart Execution: Security Support Provider (T1547.005)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-security-support-provider-ssp-registered-via-a-registry-key

## Description

Security Support Provider (SSP) exposes a number of callbacks to be invoked during certain authentication and authorization events. An attacker may register SSP to try and gain access to clear text passwords.

## Attacker's goals

Gain clear text passwords and persistency in the network.

## Investigative actions

Audit the specific key values to verify that the additional values are trusted.
