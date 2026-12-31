# Changes 2026-11-08 (analytics)

Six SSO rules gain a suspicious-IP variation; a Kubernetes host-write detector added, Delayed Deletion withdrawn

- **1 rule added, 1 withdrawn, 9 edited** — the first movement since 24 October. The detector count holds at **1,344**, because the addition and the withdrawal cancel out.
- **Suspicious IPs reach identity detection**: six SSO rules — brute force, password spray, IP rotation, intense failures, impossible travel and unusual-resource access — each gained a Low variation that fires when at least one source IP is tagged as suspicious.
- **New Kubernetes container-escape rule** on writes to sensitive host files from inside a pod; it needs the XDR agent with eXtended Threat Hunting (XTH).
- **The iptables rule was reworked**: all seven variations renamed around flush, deletion and port forwarding, a new `Evasion Analytics` tag, and the port-forward variations now also map Command and Control / Proxy: Internal Proxy (T1090.001).
- **Two variations disappeared**: the Google Workspace variation of the first-SSO-access-from-ASN rule, and the sensitive-server variation of the PowerShell-to-GitHub rule, which is now left with none.

## Highlights

**Six SSO detectors gained a variation for a source IP tagged as suspicious:** Every one is Low severity on top of an Informational base, and the brute-force, password-spray and IP-rotation versions also pick up Resource Development (TA0042) with Compromise Accounts (T1586), which their bases did not carry.
Pages: [analytics/sso-brute-force](../rules/analytics/sso-brute-force.md), [analytics/sso-password-spray](../rules/analytics/sso-password-spray.md), [analytics/ip-rotation-pattern-in-sso-spray](../rules/analytics/ip-rotation-pattern-in-sso-spray.md), [analytics/intense-sso-failures](../rules/analytics/intense-sso-failures.md), [analytics/possible-impossible-travel-pattern-sso](../rules/analytics/possible-impossible-travel-pattern-sso.md), [analytics/a-user-accessed-multiple-unusual-resources-via-sso](../rules/analytics/a-user-accessed-multiple-unusual-resources-via-sso.md)

**A new Kubernetes rule catches writes to sensitive host files from inside a pod:** Mapped to Escape to Host (T1611) and tagged `Kubernetes - AGENT`, it is Low at base with three variations — High when the write comes from an interactive shell, Medium in a privileged or scanning context, and Medium when the write is simply unusual.
Pages: [analytics/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod](../rules/analytics/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod.md)

**The iptables detector was rewritten variation by variation:** All seven variations were renamed from "rare/uncommon <command>" to "an uncommon iptables <firewall rule flush/deletion/port forwarding>", the rule description now covers flushing as well as adding and deleting, and it gained the `Evasion Analytics` tag; the four Low / three Informational split is unchanged.
Pages: [analytics/iptables-configuration-command-was-executed](../rules/analytics/iptables-configuration-command-was-executed.md)

**Delayed Deletion of Files was withdrawn:** The rule flagged command lines that used `timeout` or `ping` to delay a file deletion, mapped to Indicator Removal: File Deletion (T1070.004); it read only the XDR Agent and had no variations.
Pages: analytics/delayed-deletion-of-files

**Two existing variations were dropped:** The first-SSO-access-from-ASN rule lost its Google Workspace variation, so it no longer names that provider, and the PowerShell-to-GitHub rule lost its Medium sensitive-server variation, leaving it with an empty variation list.
Pages: [analytics/first-sso-access-from-asn-for-user](../rules/analytics/first-sso-access-from-asn-for-user.md), [analytics/powershell-initiates-a-network-connection-to-github](../rules/analytics/powershell-initiates-a-network-connection-to-github.md)

## Changed pages

- [analytics/a-user-accessed-multiple-unusual-resources-via-sso](../rules/analytics/a-user-accessed-multiple-unusual-resources-via-sso.md): Edited: added a Low variation for unusual-resource access where at least one IP is tagged as suspicious.
- analytics/delayed-deletion-of-files: Withdrawn: the rule on command lines using timeout or ping to delay a file deletion.
- [analytics/first-sso-access-from-asn-for-user](../rules/analytics/first-sso-access-from-asn-for-user.md): Edited: lost the Informational "Google Workspace - First SSO access from ASN for user" variation.
- [analytics/intense-sso-failures](../rules/analytics/intense-sso-failures.md): Edited: added a Low "Intense SSO failures via a suspicious IP" variation ahead of the existing suspicious-characteristics one.
- [analytics/ip-rotation-pattern-in-sso-spray](../rules/analytics/ip-rotation-pattern-in-sso-spray.md): Edited: added a Low "with at least one IP tagged as a suspicious IP" variation alongside the existing multi-IP login variations.
- [analytics/iptables-configuration-command-was-executed](../rules/analytics/iptables-configuration-command-was-executed.md): Edited: gained the Evasion Analytics tag, now describes flushing as well as adding and deleting rules, and all seven variations were renamed and re-scoped.
- [analytics/possible-impossible-travel-pattern-sso](../rules/analytics/possible-impossible-travel-pattern-sso.md): Edited: added a Low "via a suspicious IP" variation for logins from several countries including a location rare for the user or organization.
- [analytics/powershell-initiates-a-network-connection-to-github](../rules/analytics/powershell-initiates-a-network-connection-to-github.md): Edited: lost its only variation, the Medium one for connections from a sensitive server, and now has none.
- [analytics/sso-brute-force](../rules/analytics/sso-brute-force.md): Edited: added a Low "with at least one IP tagged as a suspicious IP" variation, mapped to Compromise Accounts (T1586).
- [analytics/sso-password-spray](../rules/analytics/sso-password-spray.md): Edited: added a Low "with at least one IP tagged as a suspicious IP" variation, mapped to Compromise Accounts (T1586).
- [analytics/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod](../rules/analytics/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod.md): New: a process inside a Kubernetes pod writing to sensitive host files through a bind mount, read as a container escape. Needs the XDR agent with XTH. Three variations.
