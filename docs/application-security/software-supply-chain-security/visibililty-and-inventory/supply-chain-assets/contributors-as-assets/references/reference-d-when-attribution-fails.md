# Reference D: When attribution fails

Path: Cortex Cloud Application Security > Software supply chain security > Visibililty and inventory > Supply Chain assets > Contributors as assets > References > Reference D: When attribution fails
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/visibililty-and-inventory/supply-chain-assets/contributors-as-assets/references/reference-d-when-attribution-fails
Products: cortex-cloud, appsec
Summary: Checks to run when issues are not attributed to contributors.
Check these before you conclude that a repository or team has no attributed issues.

| You see | Meaning |
| --- | --- |
| Name followed by (not found) | The commit email matches no collaborator. Hover over the information icon for the reason. The issue is not attributed |
| unknown | The scanner recorded no commit author. The issue is not attributed |
| Developer appears twice | The developer belongs to several VCS organizations. If the accounts use different emails, repeat [Step 3](../../../supply-chain-assets.md) for each collaborator. If they share an email, Step 3 returns the same list for each |

Cortex Cloud provides no filter for unattributed issues.
