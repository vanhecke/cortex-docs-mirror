---
description: Choose a build gating strategy and verify it.
tags:
  - cortex-cloud
  - appsec
---

# Reference E: Gating strategies and verification

The plugin applies two independent gates. Select a strategy based on how the tenant policy is configured and how much the job is trusted to block.

| **Strategy**                | **Configuration**                                                                     | **Use when**                                                                                                                        | **Trade-off**                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Severity gate (recommended) | Set Fail build on severity to HIGH or CRITICAL                                        | The job builds a production-bound image and the build must block on findings regardless of tenant policy state                      | Blocks on finding severity alone, independent of the context the tenant applies. A finding blocked here might not be blocked by tenant policy        |
| Tenant verdict only         | Leave Fail build on severity at NONE and keep Fail build on policy violation selected | Unified Application Security Policies already express the blocking intent, and the tenant is the single source of enforcement truth | Depends on the tenant returning a failing verdict, and fails the build on an operational scan failure with the same exit code. See the caution below |
| Both gates                  | Set a severity threshold and keep Fail build on policy violation selected             | A baseline severity floor is required in addition to tenant policy                                                                  | Either gate can fail the build, so a build can fail on severity even when the tenant passes the image                                                |
| Advisory only               | Set Fail build on severity to NONE and clear Fail build on policy violation           | Onboarding a job, or measuring finding volume before enforcing                                                                      | Nothing blocks. Use as a temporary measurement stage, not a steady state                                                                             |

<br>

**Note**: This guide names severity values as they are written in a Pipeline script, such as HIGH and CRITICAL. In the Freestyle job configuration form, Fail build on severity lists the same values as None (use CLI exit code only) (NONE), Low or higher (LOW), Medium or higher (MEDIUM), High or higher (HIGH), and Critical only (CRITICAL).

**Caution**: Do not rely on the tenant verdict alone without verifying that the verdict blocks as expected. The plugin implements a severity gate specifically because the Cortex Unified CLI has been observed returning a passing exit code for images containing Critical vulnerabilities. Verify the gate before treating the tenant verdict as an enforcing control.

IMPORTANT: The tenant verdict reaches the plugin as an exit code, and exit code 1 carries two meanings — findings blocked by policy, and a general operational failure. A job configured for Tenant verdict only therefore fails on both, and the build result alone does not say which occurred. Read the scan output on the Cortex Cloud Scan page before treating a failed build as a policy rejection.

#### Verify that the gate blocks

Run a test build against an image known to carry a Critical vulnerability — an intentionally outdated base image tag is usually sufficient. Confirm the image produces Critical findings by scanning the image once with Fail build on severity set to NONE, and reading the severity breakdown on the Cortex Cloud Scan page. An image that reports zero Critical findings cannot test the gate.

Then set **Fail build on severity** to **CRITICAL** and re-run the build. Interpret the outcome:

| **Test build outcome**                                                                                              | **Meaning**                                                                                                    | **Action**                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Build fails, and the build log names the severity threshold and a finding count                                     | The severity gate enforces correctly                                                                           | Roll the configuration out to further jobs                                                                                             |
| Build fails, but the build log names a CLI exit code, or reports that the severity threshold could not be evaluated | The scan failed, or produced no machine-readable findings, before the gate was evaluated. The gate is untested | Resolve the scan failure, then repeat the test                                                                                         |
| Build passes                                                                                                        | The gate did not fire on an image that reports Critical findings                                               | Do not treat the job as gated. Confirm Fail build on severity saved correctly, then raise the behavior with Palo Alto Networks support |

IMPORTANT: The plugin downloads the Cortex Unified CLI from the tenant and caches the Cortex Unified CLI on each agent, so the scanning component can change without a change to the Jenkins configuration. Repeat the gate verification after a Cortex Unified CLI version change, and treat the verification as a recurring control test rather than a one-time setup step.

<br>
