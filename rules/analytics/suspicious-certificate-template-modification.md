# Suspicious certificate template modification

ID: analytics/suspicious-certificate-template-modification
Severity: Informational
Type: analytics_bioc
MITRE: Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A certificate template was updated with a possible misconfiguration. This may indicate the exploitation of misconfigured certificate template access control (ESC4).

## Goal

An attacker is attempting to exploit AD CS misconfigurations to obtain certificates that can be used for credential theft and privilege escalation.

## Response

Review the AD CS configuration for vulnerable templates and EKU settings.* Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes.

## Variation 1: Certificate template was updated to be vulnerable to AD CS ESC attack

Name: Certificate template was updated to be vulnerable to AD CS ESC attack
Severity: Medium
Description: A certificate template was updated, making it vulnerable to an AD CS ESC attack. This may indicate the potential abuse of AD CS ESC4.

## Variation 2: Certificate template was updated with a misconfiguration configuration

Name: Certificate template was updated with a misconfiguration configuration
Severity: Low
Description: A certificate template was updated with new misconfiguration. This may indicate a potential AD CS ESC4 attack.
