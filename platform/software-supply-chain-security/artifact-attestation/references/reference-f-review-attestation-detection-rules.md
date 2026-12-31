# Reference F: Review attestation detection rules
> What attestation detection rules detect, and what they do not.
Applies to: APPSEC
src: application-security/software-supply-chain-security/artifact-attestation/references/reference-f-review-attestation-detection-rules

A detection rule defines what the scanner looks for and the severity it assigns. Reviewing the attestation rules tells you what attestation detects — and, equally, what attestation does not detect.

#### Step 1: Open the rules

1. Navigate to **Modules > Supply Chain Security > Rules**.
2. Add a **Rule ID** filter with the value **APPSEC-ATTEST** to narrow the page to the attestation rules.

**Result**: Supply Chain Security Rules lists 11 attestation rules, `APPSEC-ATTEST-1` through `APPSEC-ATTEST-11.` Currently, three rules produce findings: `APPSEC-ATTEST-1`, `APPSEC-ATTEST-2`, and `APPSEC-ATTEST-5`.

See [reference-a-artifact-attestation-security-model](reference-a-artifact-attestation-security-model.md).

#### Step 2: Recognize what cannot be changed

The attestation rules are built-in and read-only. A custom attestation rule cannot be created, and the detections attestation produces cannot be extended by rule authoring.

Adjust what attestation reports through policy instead — see [artifact-attestation-workflow](../artifact-attestation-workflow.md)

**Result**: You know which attestation behavior is fixed and which is configurable.
