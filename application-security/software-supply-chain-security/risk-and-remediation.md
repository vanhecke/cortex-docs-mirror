---
description: Identify and remediate CI/CD risks, malicious packages, and SCA findings.
tags:
  - cortex-cloud
  - appsec
---

# Risk and remediation

Use these resources to identify and remediate CI/CD risks, malicious packages, and software composition analysis (SCA) findings:

* [cicd-risks](risk-and-remediation/cicd-risks "mention")
* [malicious-packages](risk-and-remediation/malicious-packages "mention")
* [software-composition-analysis-sca-scanners](risk-and-remediation/software-composition-analysis-sca-scanners "mention")

## Supply Chain Security issues by SDLC stage

The Supply Chain Security **Issues** page collects every supply chain issue detected by Application Security, including CI/CD risks, malicious packages, vulnerabilities, license issues, and operational risk, and organizes them by the stage of the software development lifecycle (SDLC) where the risk enters your delivery chain. Use the page to triage risk at the stage your team owns and to route remediation to the owners of that stage.

**Scope:** The **Issues** page shows supply chain issues detected by Application Security only. Cloud workload and runtime issues do not appear here. Policies that create or block these issues are managed under **Policy Management**.

**Open the Issues page**

1. Go to **Modules > Supply Chain Security**.
2. In the Supply Chain Security navigation, expand **Issues**.
3. Select **All**, **Development**, **Source**, **Build**, **Deploy**, or **Dependencies**.

The same six choices appear as tabs above the issues table, so you can switch stages without returning to the navigation.

**Choose a stage**

Each stage is the same page with a fixed SDLC stage filter applied. The widgets, filters, toolbar, and actions are identical on every stage. Only the issues in scope change. The detection rule sets the stage of an issue. You do not assign it.

| Stage            | Shows                                                                                                    | Use when                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Development**  | CI/CD risk issues in the Development stage                                                               | You review risk introduced before code reaches the source repository |
| **Source**       | CI/CD risk issues in the Source stage                                                                    | You harden version control systems and repositories                  |
| **Build**        | CI/CD risk issues in the Build stage                                                                     | You harden pipelines and build systems                               |
| **Deploy**       | CI/CD risk issues in the Deploy stage                                                                    | You review risk between build output and deployment                  |
| **Dependencies** | Open source dependency issues: vulnerabilities, malicious packages, license issues, and operational risk | You manage third-party package risk                                  |
| **All**          | Every issue from the five stages                                                                         | You need a cross-stage view of the full backlog                      |
