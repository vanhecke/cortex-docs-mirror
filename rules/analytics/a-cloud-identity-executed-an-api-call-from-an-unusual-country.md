# A cloud identity executed an API call from an unusual country
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API, OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-identity-executed-an-api-call-from-an-unusual-country

## Description

A cloud identity that normally connects from a limited set of countries connected from a new country for the first time.

## Attacker's goals

Access sensitive resources and gain high privileges.

## Investigative actions

Check if the identity routed their traffic via a VPN or shared their credentials with a remote employee.

## Variations (fields that differ from the rule above)

### A suspicious cloud identity executed an API call from an unusual country
Sev: Medium

### A Kubernetes identity executed an API call from a country that was not seen in the organization
Sev: Medium

**Description:**
A Kubernetes identity that normally connects from a limited set of countries connected from a new country for the first time.

### A cloud identity executed an API call from a country that was not seen in the organization
Sev: Medium

### A cloud identity executed an API call from an unusual country

### A Kubernetes API call was executed from an unusual country
Sev: Low

**Description:**
A Kubernetes identity that normally connects from a limited set of countries connected from a new country for the first time.

### A cloud API call was executed from an unusual country
Sev: Low

### A cloud identity executed an API call from an unusual country using a compromised AWS access key
Sev: High
