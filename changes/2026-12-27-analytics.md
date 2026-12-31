# Changes 2026-12-27 (analytics)

53 new SaaS detectors for Slack, Salesforce and SaaS sign-in; a new Non-Human Identity Analytics tag on 71 rules

- **53 new detectors**, almost all SaaS: 12 tagged Slack, 10 Salesforce, and ~20 generic SaaS authentication rules (password spray, impossible travel, abnormal user agent/OS, Tor and tunnel-operator sign-ins).
- **Salesforce**, **Slack Audit Log** and **OpenAI Audit** appear as required data sources for the first time, across 28, 30 and 18 detectors.
- A new **Non-Human Identity Analytics** detector tag was applied to 71 existing service-account, machine-account, service-principal and managed-identity rules.
- 52 existing endpoint detectors gained a **"by an AI agent"** variation, and `Multiple alerts of different MITRE tactics were seen` gained three variations, one keying on agentic offensive-framework markers.
- Five rules renamed and two retitled; one detector withdrawn.

## Highlights

**53 new detectors, overwhelmingly SaaS:** 11 Slack rules (DLP rule changes, MFA disablement, a private channel going public, Slack Connect invites, app installs), 10 Salesforce rules (Bulk API export, report and list-view exfiltration, mass deletion, privileged permission sets) and roughly 20 provider-agnostic SaaS authentication rules.
Pages: [analytics/saas-password-spray](../rules/analytics/saas-password-spray.md), [analytics/suspicious-data-export-via-bulk-api-in-salesforce](../rules/analytics/suspicious-data-export-via-bulk-api-in-salesforce.md), [analytics/slack-dlp-rule-was-deactivated](../rules/analytics/slack-dlp-rule-was-deactivated.md)

**New Non-Human Identity Analytics tag on 71 existing detectors:** The tag did not exist before this export and now covers the AWS/Azure/GCP service-account, Kubernetes service-account, Azure service-principal, managed-identity, OAuth-app and machine-account detectors as one group.
Pages: [analytics/remote-usage-of-an-azure-managed-identity-token](../rules/analytics/remote-usage-of-an-azure-managed-identity-token.md), [analytics/sso-authentication-by-a-service-account](../rules/analytics/sso-authentication-by-a-service-account.md), [analytics/gcp-service-account-key-creation](../rules/analytics/gcp-service-account-key-creation.md)

**Salesforce, Slack Audit Log and OpenAI Audit are new required data sources:** None of the three appeared anywhere in the analytics reference before this export; OpenAI Audit is listed alongside Okta, Duo, PingOne and the Azure sign-in logs on the generic SaaS authentication rules.
Pages: [analytics/a-successful-saas-sign-in-from-tor](../rules/analytics/a-successful-saas-sign-in-from-tor.md), [analytics/massive-files-download-in-slack](../rules/analytics/massive-files-download-in-slack.md)

**52 endpoint detectors gained a "by an AI agent" variation:** PowerShell, certutil, LOLBin, AppleScript, credential-dumping and browser-credential-access rules each gained one variation whose name ends "by an AI agent", at the same severity as the parent detector.
Pages: [analytics/suspicious-powershell-command-line](../rules/analytics/suspicious-powershell-command-line.md), [analytics/mimikatz-command-line-arguments](../rules/analytics/mimikatz-command-line-arguments.md), [analytics/unsigned-dll-side-loading](../rules/analytics/unsigned-dll-side-loading.md)

**Five renames and two retitles break existing links:** Two email rules and `Possible phishing attack via Microsoft Teams` were re-scoped as "AI-powered detection of…" and "external"; `Azure virtual machine commands execution` became `Remote command execution on an Azure virtual machine with SYSTEM privileges`.
Pages: [analytics/ai-powered-detection-of-an-external-email-impersonating-internal-personnel](../rules/analytics/ai-powered-detection-of-an-external-email-impersonating-internal-personnel.md), [analytics/remote-command-execution-on-an-azure-virtual-machine-with-system-privileges](../rules/analytics/remote-command-execution-on-an-azure-virtual-machine-with-system-privileges.md), [analytics/possible-external-phishing-attack-via-microsoft-teams](../rules/analytics/possible-external-phishing-attack-via-microsoft-teams.md)

