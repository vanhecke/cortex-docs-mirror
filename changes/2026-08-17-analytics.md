# Changes 2026-08-17 (analytics)

Seven macOS AppleScript detectors added; RMM variations land across five endpoint rules

- **Eight detectors added**, seven of them AppleScript rules covering macOS credential, wallet, clipboard and exfiltration abuse.
- **Five detectors withdrawn**, including both Email-module URL-popularity detectors and the Slack Connect invite detector.
- **Remote Monitoring & Management** became a first-class variation dimension: RDP, WinRM, rare binary, `net localgroup` and Windows LOLBIN rules each gained an RMM-actor variation.
- Smaller field moves: the AWS S3 public-exposure rule dropped its deduplication period from 5 days to 1, and the SSO-rejection rule now also reads OneLogin.

## Highlights

**Remote Monitoring & Management tooling became its own detection dimension:** Five existing endpoint detectors each gained a variation that fires when the causality group owner is an RMM tool, raising severity from Informational to Low in every case.
Pages: [analytics/an-uncommon-rdp-session-was-established](../rules/analytics/an-uncommon-rdp-session-was-established.md), [analytics/rare-winrm-session](../rules/analytics/rare-winrm-session.md), [analytics/rare-binary-connected-to-a-rare-external-host](../rules/analytics/rare-binary-connected-to-a-rare-external-host.md), [analytics/uncommon-net-localgroup-command-execution](../rules/analytics/uncommon-net-localgroup-command-execution.md), [analytics/windows-lolbin-executable-connected-to-a-rare-external-host](../rules/analytics/windows-lolbin-executable-connected-to-a-rare-external-host.md)

**Seven new AppleScript detectors target macOS infostealer behaviour:** They split what an AppleScript does into separate rules — keychain and SSH key access, crypto wallet data, Telegram and Notes data, screen and clipboard capture, obfuscated command lines, dscl-based password grabbing, and curl exfiltration to an external server.
Pages: [analytics/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line.md), [analytics/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line.md), [analytics/uncommon-applescript-containing-a-potential-obfuscation-technique-was-executed](../rules/analytics/uncommon-applescript-containing-a-potential-obfuscation-technique-was-executed.md)

**The Email module lost both of its URL-popularity detectors:** "Unpopular domains detected in email URLs for a recipient" and "Rarely seen URL(s) within a well-known domain" were both withdrawn; both read Microsoft 365 Emails and carried the Malicious URLs tag.
Pages: analytics/unpopular-domains-detected-in-email-urls-for-a-recipient, analytics/rarely-seen-url-s-within-a-well-known-domain-detected-in-your-organization-s-email

**A new analytics-enhanced detector correlates firewall vulnerability alerts with XDR data:** It fires on internal-to-internal vulnerability threat alerts that are rare for both the source host and the destination pair, and needs Palo Alto Networks Firewall threat logs alongside the XDR Agent.
Pages: analytics/analytics-enhanced-rare-internal-firewall-vulnerability-threat-alert

**The two net localgroup detectors were consolidated into one:** "Uncommon net localgroup execution" was deleted and its untrusted-CGO variation went with it; "Uncommon net localgroup command execution" survives and now also covers account creation under an RMM CGO.
Pages: analytics/uncommon-net-localgroup-execution, [analytics/uncommon-net-localgroup-command-execution](../rules/analytics/uncommon-net-localgroup-command-execution.md)

**OneLogin joins Okta as a source for the SSO rejection detector:** "A user rejected an SSO request from an unusual country" now lists both identity providers in its required data.
Pages: [analytics/a-user-rejected-an-sso-request-from-an-unusual-country](../rules/analytics/a-user-rejected-an-sso-request-from-an-unusual-country.md)

## Changed pages

- analytics/analytics-enhanced-rare-internal-firewall-vulnerability-threat-alert: New detector: an internal host triggers a firewall vulnerability alert against another internal host, rare for both. Needs PAN-OS threat logs plus the XDR Agent.
- analytics/applescript-process-executed-with-a-rare-command-line: Variations reshuffled: persistence and proxy-install dropped; uncommon arguments (High) and muted audio output (Low) added.
- analytics/aws-s3-bucket-was-exposed-to-public-access: Deduplication period cut from 5 days to 1, and the wording now covers exposing an object as well as a bucket.
- analytics/execution-of-an-uncommon-process-with-a-local-domain-user-sid-at-an-early-startup-stage-by-windows-system-binary: Withdrawn. Removes a Generic Persistence Analytics detector for boot-time execution under a user SID.
- analytics/rarely-seen-url-s-within-a-well-known-domain-detected-in-your-organization-s-email: Withdrawn. The companion Email-module detector for rare URLs inside otherwise well-known domains.
- [analytics/slack-connect-direct-message-invite-was-accepted](../rules/analytics/slack-connect-direct-message-invite-was-accepted.md): Withdrawn. The Identity Threat Module loses its Slack Connect external-invite detector and both of its variations.
- [analytics/uncommon-applescript-containing-a-potential-obfuscation-technique-was-executed](../rules/analytics/uncommon-applescript-containing-a-potential-obfuscation-technique-was-executed.md): New detector for obfuscated AppleScript command lines; High when launched by an uncommon parent process.
- [analytics/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-access-credential-files-was-executed-via-the-command-line.md): New Medium-severity detector for AppleScript touching keychains or SSH keys.
- [analytics/uncommon-applescript-designed-to-access-cryptocurrency-wallet-data-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-access-cryptocurrency-wallet-data-was-executed-via-the-command-line.md): New detector for AppleScript reading cryptocurrency wallet data; Medium once wallet files are actually accessed.
- [analytics/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-access-sensitive-application-data-was-executed-via-the-command-line.md): New High-severity detector for AppleScript reaching into Telegram messages, Apple Notes or cached application data.
- [analytics/uncommon-applescript-designed-to-capture-screen-or-clipboard-data-was-executed-via-the-command-line](../rules/analytics/uncommon-applescript-designed-to-capture-screen-or-clipboard-data-was-executed-via-the-command-line.md): New detector for AppleScript performing screen capture (T1113) or clipboard access (T1115).
- [analytics/uncommon-applescript-potentially-utilizes-credential-grabbing-techniques-to-steal-user-passwords](../rules/analytics/uncommon-applescript-potentially-utilizes-credential-grabbing-techniques-to-steal-user-passwords.md): New detector for AppleScript password prompts; escalates to High when 'dscl -authonly' is used to silently verify the captured password.
- [analytics/uncommon-applescript-was-executed-via-the-command-line-to-contact-an-external-server](../rules/analytics/uncommon-applescript-was-executed-via-the-command-line-to-contact-an-external-server.md): New detector for AppleScript contacting an external server, with variations for curl uploading a file or a .zip archive.
- analytics/uncommon-net-localgroup-execution: Withdrawn in favour of "Uncommon net localgroup command execution", which covers the same discovery behaviour.
- analytics/unpopular-domains-detected-in-email-urls-for-a-recipient: Withdrawn. Removes an Email-module phishing detector that read Microsoft 365 Emails.
