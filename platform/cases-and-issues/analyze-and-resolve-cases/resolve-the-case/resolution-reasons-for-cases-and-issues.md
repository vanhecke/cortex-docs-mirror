# Resolution reasons for cases and issues
> Select resolution reasons for resolved cases and issues.
Applies to: CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../../detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues.md`; XSIAM `../../../detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues~xsiam.md`
src: cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues

When you resolve a case or issue, you must also specify a resolution reason. The following table describes the resolution reasons for selection.

| Resolution reason | Description |
|---|---|
| Resolved - True Positive | The case or issue was correctly identified by Cortex as a real threat, and the case was successfully handled and resolved. **Note** Cases and issues resolved as True Positive and False Positive help Cortex to identify real threats in your environment by comparing future cases and associated issues to the resolved cases. Therefore, the handling and scoring of future cases is affected by these resolutions. |
| Resolved - False Positive | The case or issue is not a real threat. **Note** Cases and issues resolved as True Positive and False Positive help Cortex to identify real threats in your environment by comparing future cases and associated issues to the resolved cases. Therefore, the handling and scoring of future cases is affected by these resolutions. |
| Resolved - Security Testing | The case or issue is related to security testing or simulation activity, such as a BAS, pentest, or red team activity. |
| Resolved - Known Issue | The case or issue is related to an existing issue or an issue that is already being handled. |
| Resolved - Duplicate Case | The case or issue is a duplicate of another case. |
| Resolved - Risk Accepted | The case or issue is related to a known mitigation or impact. |
