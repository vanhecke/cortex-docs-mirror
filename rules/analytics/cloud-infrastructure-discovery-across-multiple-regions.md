# Cloud infrastructure discovery across multiple regions

ID: analytics/cloud-infrastructure-discovery-across-multiple-regions
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

Discovery API calls were executed across multiple AWS regions.

## Goal

Discover resources across regions to understand the cloud deployment footprint. Target regions or services that may have weaker controls, lower visibility, or misconfiguration for potential exploitation. Build a complete view of infrastructure for lateral movement or privilege escalation.

## Response

Identify which services and regions were targeted. Analyze the identity performing the discovery. Correlate with other discovery or suspicious activities.

## Variation 1: Cloud infrastructure discovery across multiple AWS services within a single region

Name: Cloud infrastructure discovery across multiple AWS services within a single region

## Variation 2: Cloud infrastructure discovery across multiple AWS services and regions

Name: Cloud infrastructure discovery across multiple AWS services and regions
Severity: Low
