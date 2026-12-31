# Changes 2026-12-14 (analytics)

23 new detectors, 3 withdrawn: email authentication, ESXi and NGFW coverage all reworked

- **23 detectors added, 3 withdrawn** — by far the largest analytics day since the mirror started reporting.
- The **Email** module gained 9 detectors (QR codes, hidden HTML, disabled senders, DKIM and From/Reply-To mismatches) and 11 existing email detectors had a placeholder MITRE mapping replaced with real Phishing and Exfiltration techniques.
- The whole **ESXi** family was renamed from "virtualization host" to "ESXi host" — 7 rules, so every bookmark and saved filter on those names breaks.
- The two **Analytics Enhanced NGFW** rules were renamed to plain-language titles and raised from Informational to Low/Medium, and two more NGFW detectors joined them.
- Deduplication windows tightened on four email-authentication detectors (1 Day → 1 Hour 30 Minutes) and on IAM enumeration (7 Days → 1 Day).

## Highlights

**The ESXi detector family was renamed off "virtualization host":** Seven rules moved from "… on a virtualization host" to "… on an ESXi host", renaming their variations too; three of them (logging/time, software management, VM or host disruption) were re-emitted whole with a "Virtualization Command Execution" tag and expanded variation sets.
Pages: [analytics/uncommon-command-changed-an-advanced-setting-on-an-esxi-host](../rules/analytics/uncommon-command-changed-an-advanced-setting-on-an-esxi-host.md), [analytics/uncommon-direct-host-configuration-command-executed-on-an-esxi-host](../rules/analytics/uncommon-direct-host-configuration-command-executed-on-an-esxi-host.md), [analytics/uncommon-direct-virtual-machine-control-command-executed-on-an-esxi-host](../rules/analytics/uncommon-direct-virtual-machine-control-command-executed-on-an-esxi-host.md), [analytics/uncommon-software-management-command-executed-on-an-esxi-host](../rules/analytics/uncommon-software-management-command-executed-on-an-esxi-host.md)

**Email detectors lost a placeholder MITRE mapping:** Eleven email rules carried Execution (TA0002) + Credential Access (TA0006) with User Execution (T1204) + Brute Force: Password Cracking (T1110.002); these became Initial Access/Phishing for inbound detectors and Exfiltration (TA0010) for the outbound ones.
Pages: [analytics/first-time-attachment-exchange](../rules/analytics/first-time-attachment-exchange.md), [analytics/sudden-spike-in-outbound-email-volume](../rules/analytics/sudden-spike-in-outbound-email-volume.md), [analytics/outbound-email-contains-file-sharing-service-link-sent-to-external-recipient](../rules/analytics/outbound-email-contains-file-sharing-service-link-sent-to-external-recipient.md)

**NGFW exploit detectors renamed and escalated:** "Analytics enhanced NGFW - Rare External/Internal Firewall Vulnerability Threat Alert" became "NGFW: External Host Attempted to Exploit an Internal Host" and its internal counterpart, moving from Informational to Low with Brute Force and Code Execution variations now at Medium.
Pages: [analytics/ngfw-external-host-attempted-to-exploit-an-internal-host](../rules/analytics/ngfw-external-host-attempted-to-exploit-an-internal-host.md), [analytics/ngfw-internal-host-attempted-to-exploit-another-internal-host](../rules/analytics/ngfw-internal-host-attempted-to-exploit-another-internal-host.md)

**Three detectors were withdrawn, two of them replaced by narrower rules:** "Suspicious DKIM Result" split into "Suspicious DKIM outcome" plus "DKIM results lacking sender correlation", "Uncommon esxcli storage command" became "Uncommon storage command executed on an ESXi host", and "Possible DLL Hijack into a Microsoft process" went with no replacement.
Pages: analytics/possible-dll-hijack-into-a-microsoft-process, analytics/suspicious-dkim-result, analytics/uncommon-esxcli-storage-command

**New RMM-abuse coverage requires different licensing per rule:** "Uncommon remote monitoring and management tool binary written to disk" needs the XDR Agent with eXtended Threat Hunting, while the multi-family variant is built on Palo Alto Networks Platform Alerts.
Pages: [analytics/uncommon-remote-monitoring-and-management-tool-binary-written-to-disk](../rules/analytics/uncommon-remote-monitoring-and-management-tool-binary-written-to-disk.md), [analytics/multiple-uncommon-remote-monitoring-and-management-tool-families-written-to-disk](../rules/analytics/multiple-uncommon-remote-monitoring-and-management-tool-families-written-to-disk.md)

