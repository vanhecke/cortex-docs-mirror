# Analytics Rules (ABIOCs)
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/analytics-rules-abiocs, xdr-api/cortex-platform/analytics-rules-abiocs, cortex-cloud-api/cortex-platform/analytics-rules-abiocs

APIs for managing analytics (ABIOC) detection rules

## Override analytics rule severities

[only XSIAM]

> Create a severity override for one or more severity variations of an analytics (ABIOC) detection rule.\
> \
> An analytics rule can raise alerts at more than one severity. Each distinct severity path through the rule is a severity variation, identified by its own variation ID. This endpoint sets an explicit severity for the variations you list, replacing the severity defined by the rule content.\
> \
> Override a severity to lower it for a rule that produces suspected false positives and reduce the number of issues raised, to raise it so that a specific behavior reliably generates issues, or to pin it so that the variation keeps your value regardless of later changes to the default.\
> \
> \- Send either every variation or only the variations you are changing. Variations you omit keep their existing override.\
> \- To override the base severity of the rule, use the \`global\_rule\_id\` value itself as a key in \`severities\_override\`.\
> \- Sending a variation with the severity that the rule content already defines resets that variation: the stored override is removed and the variation reverts to its default severity.\
> \- An override is immune to content updates. Default severities are maintained by content updates, but a variation that carries an override keeps the severity you set. A content update can therefore bring a default into line with an override you set earlier, in which case resetting that variation produces no change.\
> \- The rule identified by \`global\_rule\_id\` must be active and non-silent.\
> \- All overrides in a single request are applied as one transaction.\
> \
> \*\*Warning:\*\* Overriding the severity of a detection rule can prevent issues from being raised, or cause an excessive number of issues to be raised. Assess the effect of each override before you apply it.\
> \
> Validation failures are returned with HTTP 200 and \`reply.success\` set to \`false\`. Inspect \`reply.success\` rather than the status code to confirm that the override was applied.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

[only XDR]

> Create a severity override for one or more severity variations of an analytics (ABIOC) detection rule.\
> \
> An analytics rule can raise alerts at more than one severity. Each distinct severity path through the rule is a severity variation, identified by its own variation ID. This endpoint sets an explicit severity for the variations you list, replacing the severity defined by the rule content.\
> \
> Override a severity to lower it for a rule that produces suspected false positives and reduce the number of issues raised, to raise it so that a specific behavior reliably generates issues, or to pin it so that the variation keeps your value regardless of later changes to the default.\
> \
> \- Send either every variation or only the variations you are changing. Variations you omit keep their existing override.\
> \- To override the base severity of the rule, use the \`global\_rule\_id\` value itself as a key in \`severities\_override\`.\
> \- Sending a variation with the severity that the rule content already defines resets that variation: the stored override is removed and the variation reverts to its default severity.\
> \- An override is immune to content updates. Default severities are maintained by content updates, but a variation that carries an override keeps the severity you set. A content update can therefore bring a default into line with an override you set earlier, in which case resetting that variation produces no change.\
> \- The rule identified by \`global\_rule\_id\` must be active and non-silent.\
> \- All overrides in a single request are applied as one transaction.\
> \
> \*\*Warning:\*\* Overriding the severity of a detection rule can prevent issues from being raised, or cause an excessive number of issues to be raised. Assess the effect of each override before you apply it.\
> \
> Validation failures are returned with HTTP 200 and \`reply.success\` set to \`false\`. Inspect \`reply.success\` rather than the status code to confirm that the override was applied.\
> \
> \*\*Required license:\*\* Cortex XDR.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

[only CLOUD]

> Create a severity override for one or more severity variations of an analytics (ABIOC) detection rule.\
> \
> An analytics rule can raise alerts at more than one severity. Each distinct severity path through the rule is a severity variation, identified by its own variation ID. This endpoint sets an explicit severity for the variations you list, replacing the severity defined by the rule content.\
> \
> Override a severity to lower it for a rule that produces suspected false positives and reduce the number of issues raised, to raise it so that a specific behavior reliably generates issues, or to pin it so that the variation keeps your value regardless of later changes to the default.\
> \
> \- Send either every variation or only the variations you are changing. Variations you omit keep their existing override.\
> \- To override the base severity of the rule, use the \`global\_rule\_id\` value itself as a key in \`severities\_override\`.\
> \- Sending a variation with the severity that the rule content already defines resets that variation: the stored override is removed and the variation reverts to its default severity.\
> \- An override is immune to content updates. Default severities are maintained by content updates, but a variation that carries an override keeps the severity you set. A content update can therefore bring a default into line with an override you set earlier, in which case resetting that variation produces no change.\
> \- The rule identified by \`global\_rule\_id\` must be active and non-silent.\
> \- All overrides in a single request are applied as one transaction.\
> \
> \*\*Warning:\*\* Overriding the severity of a detection rule can prevent issues from being raised, or cause an excessive number of issues to be raised. Assess the effect of each override before you apply it.\
> \
> Validation failures are returned with HTTP 200 and \`reply.success\` set to \`false\`. Inspect \`reply.success\` rather than the status code to confirm that the override was applied.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.\
> \
> \*\*Required permission:\*\* Detections > Rules > View/Edit

[/only]

Server: `https://api-yourfqdn`

Tag `Analytics Rules (ABIOCs)`

**POST** `/public_api/v1/abioc/override` (post-public_api-v1-abioc-override)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `update_data` (object, required): Identifies the analytics rule to update and the severity overrides to apply to its variations.
  - `global_rule_id` (string, required): Global rule ID of the analytics rule to update. The rule must be active and non-silent.
  - `severities_override` (object, required): Maps each severity variation ID to the severity that variation must raise. Use the `global_rule_id` value as a key to override the base severity of the rule. A variation sent with the severity already defined by the rule content is reset to its default.
    - (any key: string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN): Severity that the variation must raise.
Responses:
- 200: OK. Inspect `reply.success` to confirm that the override was applied: validation failures are also returned with HTTP 200.
  - `reply` (object): Outcome of the override.
    - `reason` (string): Explanation of why the request was rejected. Returned only when `success` is `false`.
    - `success` (boolean): Whether the severity overrides were applied.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors. Also returned when no active non-silent analytics rule matches `global_rule_id`.
  - `reply`

[shared B0008]
