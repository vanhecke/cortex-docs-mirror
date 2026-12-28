---
description: Resolve missing or inconclusive reachability results.
tags:
  - cortex-cloud
  - appsec
---

# Reference C: Troubleshooting

### Reference C: Troubleshooting

First check the field: Unknown means the issue was analyzed and the result was inconclusive. No field means the issue was never analyzed.

| Symptom                                                                          | Fix                                                                                                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No issue in a repository has a verdict                                           | Turn on Package reachability for the repository, then wait for the next periodic scan. On-demand scans do not produce verdicts                                                                                                                                                                                          |
| A JavaScript or TypeScript repository with reachability on still has no verdicts | Confirm the repository has a package.json (npm or Yarn) or a bower.json (Bower). Other ecosystems are not analyzed                                                                                                                                                                                                      |
| Verdicts do not change, or a new vulnerability has no verdict                    | Expected. Reachability runs on periodic scans only; wait for the next one. Until then, prioritize by severity and exploit data                                                                                                                                                                                          |
| A monorepo has verdicts on only some issues                                      | Expected. Only the JavaScript and TypeScript workspaces are analyzed                                                                                                                                                                                                                                                    |
| A CVE issue shows Unknown                                                        | Check manually whether your code calls the vulnerable function                                                                                                                                                                                                                                                          |
| A verdict exists but there is no Occurrences link                                | Expected. No individual call was recorded; the verdict still stands                                                                                                                                                                                                                                                     |
| The Reachability column is missing                                               | The column is hidden by default. Add it from the column picker. Verdicts appear only on CVE, malicious package, and operational-risk issues                                                                                                                                                                             |
| A reachability policy never fires                                                | Confirm the Periodic Scan trigger has an action and Package reachability is on. If the Conditions step shows Reachability is currently disabled in settings, turn on Package reachability in Global Scan Configuration. See [scan-settings](../../../../settings/application-security-settings/scan-settings "mention") |
| A policy stopped blocking pull requests                                          | Add a condition group without Reachability, then re-select Block PR. See Stage 6 of [reachability-workflow](reachability-workflow "mention")                                                                                                                                                                            |
