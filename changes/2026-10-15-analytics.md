# Changes 2026-10-15 (analytics)

25 detectors added, 6 withdrawn: universal authentication retired, SSO gains Google Workspace

- **70 rule files moved — 25 added, 6 withdrawn, 1 renamed, 38 edited.** The biggest analytics day in this fortnight of the log by a wide margin; every other day since 6 September touched a single file.
- **Identity:** the four "universal authentication" detectors are withdrawn, and 14 SSO detectors add `Google Workspace Authentication` to their required data.
- **Cloud:** six AWS/Azure configuration detectors move from Informational to Low, the S3 public-exposure detector now covers objects as well as buckets, and the EC2 token detector is replaced under a new name.
- **Endpoint:** new Windows credential-access and LOLBIN detectors, a `docker.sock` container pair, a Node.js supply-chain detector, and nine new DLL side-loading variations.
- **New sources:** four SaaS "Massive files editing" detectors and three Email-module detections bring Box, Dropbox, Google Drive, Office 365 Audit and Microsoft 365 Emails into play.

## Highlights

**The "universal authentication" detector family is withdrawn:** All four Identity Analytics detectors that keyed on universal authentication — brute force, password spray, suspicious successful authentication, and inactive user — were deleted, and each had an empty required_data list.
Pages: analytics/possible-brute-force-in-universal-authentication, analytics/possible-password-spray-in-universal-authentication, analytics/successful-universal-authentication-with-suspicious-features, analytics/an-inactive-user-attempted-to-authenticate

**14 SSO detectors now accept Google Workspace Authentication as a data source:** The shared SSO required_data list gained `Google Workspace Authentication` alongside AzureAD, Okta, OneLogin, PingOne, Duo and Idira, and the Google-Workspace-specific ASN variation was folded into the generic one.
Pages: [analytics/sso-brute-force](../rules/analytics/sso-brute-force.md), [analytics/sso-password-spray](../rules/analytics/sso-password-spray.md), [analytics/impossible-traveler-sso](../rules/analytics/impossible-traveler-sso.md), [analytics/first-connection-from-a-country-in-organization](../rules/analytics/first-connection-from-a-country-in-organization.md), [analytics/first-sso-access-from-asn-in-organization](../rules/analytics/first-sso-access-from-asn-in-organization.md)

**Azure device code authentication is replaced by an Entra ID detector under a different module:** `Azure device code authentication flow used` was deleted and reappears as `Suspicious Entra ID Device Code Authentication Flow`, moving from Identity Analytics to the Identity Threat Module and gaining an Entra Identity Protection risk variation.
Pages: [analytics/suspicious-entra-id-device-code-authentication-flow](../rules/analytics/suspicious-entra-id-device-code-authentication-flow.md), analytics/azure-device-code-authentication-flow-used

**Six AWS and Azure configuration detectors rise from Informational to Low:** S3 bucket configuration changes, bucket object-ownership changes, Azure blob container access level changes, AWS password policy discovery, persistent cloud credential creation and unusual AWS CLI/SDK activity all gained a severity level.
Pages: [analytics/an-aws-s3-bucket-configuration-was-modified](../rules/analytics/an-aws-s3-bucket-configuration-was-modified.md), [analytics/bucket-s-object-ownership-controls-were-modified](../rules/analytics/bucket-s-object-ownership-controls-were-modified.md), [analytics/azure-blob-container-access-level-modification](../rules/analytics/azure-blob-container-access-level-modification.md), [analytics/aws-password-policy-discovery](../rules/analytics/aws-password-policy-discovery.md), [analytics/potential-creation-of-persistent-cloud-credentials](../rules/analytics/potential-creation-of-persistent-cloud-credentials.md), [analytics/unusual-aws-cli-sdk-activity](../rules/analytics/unusual-aws-cli-sdk-activity.md)

**Four new "Massive files editing" detectors cover Box, Dropbox, Google Drive and SharePoint/OneDrive:** Each is an Identity Threat Module detector tagged Data Detection & Response, keyed on Data Destruction (T1485), and each requires a different SaaS audit log — Box Audit Log, DropBox, Google Workspace Audit Logs and Office 365 Audit.
Pages: [analytics/massive-files-editing-in-box](../rules/analytics/massive-files-editing-in-box.md), [analytics/massive-files-editing-in-dropbox](../rules/analytics/massive-files-editing-in-dropbox.md), [analytics/massive-files-editing-in-google-drive](../rules/analytics/massive-files-editing-in-google-drive.md), [analytics/massive-files-editing-in-microsoft-sharepoint-or-onedrive](../rules/analytics/massive-files-editing-in-microsoft-sharepoint-or-onedrive.md)

