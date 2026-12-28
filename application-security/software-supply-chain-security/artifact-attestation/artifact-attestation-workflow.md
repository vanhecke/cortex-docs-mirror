---
description: >-
  Set up artifact attestation from key registration to build-time signing and
  auditing.
tags:
  - cortex-cloud
  - appsec
---

# Artifact attestation workflow

Deploy end-to-end artifact attestation by cryptographically proving container image integrity from build to deployment. Because feature support varies by task, executing a complete workflow requires a multi-interface approach using the Cortex tenant (UI), the Attestation API (programmatic), and CortexCLI/Cosign (CLI). Consult the capability matrix below to determine which interface is required for your current step before execution.

### Workflow map

The following workflow map illustrates how an artifact moves across the operational stages and shows which tools are responsible at each stage:

```mermaid
flowchart TD
    subgraph S1["Step 1: Trust onboarding"]
        A[Generate key pair<br/><b>Cosign CLI</b>] --> B[Pre-validate and register key<br/><b>API / Console UI / CortexCLI</b>]
    end

    subgraph S2["Step 2: Key maintenance"]
        B -.-> F[Monitor key expiration and rotate<br/><b>API / Console UI / CortexCLI</b>]
    end

    subgraph S3["Step 3: Build-time execution"]
        B --> C[Configure runner secrets<br/><b>CI/CD Vault</b>]
        C --> D[Build, push, and sign digest<br/><b>CortexCLI</b>]
        D --> E[Verify signature and provenance<br/><b>CortexCLI / Console UI</b>]
    end

    subgraph S4["Step 4: Governance and auditing"]
        E -.-> G[Configure policies and triage issues<br/><b>Cortex tenant UI</b>]
    end
```

### Select the optimal channel for each operational task

Use this matrix to identify the supported channel for each workflow step.

<details>

<summary>View the capability matrix</summary>

| Workflow and step                       | Option A: UI / tenant   | Option B: API (programmatic) | Option C: CLI (CortexCLI/Cosign) |
| --------------------------------------- | ----------------------- | ---------------------------- | -------------------------------- |
| Workflow 1: Trust onboarding            | <p><br></p>             | <p><br></p>                  | <p><br></p>                      |
| Step 1.1: Generate key pair             | ❌ Not supported         | ❌ Not supported              | ✅ Supported (Cosign CLI)         |
| Step 1.2: Inspect fingerprint           | ✅ Visual display        | ✅ Metadata payload           | ✅ Local shell (OpenSSL)          |
| Step 1.3: Pre-validate key type         | ❌ Not supported         | ✅ Endpoint validation        | ❌ Not supported                  |
| Step 1.4: Check name availability       | ✅ Visual table          | ✅ Query availability         | ✅ View JSON output               |
| Step 1.5: Register public key           | ✅ Register Wizard       | ✅ POST request               | ✅ Register-key command           |
| Workflow 2: Key maintenance             | <p><br></p>             | <p><br></p>                  | <p><br></p>                      |
| Step 2.1: View key metadata             | ✅ Interactive Dashboard | ✅ GET request                | ✅ View-keys command              |
| Step 2.2: Modify rotation policy        | ✅ Edit Wizard           | ✅ POST request               | ✅ Set-rotation-days command      |
| Step 2.3: Rotate public key             | ✅ Edit Wizard           | ✅ POST request               | ✅ Update-key command             |
| Step 2.4: Soft-delete key               | ✅ Row Action Delete     | ✅ DELETE request             | ✅ Delete-key command             |
| Workflow 3: Build-time execution        | <p><br></p>             | <p><br></p>                  | <p><br></p>                      |
| Step 3.1: Configure pipeline secrets    | ❌ Not supported         | ❌ Not supported              | ✅ CI/CD Secret Vault             |
| Step 3.2: Build and push image          | ❌ Not supported         | ❌ Not supported              | ✅ Docker / Runner Build          |
| Step 3.3: Sign artifact image digest    | ❌ Not supported         | ❌ Not supported              | ✅ Sign command                   |
| Step 3.4: Verify signature              | ✅ Findings Dashboard    | ❌ Not supported              | ✅ Verify command                 |
| Step 3.5: Verify attestation            | ✅ Policies and issues   | ❌ Not supported              | ✅ Verify-attestation command     |
| Workflow 4: Governance and auditing     | <p><br></p>             | <p><br></p>                  | <p><br></p>                      |
| Step 4.1: Audit pipeline adoption       | ✅ AppSec tenant         | ✅ /Pipelines-with-signing    | ✅ CLI key list filtering         |
| Step 4.2: Audit key status inventory    | ✅ Visual Table          | ✅ /List query                | ✅ View-keys command              |
| Step 4.3: Configure governance policies | ✅ Policies Wizard       | ❌ Not supported              | ❌ Not supported                  |
| Step 4.4: Triage unsigned detections    | ✅ Issues Dashboard      | ❌ Not supported              | ❌ Not supported                  |

</details>

### Workflow steps

* [Step 1: Trust onboarding (initial key setup and registration)](artifact-attestation-workflow/step-1-trust-onboarding-initial-key-setup-and-registration)
* [Step 2: Key maintenance and lifecycle](artifact-attestation-workflow/step-2-key-maintenance-and-lifecycle)
* [Step 3: Build-time signing and verification (CI/CD pipeline execution)](artifact-attestation-workflow/step-3-build-time-signing-and-verification-ci-cd-pipeline-execution)
* [Step 4: Attestation governance and posture auditing (compliance oversight)](artifact-attestation-workflow/step-4-attestation-governance-and-posture-auditing-compliance-oversight)
