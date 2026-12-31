# Okta FastPass reported phishing attack suspected
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Phishing (T1566)
ReqData: Okta Audit Log
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-fastpass-reported-phishing-attack-suspected

## Description

Okta FastPass authentication reported a phishing attack suspected.

## Attacker's goals

An attacker might attempt to compromise Okta accounts to gain initial access to the organization, sensitive assets or data.

## Investigative actions

Examine Okta alerts and search for signs of compromise to evaluate the potential risk. Examine email logs and headers to understand how the phishing email bypassed email security filters. Review the details of the phishing attempt, including the source email address, sender domain, and the content of the phishing message if available. Review recent login attempts, session details, and activity logs in OKTA for anomalies. Use threat intelligence feeds to identify if similar phishing tactics are part of a larger campaign. Examine historical access logs to see if there have been other attempts from the same IP or country and evaluate the potential threat level.

## Variations (fields that differ from the rule above)

### Okta FastPass reported phishing attack suspected from a suspicious IP
Sev: Medium
