# New Exchange DKIM signing configuration created

ID: analytics/new-exchange-dkim-signing-configuration-created
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Phishing (T1566)
Tactics: Defense Impairment (TA0112), Initial Access (TA0001)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user created a new DomainKeys Identified Mail (DKIM) signing configuration. While this can occur during routine key generation for existing domains, threat actors abuse this operation to set up email authentication for a newly added, unauthorized domain. By configuring DKIM for a rogue or lookalike domain, attackers weaponize the compromised tenant's infrastructure to send highly credible phishing emails that bypass security filters.

## Goal

An adversary is establishing infrastructure by configuring email authentication for a controlled domain within a compromised tenant. This allows the adversary to leverage the organization's trusted reputation to send authenticated phishing emails that bypass standard security controls.

## Response

Verify if the target domain is a legitimate corporate domain or an unauthorized rogue/lookalike domain. Check audit logs for recent New-AcceptedDomain operations to determine when and by whom this domain was added to the tenant. Follow further actions performed by the acting identity, looking for malicious mail flow rules, new connectors, or unexpected admin role assignments. Search message trace logs for outbound emails originating from the newly configured domain to identify active phishing campaigns.

## Variation 1: New Exchange DKIM signing configuration created for a suspicious domain

Name: New Exchange DKIM signing configuration created for a suspicious domain
Severity: Medium