**One detector withdrawn, and four RMM rules regrouped:** `Uncommon remote monitoring and management tool` was removed, while the four surviving RMM detectors gained a new EDR RMM Analytics tag.
Pages: analytics/uncommon-remote-monitoring-and-management-tool, [analytics/uncommon-rmm-process-execution](../rules/analytics/uncommon-rmm-process-execution.md)

## Changed pages

- [analytics/a-tcp-stream-was-created-directly-in-a-shell](../rules/analytics/a-tcp-stream-was-created-directly-in-a-shell.md): Technique narrowed to Unix Shell (T1059.004), tagged Shell Analytics, and given a security-testing-tool variation at High severity.
- [analytics/ai-powered-detection-of-a-suspicious-theme-and-sentiment-in-an-email](../rules/analytics/ai-powered-detection-of-a-suspicious-theme-and-sentiment-in-an-email.md): Retitled from `Suspicious theme and sentiment in email`; required data narrowed from nine identity and mail sources to Microsoft 365 Emails alone.
- [analytics/entra-id-cross-tenant-external-access-setting-modification](../rules/analytics/entra-id-cross-tenant-external-access-setting-modification.md): New: changes to Entra ID cross-tenant external access settings.
- [analytics/impossible-traveler-saas-authentication](../rules/analytics/impossible-traveler-saas-authentication.md): New: impossible travel across SaaS sign-ins, alongside a softer `Possible impossible travel pattern` variant.
- [analytics/ip-rotation-pattern-in-password-spray-on-a-saas-application](../rules/analytics/ip-rotation-pattern-in-password-spray-on-a-saas-application.md): New: password spray where the source IP rotates, separating it from the plain spray and brute-force rules.
- [analytics/massive-data-deletion-in-salesforce](../rules/analytics/massive-data-deletion-in-salesforce.md): New: bulk record deletion in Salesforce, tagged Data Detection & Response.
- [analytics/mfa-requirement-in-slack-was-disabled](../rules/analytics/mfa-requirement-in-slack-was-disabled.md): New: the Slack workspace MFA requirement being disabled.
- [analytics/multiple-alerts-of-different-mitre-tactics-were-seen](../rules/analytics/multiple-alerts-of-different-mitre-tactics-were-seen.md): Gained three variations, the highest-severity one requiring server causality plus command lines showing agentic offensive-framework markers.
- [analytics/potential-adversary-in-the-middle-aitm-phishing](../rules/analytics/potential-adversary-in-the-middle-aitm-phishing.md): New: correlates an endpoint browser connection with an IdP authentication from the same IP shortly after, indicating an AiTM reverse proxy. Needs only the XDR Agent.
- [analytics/saas-password-spray](../rules/analytics/saas-password-spray.md): New: password spray against a SaaS application, with the heaviest variation set of any rule added today.
- [analytics/slack-dlp-rule-was-deactivated](../rules/analytics/slack-dlp-rule-was-deactivated.md): New: a Slack DLP rule turned off, mapped to Defense Impairment (TA0112). A companion rule fires when a DLP rule action is applied.
- [analytics/suspicious-data-access-by-application-in-salesforce](../rules/analytics/suspicious-data-access-by-application-in-salesforce.md): New: application-driven data access in Salesforce, with a variation naming Agentforce specifically.
- [analytics/suspicious-data-exfiltration-via-reports-in-salesforce](../rules/analytics/suspicious-data-exfiltration-via-reports-in-salesforce.md): New: exfiltration through Salesforce reports; a sibling rule covers list views.
- [analytics/suspicious-data-export-via-bulk-api-in-salesforce](../rules/analytics/suspicious-data-export-via-bulk-api-in-salesforce.md): New: Salesforce Bulk API export, with high-volume and risky-characteristics variations.
- [analytics/suspicious-platform-credential-registered-in-entra](../rules/analytics/suspicious-platform-credential-registered-in-entra.md): New: platform credential registration in Entra, with variations for an unknown authenticator type and a risky source IP.

(The source list was truncated.)
