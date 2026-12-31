# Changes 2026-08-10 (analytics)

Run-together required_data entries split into separate sources on 18 rules

- 18 analytics rules were modified; **nothing was added or withdrawn**.
- Every edit is inside `required_data`: sources that had been stored as one run-together string are now separate list items.
- Four identity and cloud rules went from two merged strings to eight named sources each.
- No severity, test period, description or investigative action changed on any rule.

## Highlights

**Eight identity and cloud sources unmerged across four rules:** Azure Privilege Escalation Using an Application, Possible Insider Threat Activity, Possible phishing attack via Microsoft Teams and Potential extraction of NAA Account Credentials each replaced two merged strings with AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Palo Alto Networks Global Protect, Third-Party VPNs and both XDR Agent tiers.
Pages: [analytics/azure-privilege-escalation-using-an-application](../rules/analytics/azure-privilege-escalation-using-an-application.md), [analytics/possible-insider-threat-activity](../rules/analytics/possible-insider-threat-activity.md), analytics/possible-phishing-attack-via-microsoft-teams, [analytics/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager](../rules/analytics/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager.md)

**The split reveals a duplicated source on two firewall rules:** A user accessed multiple time-consuming websites and Increase in Job-Related Site Visits now list Palo Alto Networks Firewall EAL Logs twice, a repeat the merged string had concealed.
Pages: [analytics/a-user-accessed-multiple-time-consuming-websites](../rules/analytics/a-user-accessed-multiple-time-consuming-websites.md), [analytics/increase-in-job-related-site-visits](../rules/analytics/increase-in-job-related-site-visits.md)

**XDR Agent and XDR Agent with XTH are now distinct requirements:** Four rules carried "XDR AgentXDR Agent with eXtended Threat Hunting (XTH)" as a single value and now name the base agent and the XTH agent separately.
Pages: [analytics/a-compromised-process-accessed-a-rare-cloud-resource](../rules/analytics/a-compromised-process-accessed-a-rare-cloud-resource.md), [analytics/a-compromised-process-accessed-a-rare-external-host](../rules/analytics/a-compromised-process-accessed-a-rare-external-host.md), [analytics/possible-as-rep-roasting-attack](../rules/analytics/possible-as-rep-roasting-attack.md), [analytics/possible-kerberoasting-attack](../rules/analytics/possible-kerberoasting-attack.md)

**No detection parameter moved:** All 18 changed files are modifications confined to required_data; severity, test period, name, description and investigative actions are untouched.

## Changed pages

- [analytics/a-user-accessed-multiple-time-consuming-websites](../rules/analytics/a-user-accessed-multiple-time-consuming-websites.md): Now lists Palo Alto Networks Firewall EAL Logs twice; the duplicate sat inside the previously merged threat-logs string.
- [analytics/azure-privilege-escalation-using-an-application](../rules/analytics/azure-privilege-escalation-using-an-application.md): Two merged required_data strings became eight entries, from AzureAD Audit Log through XDR Agent with eXtended Threat Hunting (XTH).
- [analytics/cloud-imds-access-followed-by-remote-token-usage](../rules/analytics/cloud-imds-access-followed-by-remote-token-usage.md): "AWS Audit LogXDR Agent" separated into AWS Audit Log and XDR Agent.
- [analytics/increase-in-job-related-site-visits](../rules/analytics/increase-in-job-related-site-visits.md): The same duplicated Palo Alto Networks Firewall EAL Logs entry surfaces once the merged string is split.
- [analytics/invalid-saml-detected](../rules/analytics/invalid-saml-detected.md): "AzureADOkta" separated into AzureAD and Okta.
- [analytics/multiple-uncommon-ssh-servers-with-the-same-server-host-key](../rules/analytics/multiple-uncommon-ssh-servers-with-the-same-server-host-key.md): "Palo Alto Networks Firewall EAL LogsXDR Agent" separated into two sources.
- [analytics/okta-fastpass-reported-phishing-attack-suspected](../rules/analytics/okta-fastpass-reported-phishing-attack-suspected.md): "XDR AgentPalo Alto Networks Firewall threat Logs" separated into two sources.
- [analytics/possible-insider-threat-activity](../rules/analytics/possible-insider-threat-activity.md): Same eight-source split: AzureAD Audit Log, Microsoft Graph Logs, Office 365 Audit, Okta, Global Protect, Third-Party VPNs and both XDR Agent tiers.
- analytics/possible-phishing-attack-via-microsoft-teams: Same eight-source split, so its Microsoft Graph Logs and Office 365 Audit requirements now stand on their own.
- [analytics/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager](../rules/analytics/potential-extraction-of-naa-account-credentials-in-microsoft-configuration-manager.md): Same eight-source split across the identity, VPN and XDR Agent requirements.
- [analytics/recurring-access-to-rare-domain](../rules/analytics/recurring-access-to-rare-domain.md): "Palo Alto Networks Firewall threat LogsXDR Agent" separated, leaving Third-Party Firewalls as before.
- [analytics/sso-with-abnormal-operating-system](../rules/analytics/sso-with-abnormal-operating-system.md): "OktaOneLogin" separated into Okta and OneLogin.
