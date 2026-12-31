# Suspicious activity indicating a potential abuse of a cloud-native email service
Sev: Low
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-activity-indicating-a-potential-abuse-of-a-cloud-native-email-service

## Description

A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam.

## Attacker's goals

Adversaries may use cloud-based email services to send phishing or spread malware, abusing legitimate email domains.

## Investigative actions

Check if the identity intended to preform these actions or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variations (fields that differ from the rule above)

### Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery, weaponization, and impact
Sev: High

**Description:**
A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam. The behavior that was observed included discovery operations, attack preparation and actual email sending. These activities might indicate an intent to abuse the email service to send phishing or spam.

### Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery and weaponization
Sev: Medium

**Description:**
A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam. The behavior that was observed included discovery operations and attack weaponization. These activities might indicate an intent to abuse the email service to send phishing or spam.
