---
description: Routine health checks and troubleshooting for attestation pipelines.
tags:
  - cortex-cloud
  - appsec
---

# Reference C: Monitoring and troubleshooting guide

Getting your pipelines set up is a one-time project, but keeping them secure requires ongoing monitoring. Use this guide to run routine health checks and troubleshoot issues before they disrupt your builds. Checking these five areas in order is critical—because if the first check fails, the others won't tell you the truth.

| # | Diagnostic Check                                | Where to Find It                                                                   | What a Healthy State Looks Like                                                                                                                                                                                                                                                                                                                                                                                  |
| - | ----------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | The governing policy is enabled                 | Supply Chain Security > Policies                                                   | The out-of-the-box attestation policy is enabled. If it is disabled, findings are still produced but no issues are created—meaning checks 2, 3 and 4 will look clean for the wrong reason.                                                                                                                                                                                                                       |
| 2 | Open unsigned-push issues — APPSEC-ATTEST-5     | Supply Chain Security > Issues > All, filtered to the attestation detection method | Decreasing over time. Each open issue represents a pipeline pushing artifacts without a signing step. To fix it, add an image scan step and then a signing step — adding only a signing step turns the issue into APPSEC-ATTEST-2.                                                                                                                                                                               |
| 3 | Open sign-without-scan issues — APPSEC-ATTEST-2 | <p>The same issues list</p><p><br></p>                                             | Decreasing over time. Each open issue represents a pipeline that signs images it never scanned, so the signature carries no scan evidence. Add a cortexcli image scan step before the signing step.                                                                                                                                                                                                              |
| 4 | Open signing-failure issues — APPSEC-ATTEST-1   | The same issues list                                                               | Zero for key and signing errors. A signing failure means a pipeline is configured to sign but is failing at runtime, producing unsigned artifacts. This rule also fires when signing is refused because the image scan check failed — for example, findings above the configured gate or a stale scan. A refusal caused by findings above the gate means the gate is working; fix the findings, not the pipeline |
| 5 | Key rotation states                             | Settings > Configuration > Supply Chain Security > Attestation                     | No keys marked Expired. Every key marked Rotation due has an owner and a planned replacement date                                                                                                                                                                                                                                                                                                                |

Alongside these, track the adoption counts described in What signing adoption can and cannot be measured as.

Important: Checking the policy status (Check 1) is a critical diagnostic step, not a formality. A quiet issues list can mean your pipeline is healthy and fully signed, but it can also mean your tracking policy is disabled. You cannot tell the difference by looking at the issues table alone.

Schedule manual checks. Whether Cortex Cloud sends notifications when a key reaches Rotation due or Expired is unconfirmed. To prevent unexpected pipeline failures due to expired keys, perform a scheduled manual review of key statuses.

Two analytical limits to keep in mind: These factors affect how you interpret your data:

* Adoption cannot be measured as a percentage: Since there is no reliable way to establish a total denominator of all pipelines, report adoption as three counts — pipelines that sign, open unsigned-push issues (APPSEC-ATTEST-5), and open sign-without-scan issues (APPSEC-ATTEST-2) — and track their trends over time. A pipeline that signs is not necessarily a pipeline that scans before signing
* Build gates are not tracked in Cortex Cloud: The platform cannot distinguish a pipeline that merely signs from one that actually fails the build upon a signing failure. Pipeline-level enforcement (blocking builds on failure) must be verified directly in your pipeline definitions or templates. The same applies to the image scan step: Cortex Cloud detects whether the step is present, not whether it stops the build

Note: The exact tenant role required to access the Attestation settings page is unconfirmed. Verify permission levels against your tenant before assigning access or provisioning keys.

<br>
