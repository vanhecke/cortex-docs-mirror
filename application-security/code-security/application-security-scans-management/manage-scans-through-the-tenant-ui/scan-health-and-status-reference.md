---
description: Scan status values and what each policy verdict means.
tags:
  - cortex-cloud
  - appsec
---

# Scan status reference

Scan status is the policy verdict. For whether the scanners ran, which scanner failed, and the error code for each failure, see Scan health.

The scan status applies to CI scans and PR scans only. The scan status indicates the policy evaluation result of the scan, whether the scan passed, failed, or detected issues without triggering a blocking policy.

{% hint style="info" %}
### Note

Periodic scans do not have a scan status. Periodic scans produce issues and findings but do not evaluate blocking policies. The scan health status is the only health indicator for periodic scans.
{% endhint %}

| Scan status            | Applies to | Description                                                                                                                                                                                               |
| ---------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Passed**             | CI, PR     | The scan completed and no policy violations were detected. For PR scans, the pull request is not blocked.                                                                                                 |
| **Failed**             | CI, PR     | The scan completed and policy violations were detected that trigger a blocking action. For PR scans, the pull request is blocked by the blocking policy. For CI scans, the CI pipeline reports a failure. |
| **Passed With Issues** | CI, PR     | The scan completed and issues were detected, but no blocking policy violations were triggered. The issues are reported but do not block the PR or CI pipeline.                                            |
| **In Progress**        | CI, PR     | The scan is currently executing. The scan status transitions to Passed, Failed, or Passed With Issues when the scan finishes.                                                                             |
| **Error**              | CI, PR     | The scan failed to complete due to an error. The scan status could not be determined.                                                                                                                     |
