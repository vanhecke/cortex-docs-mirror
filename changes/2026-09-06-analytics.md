# Changes 2026-09-06 (analytics)

Defense Evasion becomes Stealth across 271 rules; 12 new detectors, including Git token theft by a JS runtime

- An ATT&CK re-map touched almost every rule: **Defense Evasion (TA0005)** is now **Stealth**, a new **Defense Impairment (TA0112)** tactic appears, and the **Impair Defenses (T1562)** subtree splits into **Disable or Modify Tools (T1685)**, **Disable or Modify System Firewall (T1686)** and **Downgrade Attack (T1689)**.
- **12 detectors were added**: three AWS, three Exchange mailbox-access, two macOS AppleScript, plus Git token theft, early-startup persistence, an uncommon-command detector and one re-published rule.
- One rule changed path: `uncommon-user-management-via-net-exe` was deleted and re-published as `uncommon-user-management-via-net-command`, gaining five variations.
- Variations arrived where there were none — the AI causality-combination rule went from an empty list to 46 entries.
- Of the 288 modified rules, 271 changed nothing but their tactic and technique labels.

## Highlights

**Defense Evasion (TA0005) is renamed Stealth, and a Defense Impairment (TA0112) tactic is added:** 271 modified rules lost the Defense Evasion label and 89 also moved off an Impair Defenses (T1562) technique, so most of this day's 302-file diff is relabelling rather than detection logic.
Pages: [analytics/iptables-configuration-command-was-executed](../rules/analytics/iptables-configuration-command-was-executed.md), [analytics/data-sharing-between-gcp-and-google-workspace-was-disabled](../rules/analytics/data-sharing-between-gcp-and-google-workspace-was-disabled.md)

**A new detector names the Mini Shai Hulud campaign:** "JS runtime attempted to read Git authentication tokens" flags a .js file running `gh auth token`, with a High-severity variation when the runtime itself is uncommon.
Pages: [analytics/js-runtime-attempted-to-read-git-authentication-tokens](../rules/analytics/js-runtime-attempted-to-read-git-authentication-tokens.md)

**Uncommon user management via net.exe was withdrawn and re-published as net command:** The only deletion of the day: the rule moved to a new path, dropped ".exe" from its name and description, and gained five variations covering renamed LOLBINs, web server processes, untrusted CGO and RMM tools.
Pages: analytics/uncommon-user-management-via-net-exe, [analytics/uncommon-user-management-via-net-command](../rules/analytics/uncommon-user-management-via-net-command.md)

**Three new Exchange mailbox-access detectors ship under the Identity Threat Module:** They cover one caller IP reading a single mailbox repeatedly, one IP reaching many users' mail, and one user's mailbox accessed from rotating IPs inside a single /16 subnet.
Pages: [analytics/multiple-mail-items-were-accessed-in-a-short-period-of-time](../rules/analytics/multiple-mail-items-were-accessed-in-a-short-period-of-time.md), [analytics/single-ip-accessed-mail-items-of-multiple-users](../rules/analytics/single-ip-accessed-mail-items-of-multiple-users.md), [analytics/user-mail-items-accessed-from-multiple-ips-in-the-same-subnet](../rules/analytics/user-mail-items-accessed-from-multiple-ips-in-the-same-subnet.md)

**Three new AWS detectors cover log tampering and data destruction:** Route53 DNS Resolver query logging deletion, KMS key policy changes, and mass deletion of versioned S3 objects — the last tagged for ransomware-style purging of recoverable versions.
Pages: [analytics/aws-route53-dns-resolver-query-logging-configuration-deletion](../rules/analytics/aws-route53-dns-resolver-query-logging-configuration-deletion.md), [analytics/kms-key-policy-was-changed](../rules/analytics/kms-key-policy-was-changed.md), [analytics/mass-deletion-of-versioned-s3-objects](../rules/analytics/mass-deletion-of-versioned-s3-objects.md)

