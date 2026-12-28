---
description: Symptoms, causes, and fixes for Bright DAST integration problems.
tags:
  - cortex-cloud
  - appsec
---

# Troubleshooting

##

| **Symptom**                                                              | **Likely cause**                                                                      | **Action**                                                                                                               |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Authorization fails                                                      | Token invalid, expired, lacking access, or used by another integration                | Generate a new token in Bright, and create the integration with it                                                       |
| A mapped project has findings but no API endpoint assets                 | The token cannot read the project's entry points                                      | Create a token that can read entry points, remove the instance, and connect Bright again with the new token              |
| Instance reports a token error                                           | Token revoked or expired after onboarding                                             | Create a new integration with a valid token                                                                              |
| Instance reports a connection error                                      | Bright service unreachable                                                            | Retry later, and confirm the Bright service status                                                                       |
| Instance Status reads Warning and Applications reads 0                   | Cortex Cloud detected a problem with the connection                                   | Check the token and the project mappings, and reconnect if needed                                                        |
| Last Bright Scan is empty                                                | Projects were mapped recently, or the mapped Bright projects have no completed scan   | Confirm that findings appear on the Findings tab. If none appear, run a scan in Bright, then wait for the next ingestion |
| Findings exist but no issues                                             | No policy with the Dynamic application testing finding type, or conditions too narrow | Create or widen the policy as described in Create a policy for DAST findings                                             |
| Findings appear under the wrong application                              | Incorrect automatic mapping                                                           | Correct the mapping as described in Edit or remove an integration, and consider clearing Auto-map future projects        |
| Issue has no endpoint asset                                              | The finding URL matched no API endpoint                                               | Expected. The issue is attached to the application and shows the domain as the asset name                                |
| Collector upload fails with No SAST findings available in the SARIF file | The SARIF file contains only DAST results                                             | Use the Bright integration for DAST. The collector accepts SAST only                                                     |
