---
description: Monitor Code-to-Cloud lineage and coverage from ASPM Command Center.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# C2C in ASPM Command Center

The ASPM Command Center consumes the lineage signal at the executive level, receiving a propagation of code-side lineage statistics for organization-wide posture review. Each measurement is reported at the organization scope and respects the same RBAC and SBAC restrictions as the Coverage dashboard.

Use the Command Center when the audience is leadership tracking lineage maturity as a program metric, rather than a practitioner closing individual gaps.

| Measurement                          | Source view                 | Definition                                                                                                               |
| ------------------------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Onboarded repositories               | Code-2-Cloud artifact       | Count of VCS repositories onboarded to Cortex Cloud and eligible for tracing.                                            |
| Overall repositories                 | Code-2-Cloud artifact       | Count of all VCS repositories discovered, including those not yet onboarded                                              |
| Repositories that reached registries | Code-2-Cloud artifact       | Onboarded repositories whose lineage reaches at least one container registry image (`Code-2-Cloud IN (DEPLOY, RUNTIME)`) |
| Repositories that reached runtime    | Code-2-Cloud artifact       | Onboarded repositories whose lineage reaches at least one runtime artifact (`Code-2-Cloud = RUNTIME`)                    |
| IaC resources                        | Code-2-Cloud infrastructure | Count of all IaC resources discovered by the IaC scanners across onboarded repositories                                  |
| IaC resources that reached runtime   | Code-2-Cloud infrastructure | IaC resources whose YOR tag matches a discovered runtime cloud asset (`Code-2-Cloud = RUNTIME`)                          |

For information on the ASPM Command Center, refer to [ASPM Command Center](https://app.gitbook.com/s/8Z0RLJ1BFF5TQL8VtUeK/application-security-posture-management-aspm/aspm-command-center).
