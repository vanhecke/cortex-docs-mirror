# Suspicious activity indicating a potential abuse of a cloud-native email service

ID: analytics/suspicious-activity-indicating-a-potential-abuse-of-a-cloud-native-email-service
Severity: Low
Type: analytics
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud

A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam.

## Goal

Adversaries may use cloud-based email services to send phishing or spread malware, abusing legitimate email domains.

## Response

Check if the identity intended to preform these actions or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variation 1: Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery, weaponization, and impact

Name: Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery, weaponization, and impact
Severity: High
Description: A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam. The behavior that was observed included discovery operations, attack preparation and actual email sending. These activities might indicate an intent to abuse the email service to send phishing or spam.

## Variation 2: Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery and weaponization

Name: Suspicious activity indicating a potential abuse of a cloud-native email service involving discovery and weaponization
Severity: Medium
Description: A cloud identity performed a sequence of activities which might indicate an intent to abuse the email service to send phishing or spam. The behavior that was observed included discovery operations and attack weaponization. These activities might indicate an intent to abuse the email service to send phishing or spam.
