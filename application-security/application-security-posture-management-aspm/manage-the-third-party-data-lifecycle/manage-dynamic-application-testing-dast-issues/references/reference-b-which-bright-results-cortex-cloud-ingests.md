---
description: Which Bright results, by status and test type, Cortex Cloud ingests.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Which Bright results Cortex Cloud ingests

For each mapped project, Cortex Cloud ingests every result with Bright status **New** or **Recurring**, from every test type. The tests that produce results are selected on the Tests tab when the scan is created in Bright; see [Creating a Scan](https://docs.brightsec.com/docs/creating-a-modern-scan#selecting-test-for-a-scan). For the tests available and the vulnerabilities each detects, see the [Bright Vulnerabilities Index](https://docs.brightsec.com/docs/vulnerabilities-index).

Every ingested result becomes a finding of the Dynamic application testing finding type. To tell weakness classes apart, for example SQL injection from cross-site scripting, use the CWE ID policy condition or the CWE table filter.

### What a DAST finding contains

Each DAST finding is built from the following attributes of the Bright result. Other attributes of the result are available only in Bright.

| **Bright attribute**                                                               | **How Cortex Cloud uses it**                                                                                                                                                                   |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Weakness name and test type, and the CWE and CVSS vector when Bright provides them | Classifies the weakness. Cortex Cloud also derives the OWASP Top 10 category from the CWE                                                                                                      |
| Severity: Critical, High, Medium, or Low                                           | Sets the finding severity                                                                                                                                                                      |
| Whether Bright is certain of the weakness, and whether a live request proved it    | Sets the finding confidence: confirmed when Bright is certain and a live request proved the weakness, inferred when Bright is certain from other evidence, and zero when Bright is not certain |
| Host, path, full URL, HTTP method, and response status                             | Locates the endpoint and matches the finding to an API endpoint asset                                                                                                                          |
| Whether Bright scanned through a repeater                                          | Sets internet exposure: private when scanned through a repeater, otherwise public                                                                                                              |
| HTTP request and response that proved the weakness                                 | Supports investigation. The Authorization, Cookie, and Set-Cookie headers are redacted                                                                                                         |
| Remediation guidance                                                               | Supports remediation                                                                                                                                                                           |
| First-seen and last-seen times                                                     | Tracks the weakness over time                                                                                                                                                                  |

DAST findings reach Cortex Cloud only through the Bright integration. The Generic 3rd Party AppSec Collector accepts SAST results only, and drops SARIF results that describe web requests and responses.

<br>
