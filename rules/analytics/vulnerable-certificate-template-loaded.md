# Vulnerable certificate template loaded

ID: analytics/vulnerable-certificate-template-loaded
Severity: Informational
Type: analytics_bioc
MITRE: Steal or Forge Authentication Certificates (T1649)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Active Directory Certificate Services Analytics

A possible misconfigured certificate template was loaded by Certificate Services. This may indicate potential certificate template abuse.

## Goal

An attacker is attempting to exploit AD CS misconfigurations to obtain certificates that can be used for credential theft and privilege escalation.

## Response

Review the AD CS configuration for vulnerable templates and EKU settings. Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes. Look for signs of certificate template enumeration via LDAP. Inspect certificates issued to privileged accounts. Check for abnormal PKINIT authentication or elevated Kerberos tickets.

## Variation 1: First detection of AD CS ESC vulnerability in certificate template

Name: First detection of AD CS ESC vulnerability in certificate template
Severity: Medium
Description: A misconfigured certificate template vulnerable to an AD CS ESC attack was loaded by Certificate Services for the first time. This may indicate potential certificate template abuse.

## Variation 2: Certificate template vulnerable to AD CS ESC attack

Name: Certificate template vulnerable to AD CS ESC attack
Severity: Low
Description: A misconfigured certificate template vulnerable to an AD CS ESC attack was loaded by Certificate Services. This may indicate potential certificate template abuse.
