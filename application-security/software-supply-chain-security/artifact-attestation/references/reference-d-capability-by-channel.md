---
description: Which attestation tasks are performed in the CLI, console, API, and scans.
tags:
  - cortex-cloud
  - appsec
---

# Reference D: Capability by channel

Signing and verification are performed by the Cortex CLI, in a pipeline or on a workstation. Key registration is performed in the Console or through the public API. Detection is performed by Cortex Cloud during scans.

| Capability                                   | Console  | API | CLI    | IDE | Terraform |
| -------------------------------------------- | -------- | --- | ------ | --- | --------- |
| Generate a key pair                          | ✗        | ✗   | Cosign | ✗   | ✗         |
| Validate a key before registering            | ✗        | ✓   | ✗      | ✗   | ✗         |
| Register, rotate, and delete public keys     | ✓        | ✓   | ✗      | ✗   | ✗         |
| Sign an artifact                             | ✗        | ✗   | ✓      | ✗   | ✗         |
| Verify a signature or attestation            | ✗        | ✗   | ✓      | ✗   | ✗         |
| Detect unsigned and failed-signing pipelines | Platform | ✗   | ✗      | ✗   | ✗         |
| Review attestation issues                    | ✓        | ✗   | ✗      | ✗   | ✗         |
| Query which pipelines sign                   | ✗        | ✓   | ✗      | ✗   | ✗         |

Note: "Platform" indicates detection performed automatically by Cortex Cloud during scans. "Cosign" indicates the open-source Sigstore tool, which generates the key pair; the Cortex CLI consumes the key but does not create it.

<br>