**The AI causality-combination rule gained 46 variations:** Its variations list was previously empty; each new entry names a specific combination of alerts seen under one causality chain, mostly at High severity under Execution (TA0002).
Pages: [analytics/ai-determined-combination-of-risky-alerts-under-the-same-causality](../rules/analytics/ai-determined-combination-of-risky-alerts-under-the-same-causality.md)

## Changed pages

- [analytics/ai-determined-combination-of-risky-alerts-under-the-same-causality](../rules/analytics/ai-determined-combination-of-risky-alerts-under-the-same-causality.md): Gained 46 variations, each naming a specific alert combination under one causality chain; the list was previously empty.
- [analytics/aws-route53-dns-resolver-query-logging-configuration-deletion](../rules/analytics/aws-route53-dns-resolver-query-logging-configuration-deletion.md): New Cloud detector for deletion of Route53 DNS Resolver query logging, escalating when the identity is not an admin.
- [analytics/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-early-startup-by-a-system-binary](../rules/analytics/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-early-startup-by-a-system-binary.md): New Low detector for boot-time execution under a local or domain user SID, tagged Generic Persistence Analytics.
- [analytics/js-runtime-attempted-to-read-git-authentication-tokens](../rules/analytics/js-runtime-attempted-to-read-git-authentication-tokens.md): New Medium detector for a .js file reading Git personal access tokens via `gh auth token`, attributed to the Mini Shai Hulud campaign.
- [analytics/kms-key-policy-was-changed](../rules/analytics/kms-key-policy-was-changed.md): New Cloud detector for AWS KMS key policy modification, tagged Data Detection & Response.
- [analytics/mass-deletion-of-versioned-s3-objects](../rules/analytics/mass-deletion-of-versioned-s3-objects.md): New detector for high-frequency deletion of S3 object versions, with variations for production accounts and buckets holding sensitive data.
- [analytics/multiple-mail-items-were-accessed-in-a-short-period-of-time](../rules/analytics/multiple-mail-items-were-accessed-in-a-short-period-of-time.md): New detector for a single caller IP reading one mailbox an unusually high number of times in a short window.
- [analytics/single-ip-accessed-mail-items-of-multiple-users](../rules/analytics/single-ip-accessed-mail-items-of-multiple-users.md): New detector for one caller IP reading mail across multiple mailboxes, described as harvesting from a shared VPS or AiTM box.
- [analytics/uncommon-applescript-with-a-potential-defense-evasion-command-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-with-a-potential-defense-evasion-command-was-executed-via-the-command-line.md): New macOS detector for AppleScript modifying system configuration or bypassing security controls.
- [analytics/uncommon-applescript-with-a-potential-discovery-command-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-with-a-potential-discovery-command-was-executed-via-the-command-line.md): New macOS detector for AppleScript run from the command line carrying a system information discovery command.
- [analytics/uncommon-command-was-executed-on-a-device](../rules/analytics/uncommon-command-was-executed-on-a-device.md): New Informational detector for uncommon commands on a device, with a variation for uncommon sensitive commands.
- [analytics/uncommon-user-management-via-net-command](../rules/analytics/uncommon-user-management-via-net-command.md): Replaces the net.exe rule at a new path, with five new variations for renamed LOLBINs, web server processes, untrusted CGO and RMM tools.
- analytics/uncommon-user-management-via-net-exe: Deleted; re-published as uncommon-user-management-via-net-command, so links to this path no longer resolve.
- [analytics/unusual-cloud-instance-metadata-service-imds-access](../rules/analytics/unusual-cloud-instance-metadata-service-imds-access.md): Gained a variation for IMDS requests made by a lightweight JavaScript runtime executing a script.
- [analytics/user-mail-items-accessed-from-multiple-ips-in-the-same-subnet](../rules/analytics/user-mail-items-accessed-from-multiple-ips-in-the-same-subnet.md): New detector for a mailbox reached from rotating IPs in one /16, aimed at VPS abuse that evades per-IP velocity controls.

(The source list was truncated.)
