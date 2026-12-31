# Possible Kerberos relay attack
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548)
ReqData: Windows Event Collector; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/possible-kerberos-relay-attack

## Description

A suspicious local network login was observed, which might indicate on Kerberos relay attack. This attack can lead to privilege escalation by obtaining system privileges on the target.

## Attacker's goals

An attacker is attempting to elevate its privileges on the machine.

## Investigative actions

Check for any other suspicious activity related to the host involved in the alert. Look for a new machine that was added to the domain.
