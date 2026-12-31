# Vulnerable certificate template loaded
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal or Forge Authentication Certificates (T1649)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
Tags: Active Directory Certificate Services Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vulnerable-certificate-template-loaded

## Description

A possible misconfigured certificate template was loaded by Certificate Services. This may indicate potential certificate template abuse.

## Attacker's goals

An attacker is attempting to exploit AD CS misconfigurations to obtain certificates that can be used for credential theft and privilege escalation.

## Investigative actions

Review the AD CS configuration for vulnerable templates and EKU settings. Review AD CS logs to identify any unauthorized certificate issuances, modifications, or template changes. Look for signs of certificate template enumeration via LDAP. Inspect certificates issued to privileged accounts. Check for abnormal PKINIT authentication or elevated Kerberos tickets.

## Variations (fields that differ from the rule above)

### First detection of AD CS ESC vulnerability in certificate template
Sev: Medium

**Description:**
A misconfigured certificate template vulnerable to an AD CS ESC attack was loaded by Certificate Services for the first time. This may indicate potential certificate template abuse.

### Certificate template vulnerable to AD CS ESC attack
Sev: Low

**Description:**
A misconfigured certificate template vulnerable to an AD CS ESC attack was loaded by Certificate Services. This may indicate potential certificate template abuse.
