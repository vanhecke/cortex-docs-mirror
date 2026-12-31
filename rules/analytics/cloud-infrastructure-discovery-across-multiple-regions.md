# Cloud infrastructure discovery across multiple regions
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-infrastructure-discovery-across-multiple-regions

## Description

Discovery API calls were executed across multiple AWS regions.

## Attacker's goals

Discover resources across regions to understand the cloud deployment footprint. Target regions or services that may have weaker controls, lower visibility, or misconfiguration for potential exploitation. Build a complete view of infrastructure for lateral movement or privilege escalation.

## Investigative actions

Identify which services and regions were targeted. Analyze the identity performing the discovery. Correlate with other discovery or suspicious activities.

## Variations (fields that differ from the rule above)

### Cloud infrastructure discovery across multiple AWS services within a single region

### Cloud infrastructure discovery across multiple AWS services and regions
Sev: Low
