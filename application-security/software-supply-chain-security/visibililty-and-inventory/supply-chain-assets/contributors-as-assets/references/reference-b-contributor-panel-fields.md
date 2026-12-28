---
description: Fields in the contributor side panel.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Contributor panel fields

The **Overview** tab shows Insights, then the properties below, then general details.

| Field                     | What it shows                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------- |
| Insights                  | Highlights about the collaborator, or No insights to show                                     |
| Asset Groups              | Asset groups the collaborator belongs to                                                      |
| Asset Type                | The provider and Collaborator, for example GitHub Collaborator                                |
| Account                   | The account the collaborator is recorded under \[UNCONFIRMED: meaning for a VCS collaborator] |
| Username                  | The VCS username                                                                              |
| User Type                 | Internal or External                                                                          |
| Team Membership           | VCS teams the collaborator belongs to. Shows N/A when empty                                   |
| Email                     | The email on the VCS account. Hidden when the account has no email                            |
| Last Commit               | The most recent commit seen in a scanned repository. Shows N/A when empty                     |
| Contributor's code issues | Open attributed code issues by severity. Appears only for contributors                        |
| Asset ID                  | The collaborator's Cortex Cloud asset ID                                                      |
| First Seen, Last Seen     | When Cortex Cloud first and last observed the collaborator                                    |

### Contributor's code issues states

| State                      | Meaning                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Severity counts            | Open attributed issues, by severity. Resolved issues are not counted. Continue to Step 3 |
| No data available          | No breakdown was returned                                                                |
| Unable to load code issues | The request failed. Close and reopen the panel                                           |
