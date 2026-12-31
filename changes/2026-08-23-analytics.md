# Changes 2026-08-23 (analytics)

Four universal authentication detectors added; 124 identity detectors gain the SaaS Threat Detection module

- Four new **Identity Analytics** detectors cover a newly named event class, *universal authentication*: brute force, password spray, inactive-user authentication, and successful sign-in with suspicious features.
- **124 detectors were reassigned**, adding `SaaS Threat Detection` alongside `Identity Threat Module` — 103 identity detectors and 21 that also carry `Email`.
- 36 cloud detectors gained a `detector_tags` grouping for the first time: Cloud Log Tampering Analytics, OCI Analytics, and SSM Remote Management Analytics.
- One rule was renamed, one variation was withdrawn, and two deduplication periods were retuned. Nothing else changed.

## Highlights

**Universal authentication arrives as its own detection surface:** Four rules, all Identity Analytics with a 14-day activation period, hunt brute force and password spray over a 1-hour test period plus two single-event detections for inactive users and suspicious sign-in features.
Pages: analytics/possible-brute-force-in-universal-authentication, analytics/possible-password-spray-in-universal-authentication, analytics/an-inactive-user-attempted-to-authenticate, analytics/successful-universal-authentication-with-suspicious-features

**124 detectors now name SaaS Threat Detection as a detection module:** Every one of them kept Identity Threat Module and added SaaS Threat Detection next to it, so this widens which module each detector is listed under rather than moving any of them.
Pages: [analytics/a-google-workspace-user-was-added-to-a-group](../rules/analytics/a-google-workspace-user-was-added-to-a-group.md), [analytics/okta-api-token-created](../rules/analytics/okta-api-token-created.md), [analytics/exchange-audit-log-disabled](../rules/analytics/exchange-audit-log-disabled.md)

**The Email module set was extended the same way:** 21 Exchange, DLP and mail-flow detectors went from `Identity Threat Module, Email` to `Identity Threat Module, SaaS Threat Detection, Email`.
Pages: [analytics/exchange-inbox-forwarding-rule-configured](../rules/analytics/exchange-inbox-forwarding-rule-configured.md), [analytics/dlp-sensitive-data-exposed-to-external-users](../rules/analytics/dlp-sensitive-data-exposed-to-external-users.md)

**Three new detector tag groupings appear across cloud detectors:** 19 detectors were tagged Cloud Log Tampering Analytics, 11 OCI Analytics, and 6 SSM Remote Management Analytics, in each case added to a previously empty or existing tag list.
Pages: [analytics/aws-cloudtrail-has-been-stopped](../rules/analytics/aws-cloudtrail-has-been-stopped.md), [analytics/compute-activity-in-dormant-cloud-region](../rules/analytics/compute-activity-in-dormant-cloud-region.md), [analytics/aws-ssm-parameters-discovery](../rules/analytics/aws-ssm-parameters-discovery.md)

**The rare internal firewall vulnerability rule was renamed to name NGFW explicitly:** "Analytics enhanced - Rare Internal Firewall Vulnerability Threat Alert" became "Analytics enhanced NGFW Threat Alert - …", changing the file path as well as the rule and variation names.
Pages: analytics/analytics-enhanced-ngfw-threat-alert-rare-internal-firewall-vulnerability-threat-alert

**AWS SSM parameters retrieval lost a variation and deduplicates far more often:** The Informational "Unusual AWS SSM parameters retrieval" variation was removed outright and does not reappear elsewhere, while the deduplication period dropped from 5 Days to 1 Day.
Pages: [analytics/aws-ssm-parameters-retrieval](../rules/analytics/aws-ssm-parameters-retrieval.md)

## Changed pages

- analytics/an-inactive-user-attempted-to-authenticate: New Identity Analytics detector for a user with no activity against the target in 30 days authenticating, raised to Low when the source IP is risky.
- analytics/analytics-enhanced-ngfw-threat-alert-rare-internal-firewall-vulnerability-threat-alert: Renamed from analytics-enhanced-rare-internal-firewall-vulnerability-threat-alert; the rule, its variation and its description now say NGFW Threat Alert explicitly.
- [analytics/aws-ssm-parameters-retrieval](../rules/analytics/aws-ssm-parameters-retrieval.md): Dropped the "Unusual AWS SSM parameters retrieval" variation, cut deduplication from 5 Days to 1 Day, and picked up the SSM Remote Management Analytics tag.
- analytics/possible-brute-force-in-universal-authentication: New Identity Analytics detector for an abnormal volume of universal authentication attempts in an hour, with honey-user and baseline-deviation variations up to Medium.
- analytics/possible-password-spray-in-universal-authentication: New Identity Analytics detector for password spraying via universal authentication, with variations for honey users and for a spray followed by a successful authentication.
- analytics/successful-universal-authentication-with-suspicious-features: New Identity Analytics detector for successful universal authentication flagged on anomalous features: TOR exit node, suspicious tunnel operator, unseen ASN, or new country.
- [analytics/unrecognized-internal-address-aad-mismatch](../rules/analytics/unrecognized-internal-address-aad-mismatch.md): Deduplication period narrowed from 1 Day to 1 Hour 30 Minutes; no other field changed.
