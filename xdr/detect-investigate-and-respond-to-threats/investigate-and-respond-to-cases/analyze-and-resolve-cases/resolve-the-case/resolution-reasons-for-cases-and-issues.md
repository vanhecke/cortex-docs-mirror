---
description: Select resolution reasons for cases and issues.
tags:
  - cortex-xdr
---

# Resolution reasons for cases and issues

_Describes the resolution reasons for cases and issues._

When you resolve a case or issue, you must also specify a resolution reason. The following table describes the resolution reasons for selection.

<table><thead><tr><th width="188">Resolution reason</th><th>Description</th></tr></thead><tbody><tr><td>Resolved - True Positive</td><td><p>The case or issue was correctly identified by Cortex XDR as a real threat, and the case was successfully handled and resolved.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note:</strong></p><p>Cases and issues resolved as True Positive and False Positive help Cortex XDR to identify real threats in your environment by comparing future cases and associated issues to the resolved cases. Therefore, the handling and scoring of future cases is affected by these resolutions.</p></div></td></tr><tr><td>Resolved - False Positive</td><td><p>The case or issue is not a real threat.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note:</strong></p><p>Cases and issues resolved as True Positive and False Positive help Cortex XDR to identify real threats in your environment by comparing future cases and associated issues to the resolved cases. Therefore, the handling and scoring of future cases is affected by these resolutions.</p></div></td></tr><tr><td>Resolved - Security Testing</td><td>The case or issue is related to security testing or simulation activity, such as a BAS, pentest, or red team activity.</td></tr><tr><td>Resolved - Known Issue</td><td>The case or issue is related to an existing issue or an issue that is already being handled.</td></tr><tr><td>Resolved - Duplicate Case</td><td>The case or issue is a duplicate of another case.</td></tr><tr><td>Resolved - Risk Accepted</td><td>The case or issue is related to a known mitigation or impact.</td></tr></tbody></table>
