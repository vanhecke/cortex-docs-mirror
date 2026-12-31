# Step 4: Attestation governance and posture auditing (compliance oversight)
> Monitor signing adoption, audit key health, and triage unsigned artifacts.
Applies to: APPSEC
src: application-security/software-supply-chain-security/artifact-attestation/artifact-attestation-workflow/step-4-attestation-governance-and-posture-auditing-compliance-oversight

Monitor tenant-wide signing adoption, audit key health, configure escalation policies, and triage unsigned artifacts.

**Frequency:** Review this posture weekly or monthly.

### Step 4.1: Audit pipeline adoption

Review which automated pipelines actively perform signing operations.

**✅ Option A: UI (tenant)**
Review the **Findings** tab or **Issues** dashboards under **Application Security** to trace pipeline coverage.

**✅ Option B: API (programmatic)**
**Query pipelines with active signing configurations**:

```bash
curl -s -X POST "$BASE/pipelines-with-signing" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d '{ "limit": 50, "offset": 0 }'
```

**Note**: This endpoint identifies pipelines that sign. It does not report signing success. Check for an open `APPSEC-ATTEST-1` issue to identify failed signing operations. Results are ordered by `pipelineId`, so paging is stable.

**List the keys that verify a specific 64-character pipeline identifier**:

```bash
curl -s -X POST "$BASE/verify-keys-for-pipeline" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d '{ "pipelineId": "a547c8b1e42974b2488843102e849088c3409d1b80355e35d21cfd1fc15df..." }'
```

**✅ Option C: CLI (CortexCLI)**
Dump and inspect all active keys and their derived status to locate expired keys:

```bash
cortexcli attest view-keys | jq '.[] | {keyName, keyStatus, registrationTS}'
```

**Note:**
This reports key hygiene, not signing coverage. A tenant with entirely healthy keys can still have pipelines that never sign. Use **Option B: API (programmatic)** for coverage.

### Step 4.2: Audit key status inventory

Audit keys in `rotation-due` or `expired` status. Start the key-maintenance workflow when required.

**Note:**
Key health does not measure signing coverage. Pipelines can remain unsigned when every registered key is healthy.

**✅ Option A: UI (tenant)**
Navigate to **Settings** → **Configuration** → **Supply Chain Security** → **Attestation**. Review the **Status** column in the public key registry.

**✅ Option B: API (programmatic)**
Query the public key inventory and filter for keys requiring rotation:

```bash
curl -s "$BASE/public-key/list" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  | jq '[.[] | select(.keyStatus == "rotation-due" or .keyStatus == "expired")]'
```

**✅ Option C: CLI (CortexCLI)**
Query the registered keys list using the CLI setting module:

```bash
cortexcli attest view-keys | jq '[.[] | select(.keyStatus == "expired")]'
```

### Step 4.3: Configure governance policies

Configure central policies that report attestation violations as prioritized developer issues.

**Warning:**
Attestation findings do not support policy exceptions. The out-of-the-box **Attestation — Report High/Critical as Issues** policy is disabled by default. Enable it before relying on it as a control.

**✅ Option A: UI (tenant)**
1. Navigate to **Modules** → **Supply Chain Security** → **Policies**.
2. Select **+ New Policy**.
3. On **General**, select **CI/CD configuration scanner**, enter a policy name, and select **Next**.
4. On **Conditions**, select **Attestation** as the finding type. Add filters, such as severity, when needed. See [reference-a-ci-cd-policy-condition-attributes](../../governance-and-enforcement/cicd-policies/reference-a-ci-cd-policy-condition-attributes.md).
5. On **Scope**, select an asset group or apply filters. Leave the scope empty to cover every asset in your granted scope. See [reference-b-scope-asset-types](../../governance-and-enforcement/cicd-policies/reference-b-scope-asset-types.md)
6. On **Triggers and Actions**, select **Periodic scan** and **Create a new issue**. Optionally override the created issue severity.
7. On **Exceptions**, select exception rules to exclude specific findings from this policy's action.
8. Review the policy and save it.

**Limitation**: You can combine **Attestation** with **CI/CD Risks**. **Do not** combine it with code or image finding types. The tenant rejects that combination when you save.

See [create-a-policy](../../../application-security-posture-management-aspm/unified-application-security-policies/tenant-ui-workflow/create-a-policy.md) for details on creating policies.

**❌ Option B: API (programmatic)**
**Not supported**. Configure attestation policies through the tenant.

**❌ Option C: CLI (CortexCLI)**
**Not supported**. Manage attestation policies through the tenant.

### Step 4.4: Triage unsigned image detections

Triage findings generated by unsigned artifact pushes or failed pipeline signing executions.

**✅ Option A: UI (tenant)**
1. Navigate to **Modules** → **Supply Chain Security** → **All Issues** → **Findings**.
2. Filter for `APPSEC-ATTEST-5`.
3. Review unsigned-artifact and failed-attestation findings.
4. Assign remediation to the pipeline owner and track the finding to closure.

**❌ Option B: API (programmatic)**
**Not supported**. Triage is managed in the tenant.

**❌ Option C: CLI (CortexCLI)**
**Not supported**. Triage and assignment are managed in the tenant.
