# Changes 2026-10-24 (analytics)

Six new detectors: three docker.sock container rules and two Okta rules; Docker state manipulation withdrawn

- **Six new detectors.** Three hunt abuse of the Docker Engine API over `docker.sock` from inside a container (code execution, data export, resource deletion), two cover Okta (account enumeration, session context change from an uncommon ASN), and one flags an external principal granted a privileged GCP role.
- **One detector withdrawn**: *Docker state manipulation via docker.sock*, the single rule that previously covered state-changing socket calls.
- **Two cloud-recovery detectors gained "previously compliant" variations** — *Object versioning was disabled* and *Soft delete of cloud storage configuration was disabled* now escalate to Low when the resource had the control enabled before.
- The Windows LOLBIN external-connection detector added a **High** variation for injected LOLBINs and re-cut two existing variations.
- One file renamed: the NGFW threat-alert detector dropped "Threat Alert" from its name.

## Highlights

**Three new docker.sock detectors replace the single state-manipulation rule:** *Remote code execution*, *Data exfiltration* and *Docker resource deletion via docker.sock* were added on the same day *Docker state manipulation via docker.sock* was deleted; all four carry the `Containers` detector tag, name no detection module, and require only the XDR Agent.
Pages: [analytics/remote-code-execution-via-docker-sock](../rules/analytics/remote-code-execution-via-docker-sock.md), [analytics/data-exfiltration-via-docker-sock](../rules/analytics/data-exfiltration-via-docker-sock.md), [analytics/docker-resource-deletion-via-docker-sock](../rules/analytics/docker-resource-deletion-via-docker-sock.md), analytics/docker-state-manipulation-via-docker-sock

**Okta account enumeration is the first detector to name two modules at once:** It requires both the Identity Threat Module and SaaS Threat Detection, and escalates to Medium when the enumerating IP is a SPUR anonymous tunnel or an unseen country/ASN and one authentication succeeded.
Pages: [analytics/okta-account-enumeration](../rules/analytics/okta-account-enumeration.md)

**Okta User Session Context Change from an Uncommon ASN added under the Identity Threat Module:** A Low base rule on Okta Audit Log, mapped to Steal or Forge Authentication Certificates (T1649), with two Medium variations for a suspicious IP and a first-time-seen ASN.
Pages: [analytics/okta-user-session-context-change-from-an-uncommon-asn](../rules/analytics/okta-user-session-context-change-from-an-uncommon-asn.md)

**Windows LOLBIN external connections gained a High-severity injected-process variation:** "Windows injected LOLBIN executable connected to a rare external host" is the detector's first High variation; it previously topped out at the Medium base severity.
Pages: [analytics/windows-lolbin-executable-connected-to-a-rare-external-host](../rules/analytics/windows-lolbin-executable-connected-to-a-rare-external-host.md)

**External GCP principal was assigned a privileged role added to the Cloud module:** A Medium single-event detector on Gcp Audit Log with no variations, mapped to Account Manipulation: Additional Cloud Roles (T1098.003).
Pages: [analytics/external-gcp-principal-was-assigned-a-privileged-role](../rules/analytics/external-gcp-principal-was-assigned-a-privileged-role.md)

**Email display-name impersonation now also matches the signature and sender address:** The description was broadened from the sender address looking unusual "in relation to the provided display name" to an internal user's name appearing in the display name, the email signature, or the sender address.
Pages: analytics/external-email-display-name-impersonation-of-internal-personnel

## Changed pages

- [analytics/an-identity-attached-an-administrative-policy-to-an-iam-user-or-role](../rules/analytics/an-identity-attached-an-administrative-policy-to-an-iam-user-or-role.md): Deduplication period cut from 5 Days to 1 Day, so repeat administrative-policy attachments now raise a new issue five times as often.
- analytics/analytics-enhanced-ngfw-rare-internal-firewall-vulnerability-threat-alert: Renamed from "Analytics enhanced NGFW Threat Alert - Rare Internal Firewall Vulnerability Threat Alert": the "Threat Alert" prefix was dropped from the name and its variation. Links break.
- [analytics/data-exfiltration-via-docker-sock](../rules/analytics/data-exfiltration-via-docker-sock.md): New: data-export API calls over docker.sock. Low base, with a Medium variation for sensitive paths (credentials, secrets, SSH or cloud config) adding Unsecured Credentials: Container API (T1552.007).
- [analytics/docker-resource-deletion-via-docker-sock](../rules/analytics/docker-resource-deletion-via-docker-sock.md): New: HTTP DELETE to the Docker Engine API for a container, image, network or volume. Escalates to Medium when the deleted container name matches a security or monitoring agent.
- analytics/docker-state-manipulation-via-docker-sock: Withdrawn. Covered state-changing docker.sock calls (deploy container, implant internal image, service stop) in one Informational rule with a single first-seen-command-line variation.
- analytics/external-email-display-name-impersonation-of-internal-personnel: Description broadened on the base rule and its variation: an internal user's name in the display name, email signature, or sender address, sent from an unlinked external address.
- [analytics/external-gcp-principal-was-assigned-a-privileged-role](../rules/analytics/external-gcp-principal-was-assigned-a-privileged-role.md): New: an external principal assigned a privileged role on a GCP project. Medium, Cloud module, single event, no variations.
- [analytics/object-versioning-was-disabled](../rules/analytics/object-versioning-was-disabled.md): Two new Low variations for versioning disabled on a previously compliant cloud storage account and on a previously compliant S3 bucket, above the Informational base.
- [analytics/okta-account-enumeration](../rules/analytics/okta-account-enumeration.md): New: multiple distinct Okta accounts enumerated from one source IP in a short window. Informational, with Medium (risky IP) and Low (enumeration followed by a successful authentication) variations.
- [analytics/okta-user-session-context-change-from-an-uncommon-asn](../rules/analytics/okta-user-session-context-change-from-an-uncommon-asn.md): New: an Okta session context alteration from an ASN with no 30-day baseline in the organization. Low, with two Medium variations; tagged Okta Audit Analytics.
- [analytics/remote-code-execution-via-docker-sock](../rules/analytics/remote-code-execution-via-docker-sock.md): New: Docker Engine API requests over docker.sock that can execute code on another container or the host. Informational, with Medium (suspicious payload) and Low (first-seen process) variations.
- [analytics/soft-delete-of-cloud-storage-configuration-was-disabled](../rules/analytics/soft-delete-of-cloud-storage-configuration-was-disabled.md): Gained its first variation: Low when soft delete is disabled on a previously compliant cloud storage account. The detector had an empty variation list before.
- [analytics/windows-lolbin-executable-connected-to-a-rare-external-host](../rules/analytics/windows-lolbin-executable-connected-to-a-rare-external-host.md): Added a High "injected LOLBIN" variation. The known-port variation became ".NET/management runtime host" and dropped Medium to Low; the "RMM CGO" variation is now "under a common causality process".
