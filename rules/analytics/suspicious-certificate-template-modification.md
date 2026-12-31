# Suspicious certificate template modification
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/suspicious-certificate-template-modification

## Description

A certificate template was updated with a possible misconfiguration. This may indicate the exploitation of misconfigured certificate template access control (ESC4).

## Attacker's goals

An attacker is attempting to exploit AD CS misconfigurations to obtain certificates that can be used for credential theft and privilege escalation.

## Investigative actions

Review the AD CS configuration for vulnerable templates and EKU settings.* Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes.

## Variations (fields that differ from the rule above)

### Certificate template was updated to be vulnerable to AD CS ESC attack
Sev: Medium

**Description:**
A certificate template was updated, making it vulnerable to an AD CS ESC attack. This may indicate the potential abuse of AD CS ESC4.

### Certificate template was updated with a misconfiguration configuration
Sev: Low

**Description:**
A certificate template was updated with new misconfiguration. This may indicate a potential AD CS ESC4 attack.
