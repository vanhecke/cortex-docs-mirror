---
description: >-
  Prove that container images were built by your pipeline and reached your
  registry unmodified.
tags:
  - cortex-cloud
  - appsec
---

# Artifact attestation

Artifact attestation delivers continuous, observable supply chain security by cryptographically proving your container images were built by your pipeline and reached your registry unmodified. By enforcing signed build provenance, Cortex Cloud automatically identifies unverified or compromised artifacts, allowing you to instantly detect and remediate pipelines failing to meet integrity standards.

Currently, only container image artifacts are supported.

#### Core value and deliverables

* **End-to-end visibility**: Continuous tracking of build signatures and provenance across all pipelines, with automatic flagging of non-compliant artifacts
* **Regulatory compliance**: Satisfies mandatory supply chain frameworks, fulfilling requirements for **SLSA Level 2+**, **NIST SSDF (SP 800-218)**, and **US Executive Order 14028**

## Prerequisites

Artifact attestation requires both universal baseline prerequisites and specific requirements for your chosen deployment channel.

#### Universal prerequisites

| Prerequisite                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cortex Cloud license                       | An active Cortex Cloud license and an Application Security add-on                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Cortex CLI                                 | Required to sign and verify. The pipeline downloads the Cortex CLI at build time. Refer to [Cortex CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cli) for download procedure and installation options                                                                                                                                                                                                                                                                                                                |
| Cortex Cloud API API Key, ID, and Base URL | Required by the pipeline to download the Cortex CLI and to authenticate to the tenant. Generate and retrieve all required values from **Settings > Configurations > API Keys** in the Cortex Cloud console: a **Standard** API key, (with the CLI and AppSec Admin roles assigned) , the **API Key ID**, and copy the API Base URL, in the form https://api-\<TENANT\_FQDN>. See [Manage API keys](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/deployment-steps-and-checklist/manage-api-keys "mention") |
| RBAC: AppSec Admin                         | Required to register a public key in the tenant or through the API                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Cosign                                     | Required to generate the key pair. Cosign is the open-source signing tool from the [Sigstore](https://www.sigstore.dev/) project. See the [Cosign installation instructions](https://docs.sigstore.dev/cosign/system_config/installation/). Generate the pair with `cosign generate-key-pair` — the command writes a private key and a public key file, and only the public key file is uploaded                                                                                                                                  |
| A supported key type                       | Cortex Cloud accepts Cosign **ED25519** and **ECDSA** public keys. ECDSA keys must use the **P-256** curve                                                                                                                                                                                                                                                                                                                                                                                                                        |
| A conforming key file                      | When uploading in the tenant, the public key file must use the `.pub` extension and must be 4 KB or smaller. The cosign `generate-key-pair` command produces a conforming file by default                                                                                                                                                                                                                                                                                                                                         |
| Your organizational rotation interval      | <p>Registration requires a rotation period, and the interval is a policy decision rather than a per-key preference. See <a data-mention href="artifact-attestation/references/reference-a-artifact-attestation-security-model">reference-a-artifact-attestation-security-model</a></p><p><br></p>                                                                                                                                                                                                                                 |

#### Additional prerequisites for signing in a pipeline

| Prerequisite         | Description                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| A container registry | The pipeline must be able to push images and write signature artifacts alongside them                       |
| CI/CD onboarding     | The pipeline must be onboarded to Cortex Cloud for attestation detections to be raised against the pipeline |

#### Additional prerequisites for managing keys via the API

| Prerequisite      | Description                                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Read permissions  | Any one of `asset_management` or `ci_tool_view`, for validate, check-existence, list, get, and pipeline-query operations |
| Write permissions | Any one of `asset_management_action` or `ci_tool_edit`, for add, update, and delete operations                           |

**Note**: A 403 on any step in this manual is a permissions failure, not a malformed request.

## Core achievements

Artifact attestation is structured proactive-first — establishing signing precedes detecting its absence.

* **Provenance at build time (proactive)**: The pipeline signs each artifact by digest and publishes a SLSA provenance statement, producing tamper-evident build evidence at the earliest point the artifact exists
* **Trust anchoring (proactive)**: Registering the public key declares which signers the organization recognizes, so a valid signature from an unrecognized key is not mistaken for a trusted one
* **Signing-gap detection (reactive)**: Cortex Cloud identifies pipelines that push artifacts to a registry without signing them
* **Signing-failure detection (reactive)**: Cortex Cloud identifies pipelines where a signing operation was attempted and failed, a state that otherwise passes silently in a green build
* **Unscanned-signing detection (reactive)**: Cortex Cloud identifies pipelines that sign images without scanning them first, so the signature carries no scan evidence

## The trust model

Cortex Cloud artifact attestation provides supply chain security by cryptographically proving that container images were built by an authorized pipeline and reached the registry unmodified. It operates on two primary mechanisms:

* **Proactive signing and trust anchoring**: Pipelines sign container images by digest upon registry push, anchored by public keys registered in Cortex Cloud
* **Reactive detection**: Automated static and dynamic scans continuously monitor pipelines to flag unsigned image pushes, images signed without a prior scan, or runtime signing failures

For a detailed explanation of the underlying trust model, refer to [reference-a-artifact-attestation-security-model](artifact-attestation/references/reference-a-artifact-attestation-security-model "mention").

## Attestation workflows

Deploy end-to-end artifact attestation by cryptographically proving container image integrity from build to deployment. Because feature support varies by task, executing a complete workflow requires a **multi-interface approach** using the Cortex tenant (UI), the Attestation API (programmatic), and CortexCLI/Cosign (CLI). See [artifact-attestation-workflow](artifact-attestation/artifact-attestation-workflow "mention").

## Monitoring and troubleshooting

To run regular health checks, troubleshoot pipeline signing issues, and monitor key expiration states, see [reference-c-monitoring-and-troubleshooting-guide](artifact-attestation/references/reference-c-monitoring-and-troubleshooting-guide "mention").

## Where to go next

* [Artifact attestation workflow user guide](artifact-attestation/artifact-attestation-workflow): Generate a key pair, configure a pipeline to sign, sign and verify with the Cortex CLI, confirm the registry artifacts, and review the resulting detections
* [Register public keys](../settings/supply-chain-security-settings): Register, rotate, and delete keys
* [Attestation settings](../settings/supply-chain-security-settings): Manage attestation signing keys and audit signing adoption programmatically

For detailed artifact attestation information, see [References](artifact-attestation/references).