**Three new Email-module detections require Microsoft 365 Emails:** A Google Apps Script web app URL in a message body and a sender display name rotated across addresses and domains are both tagged Phishing; an internal-domain sender failing authentication checks is tagged Spoofing.
Pages: [analytics/email-with-google-apps-script-web-app-url-detected](../rules/analytics/email-with-google-apps-script-web-app-url-detected.md), [analytics/sender-name-used-by-multiple-addresses-across-multiple-domains](../rules/analytics/sender-name-used-by-multiple-addresses-across-multiple-domains.md), [analytics/internal-address-failed-authentication](../rules/analytics/internal-address-failed-authentication.md)

## Changed pages

- [analytics/abusable-command-line-activity-by-untrusted-causality-actor](../rules/analytics/abusable-command-line-activity-by-untrusted-causality-actor.md): New XDR Agent detector covering 52 variations in one rule, from net/ipconfig/whoami reconnaissance to reg save SAM dumps, LSASS dumping via rundll32 comsvcs.dll and auditpol clearing.
- analytics/an-inactive-user-attempted-to-authenticate: Withdrawn. Covered authentication by a user with no activity in the past 30 days, with risky-IP variations.
- [analytics/aws-s3-bucket-or-object-was-exposed-to-public-access](../rules/analytics/aws-s3-bucket-or-object-was-exposed-to-public-access.md): Renamed from `aws-s3-bucket-was-exposed-to-public-access` to cover objects, and investigative actions now ask to review object ACLs and check exposed objects for sensitive data.
- analytics/azure-device-code-authentication-flow-used: Withdrawn. Its Azure AD privileged-user variations are not carried into the Entra ID replacement.
- [analytics/okta-fastpass-reported-phishing-attack-suspected](../rules/analytics/okta-fastpass-reported-phishing-attack-suspected.md): Prerequisites changed: it no longer needs Palo Alto Networks firewall EAL and threat logs or the XDR Agent, and now requires only the Okta Audit Log.
- analytics/possible-brute-force-in-universal-authentication: Withdrawn along with its four variations, including the honey-user one and the baseline-deviation variation measured at avg + 3*stddev.
- [analytics/possible-dcsync-attack](../rules/analytics/possible-dcsync-attack.md): New Identity Analytics detector on GetNCChanges requests asking for all changes from USN 0, with separate variations for Impacket-like, Mimikatz-like and unknown tooling. Requires XTH.
- analytics/possible-password-spray-in-universal-authentication: Withdrawn along with its four variations, including the honey-user variation and the one that fired on a successful authentication after the spray.
- [analytics/remote-usage-of-ec2-token](../rules/analytics/remote-usage-of-ec2-token.md): New detector for an EC2-associated STS token used externally; replaces the withdrawn EC2 token rule and shortens the deduplication period from 5 days to 1 day.
- [analytics/s3-public-exposure-followed-by-data-access](../rules/analytics/s3-public-exposure-followed-by-data-access.md): New Medium Cloud detector chaining two stages: an identity exposes an S3 bucket or object publicly, then downloads from cloud storage within the hour.
- analytics/successful-universal-authentication-with-suspicious-features: Withdrawn with its TOR exit node, suspicious tunnel operator, suspicious ASN and new-country variations.
- [analytics/suspicious-entra-id-device-code-authentication-flow](../rules/analytics/suspicious-entra-id-device-code-authentication-flow.md): New Identity Threat Module detector on Entra ID device code flow, adding a variation that keys on Entra Identity Protection risk alongside suspicious characteristics and risky IPs.
- analytics/suspicious-usage-of-ec2-token: Withdrawn, superseded by `Remote usage of EC2 token`. Its Medium variation name is carried over, so saved searches on the parent alert name will break.
- [analytics/uncommon-node-js-package-initiated-communication-to-an-external-host](../rules/analytics/uncommon-node-js-package-initiated-communication-to-an-external-host.md): New detector tagged Malicious Packages Analytics for an npm package run by node.exe or bun.exe reaching a host it rarely contacts, keyed on T1195.001.
- [analytics/unsigned-dll-side-loading](../rules/analytics/unsigned-dll-side-loading.md): Gained nine variations — Windows system and commonly-abused third-party DLL names, security-vendor-signed and locally-rare-but-globally-common loaders — plus one renamed for remote-management tools.
