# Changes 2026-10-17 (analytics)

Nine detectors added — email resend abuse, Kubernetes credential theft, SSO tunnel operators; PAM goes High

- **Nine new detectors** take the reference from 1,330 to 1,339: three on email resend abuse, two on Kubernetes, two on SSO through suspicious tunnel operators, plus a VMware hypervisor and a PowerShell rule.
- **Thirteen Google Workspace detectors now also list the Email module** alongside Identity Threat Module and SaaS Threat Detection — a licensing change, with no edit to the detection itself.
- **Modification of PAM jumps from Informational to High**, picking up four analytics tags and far more specific investigative actions.
- Nine new variations land across three endpoint detectors — uncommon driver loaded, rare scheduled task created, rare unsigned process execution by scheduled task — and one existing variation drops from Medium to Low.
- One rename: the S3 block-public-access detector now covers the setting being **deleted** as well as turned off.

## Highlights

**Modification of PAM is now a High-severity detector:** Severity moves from Informational to High on both the base rule and its Kubernetes-pod variation, and detector_tags gains Persistence, Evasion, Credentials Grabbing and Authentication Process Modification Analytics.
Pages: [analytics/modification-of-pam](../rules/analytics/modification-of-pam.md)

**Thirteen Google Workspace detectors gained the Email module:** Every Google Workspace rule touched today changed detection_modules from "Identity Threat Module, SaaS Threat Detection" to add "Email", which widens the licence set these detectors are sold under.
Pages: [analytics/a-mail-forwarding-rule-was-configured-in-google-workspace](../rules/analytics/a-mail-forwarding-rule-was-configured-in-google-workspace.md), [analytics/gmail-routing-settings-changed](../rules/analytics/gmail-routing-settings-changed.md), [analytics/mfa-was-disabled-for-a-google-workspace-user](../rules/analytics/mfa-was-disabled-for-a-google-workspace-user.md)

**Three new Email-module detectors target resend and redirect abuse:** First-seen Resent-From addresses, high-volume resends relayed through one free-provider account, and unusual app.n8n.cloud workflow URLs all arrive on Microsoft 365 Emails.
Pages: [analytics/first-seen-resent-from-address-in-the-organization](../rules/analytics/first-seen-resent-from-address-in-the-organization.md), [analytics/high-volume-resent-emails-from-various-sources](../rules/analytics/high-volume-resent-emails-from-various-sources.md), [analytics/unusual-app-n8n-cloud-url-s-in-email](../rules/analytics/unusual-app-n8n-cloud-url-s-in-email.md)

**Kubernetes gains a detector on the agent and one on the audit log:** Pod token harvesting through the host filesystem needs XDR Agent with eXtended Threat Hunting, while RBAC enumeration is a Cloud-module rule reading Kubernetes audit logs.
Pages: [analytics/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod](../rules/analytics/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod.md), [analytics/kubernetes-rbac-enumeration](../rules/analytics/kubernetes-rbac-enumeration.md)

**SSO from suspicious tunnel operators is detected across eight identity providers:** Both new Identity Threat Module rules list AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin and PingOne as required data.
Pages: [analytics/successful-sso-authentication-from-a-suspicious-tunnel-operator](../rules/analytics/successful-sso-authentication-from-a-suspicious-tunnel-operator.md), [analytics/a-user-authenticated-successfully-via-sso-from-a-suspicious-tunnel-operator](../rules/analytics/a-user-authenticated-successfully-via-sso-from-a-suspicious-tunnel-operator.md)

**A VMware hypervisor detector brings a new required data source:** Uncommon command executed on a virtualization host is the only rule requiring "VMware virtualization servers syslogs", and hunts Hypervisor CLI (T1059.012).
Pages: [analytics/uncommon-command-executed-on-a-virtualization-host](../rules/analytics/uncommon-command-executed-on-a-virtualization-host.md)

## Changed pages

- [analytics/64-bit-powershell-spawning-an-uncommon-32-bit-powershell](../rules/analytics/64-bit-powershell-spawning-an-uncommon-32-bit-powershell.md): New Low detector for 64-bit PowerShell spawning an uncommon 32-bit PowerShell, on XDR Agent process data.
- [analytics/a-user-authenticated-successfully-via-sso-from-a-suspicious-tunnel-operator](../rules/analytics/a-user-authenticated-successfully-via-sso-from-a-suspicious-tunnel-operator.md): Companion detector for a successful SSO sign-in from a suspicious tunnel operator, with a Low variation for the user's first such sign-in.
- [analytics/bucket-s-block-public-access-setting-disabled-or-deleted](../rules/analytics/bucket-s-block-public-access-setting-disabled-or-deleted.md): Renamed from "turned off" to "disabled or deleted": the rule now also fires when the block-public-access setting is deleted outright.
- [analytics/first-seen-resent-from-address-in-the-organization](../rules/analytics/first-seen-resent-from-address-in-the-organization.md): New Email-module detector on Microsoft 365 for a Resent-From address unseen in 30 days, with variations for public providers, internal addresses and distribution lists.
- [analytics/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod](../rules/analytics/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod.md): New Medium detector, High via an interactive shell, for a pod reading other pods' service account tokens through the host filesystem. Needs XDR Agent with XTH.
- [analytics/high-volume-resent-emails-from-various-sources](../rules/analytics/high-volume-resent-emails-from-various-sources.md): New Email-module detector: one free-provider Resent-From address relaying inbound mail across many different From domains, a resend/redirect phishing pattern.
- [analytics/kubernetes-rbac-enumeration](../rules/analytics/kubernetes-rbac-enumeration.md): New Cloud-module detector on Kubernetes audit logs for a first-time read of RBAC objects; Medium when the unfamiliar client goes on to modify RBAC.
- [analytics/modification-of-pam](../rules/analytics/modification-of-pam.md): Severity rises from Informational to High, on the base rule and its Kubernetes-pod variation, and four analytics tags are added.
- [analytics/quarantined-email-released-to-recipients](../rules/analytics/quarantined-email-released-to-recipients.md): detector_tags goes from empty to "Released From Quarantine"; the detection itself is unchanged.
- [analytics/rare-scheduled-task-created](../rules/analytics/rare-scheduled-task-created.md): Gains a Low variation for a rare masquerading scheduled task created with a masquerading path and command line.
- [analytics/rare-unsigned-process-execution-by-scheduled-task](../rules/analytics/rare-unsigned-process-execution-by-scheduled-task.md): Gains three Low variations — rare untrusted signature, execution from a suspicious folder, high entropy — while the high-integrity-level variation drops from Medium to Low.
- [analytics/successful-sso-authentication-from-a-suspicious-tunnel-operator](../rules/analytics/successful-sso-authentication-from-a-suspicious-tunnel-operator.md): New Identity Threat Module detector for a successful SSO authentication through a tunnel operator with suspicious characteristics.
- [analytics/uncommon-command-executed-on-a-virtualization-host](../rules/analytics/uncommon-command-executed-on-a-virtualization-host.md): New detector hunting Hypervisor CLI (T1059.012) on VMware virtualization host syslogs — the only rule requiring that data source.
- [analytics/uncommon-driver-loaded](../rules/analytics/uncommon-driver-loaded.md): Gains four variations: known malicious driver, known vulnerable driver, and unsigned driver from a non-standard path are High; uncommon driver from a non-standard path is Medium.
- [analytics/unusual-app-n8n-cloud-url-s-in-email](../rules/analytics/unusual-app-n8n-cloud-url-s-in-email.md): New Email-module detector for unusual app.n8n.cloud workflow URLs in inbound mail, scoped both per mailbox owner and per organization.
