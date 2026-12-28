---
description: Checks to run when issues are not attributed to contributors.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: When attribution fails

Check these before you conclude that a repository or team has no attributed issues.

| You see                      | Meaning                                                                                                                                                                                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name followed by (not found) | The commit email matches no collaborator. Hover over the information icon for the reason. The issue is not attributed                                                                                                                          |
| unknown                      | The scanner recorded no commit author. The issue is not attributed                                                                                                                                                                             |
| Developer appears twice      | The developer belongs to several VCS organizations. If the accounts use different emails, repeat [Step 3](../..#step-3-list-the-contributors-code-issues) for each collaborator. If they share an email, Step 3 returns the same list for each |

Cortex Cloud provides no filter for unattributed issues.

<br>