**Two phishing detectors swapped SaaS audit logs for identity-provider logs:** Box Audit Log, DropBox, Google Workspace Audit Logs and Okta Audit Log were replaced by AzureAD, Azure SignIn Log, Idira, Duo, Okta, OneLogin and PingOne — a different ingestion prerequisite, not an addition.
Pages: [analytics/potential-phishing-has-been-detected](../rules/analytics/potential-phishing-has-been-detected.md), analytics/suspicious-theme-and-sentiment-in-email

## Changed pages

- [analytics/credential-file-discovery-from-javascript-scripting-runtime](../rules/analytics/credential-file-discovery-from-javascript-scripting-runtime.md): New High detector, the day's most severe addition: credential file discovery from a JavaScript runtime, needing XTH.
- [analytics/disabled-user-sent-an-email](../rules/analytics/disabled-user-sent-an-email.md): New Email detector: mail sent from an account disabled in the identity provider, pointing at incomplete offboarding or lingering delegate access.
- [analytics/evil-winrm-execution](../rules/analytics/evil-winrm-execution.md): New Medium detector requiring the XDR Agent with eXtended Threat Hunting: Evil-WinRM post-exploitation execution from a remote host.
- [analytics/first-time-seen-process-execution-in-a-privileged-docker-container](../rules/analytics/first-time-seen-process-execution-in-a-privileged-docker-container.md): New Informational detector on the XDR Agent for first-seen process execution inside a privileged Docker container.
- [analytics/from-reply-to-domain-mismatch-redirecting-replies-to-a-disposable-email-domain](../rules/analytics/from-reply-to-domain-mismatch-redirecting-replies-to-a-disposable-email-domain.md): New Email detector, Low: replies redirected to a disposable email domain.
- [analytics/from-reply-to-domain-mismatch-redirecting-replies-to-a-public-email-domain](../rules/analytics/from-reply-to-domain-mismatch-redirecting-replies-to-a-public-email-domain.md): New Email detector, Informational: replies redirected to a public provider such as gmail.com or outlook.com.
- [analytics/hidden-html-elements-detected-in-the-email](../rules/analytics/hidden-html-elements-detected-in-the-email.md): New Email detector, Informational: hidden elements inside the email HTML, mapped to Initial Access and Stealth.
- [analytics/qr-code-detected-in-the-email](../rules/analytics/qr-code-detected-in-the-email.md): New Email detector, Informational, on Microsoft 365 Emails: flags an email containing a QR code.
- [analytics/rapid-creation-of-multiple-cloud-identities](../rules/analytics/rapid-creation-of-multiple-cloud-identities.md): New Cloud detector, Low, on GCP Audit Log: rapid creation of multiple cloud identities.
- [analytics/rapid-creation-of-multiple-credentials-or-access-keys-for-cloud-identities](../rules/analytics/rapid-creation-of-multiple-credentials-or-access-keys-for-cloud-identities.md): New Cloud detector, Low, on GCP Audit Log: rapid creation of credentials or access keys for cloud identities.
- [analytics/regsvr32-may-have-run-uncommon-or-untrusted-code](../rules/analytics/regsvr32-may-have-run-uncommon-or-untrusted-code.md): New Informational detector on the XDR Agent for regsvr32 running uncommon or untrusted code.
- [analytics/suspicious-from-reply-to-domain-mismatch](../rules/analytics/suspicious-from-reply-to-domain-mismatch.md): New Email detector, Low: Reply-To domain does not align with From and that pairing has been seen for fewer than 3 days.
- [analytics/uncommon-account-or-permission-command-executed-on-an-esxi-host](../rules/analytics/uncommon-account-or-permission-command-executed-on-an-esxi-host.md): New ESXi detector on VMware virtualization server syslogs for uncommon account or permission commands.
- [analytics/uncommon-driver-loaded](../rules/analytics/uncommon-driver-loaded.md): "Known malicious driver loaded" dropped from High to Medium, and a new Low variation covers drivers loaded with test signing mode enabled.
- [analytics/unusual-cross-projects-activity](../rules/analytics/unusual-cross-projects-activity.md): Kubernetes Audit Logs added alongside GCP Audit Log as required data.
