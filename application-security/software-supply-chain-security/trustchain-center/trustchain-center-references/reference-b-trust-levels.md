---
description: How Trust Scores map to trust levels.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Trust levels

Trust levels band the numeric Trust Score for reporting and filtering. Trust Scores run from 0 to 100, and a higher score indicates a more trustworthy artifact.

| Trust level | Score range         | What the band indicates                                                    | Recommended response                                                                                                                         |
| ----------- | ------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Very high   | Above 95, up to 100 | The supply chain that produced the artifact carries minimal detected risk. | No action. Use this population as the reference point for what the environment achieves when the build path is clean.                        |
| High        | Above 75, up to 95  | Strong posture with limited detected risk.                                 | Monitor. Address findings on these artifacts through the normal remediation cadence rather than as exceptions.                               |
| Medium      | Above 50, up to 75  | Material risk is present and warrants planned remediation.                 | Plan work. Open Trust Factors to establish whether the risk is dependency risk or pipeline configuration risk, and route accordingly.        |
| Low         | 50 or below         | Substantial risk.                                                          | Treat as a priority. Where a Low artifact is deployed to runtime, assess the artifact before the next release rather than in the next cycle. |
| N/A         | No score            | No Trust Score is calculated for the artifact.                             | Establish code-to-cloud traceability. This is a coverage activity, not a remediation activity.                                               |

No trust level threshold is enforced by the product. Trustchain Center does not block, gate, or alert on a band, and the bands carry no default policy. Where a threshold is needed — for example, a minimum band for artifacts promoted to production — set the threshold as a governance decision and record the decision outside the dashboard. The bands rank artifacts against each other; the bands do not state what is acceptable.

Read the band boundaries before claiming a trend. A score moving from 74 to 76 crosses from Medium into High and represents a smaller absolute change than a move from 76 to 89 that stays inside a single band.

Note: The Very high boundary is above 95. The [Artifact Trust Score user guide](http://artifact-trust-score-user-guide.md) states an earlier boundary of 90; use the boundaries in this table. A band count taken under the earlier boundary is not comparable with a current one: an artifact scoring above 90 and up to 95 moved from Very high to High without any change to the artifact.

Note: The band boundaries are set by the platform and are not configurable from Trustchain Center. Certain conditions, including a malicious package, force an artifact score to zero regardless of other factors. For those conditions and the full scoring model, see the [Artifact Trust Score user guide](http://artifact-trust-score-user-guide.md).

<br>
