---
description: CI status values and the Cortex CLI exit codes they correspond to.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: CI status values

CI status indicates the policy evaluation result. It corresponds to the Cortex CLI exit code returned to the pipeline. CI status applies to CI scans and pull request scans. Branch periodic scans have no scan status.

<table><thead><tr><th>CI status</th><th>Wire value</th><th>Meaning</th><th width="196.8031005859375">Exit code</th><th>Build consequence</th></tr></thead><tbody><tr><td><strong>Passed</strong></td><td><code>PASSED</code></td><td>The scan completed. No finding matched a blocking policy.</td><td><code>0</code></td><td>The build continues.</td></tr><tr><td><strong>Blocked</strong></td><td><code>FAILED</code></td><td>A finding matched an enabled policy with <strong>Block CI/CD</strong>.</td><td><code>1</code></td><td>The build fails when the pipeline treats non-zero exit codes as failures.</td></tr><tr><td><strong>In Progress</strong></td><td><code>IN_PROGRESS</code></td><td>The scan is executing.</td><td>Not yet returned</td><td>The pipeline step is still running.</td></tr><tr><td><strong>N/A</strong></td><td><code>N/A</code></td><td>The conditions are not confirmed.</td><td>Not confirmed</td><td>Not confirmed</td></tr></tbody></table>

{% hint style="warning" %}
**Error** is a **Scan Health** value only. It never appears as a **CI Status** value. Filter **Scan Health** to find scans that failed to execute. See [Reference C: Scan health values](reference-c-scan-health-values).
{% endhint %}

{% hint style="warning" %}
**Passed With Issues** has a distinct wire value. The console renders it like **Passed**. Use **Issues Found** to distinguish them. A **Passed** row with non-zero issues is **Passed With Issues**. Use the public API where the distinction must be machine-readable.
{% endhint %}

{% hint style="warning" %}
Do not treat an errored CLI scan as a clean evaluation. The scan reached no policy verdict.
{% endhint %}

{% hint style="info" %}
A finding inside a policy grace period does not fail the build. This is expected during the grace window.
{% endhint %}
