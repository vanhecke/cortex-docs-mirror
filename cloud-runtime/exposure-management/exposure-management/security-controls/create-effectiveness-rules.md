---
tags:
  - exposure-management
  - cortex-cloud
  - cortex-cloud-runtime
---

# Create effectiveness rules

Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent triaging issues manually.

{% hint style="info" %}
### Note

Only users with the role Exposure Management Administrator can create effectiveness rules.
{% endhint %}

Follow the steps below to create an effectiveness rule:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:
   * **Name**: e.g., NGFW-Effective-Rule
   * **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
   * **Issue Category**: Vulnerability (A rule is restricted to a single Issue Category).
   *   **Source Risk**: This is the "IF" condition. You can select CVE-ID, PRISMA-ID, GHSA-ID, or All.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Tip</h3><p>Use All, rather than selecting individual CVEs, unless you explicitly only want to mark specific CVEs as Effectively Mitigated.</p></div>
   * **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW, Staging-NGFW).
   * **Compensating Control Effectiveness**: This is the "THEN" action. Set to **Effective**.

![effectiveness-rules.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-b1367724bd5593c204be71e9c191a28da76c012d%2Fb07f57baefb4c8687f967f8a2dbe5ad24f874d0b0db5bc4152d34cc307e7426e.png?alt=media)

Save the rule. After it is in effect, any new finding that matches these criteria will automatically have its effectiveness set to **Effective**.
