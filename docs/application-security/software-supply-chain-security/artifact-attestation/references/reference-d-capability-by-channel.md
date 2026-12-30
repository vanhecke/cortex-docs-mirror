# Reference D: Capability by channel

Path: Cortex Cloud Application Security > Software supply chain security > Artifact attestation > References > Reference D: Capability by channel
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/artifact-attestation/references/reference-d-capability-by-channel
Products: cortex-cloud, appsec
Summary: Which attestation tasks are performed in the CLI, console, API, and scans.
Signing and verification are performed by the Cortex CLI, in a pipeline or on a workstation. Key registration is performed in the Console or through the public API. Detection is performed by Cortex Cloud during scans.

**Generate a key pair**
- Console: ✗
- API: ✗
- CLI: Cosign
- IDE: ✗
- Terraform: ✗

**Validate a key before registering**
- Console: ✗
- API: ✓
- CLI: ✗
- IDE: ✗
- Terraform: ✗

**Register, rotate, and delete public keys**
- Console: ✓
- API: ✓
- CLI: ✗
- IDE: ✗
- Terraform: ✗

**Sign an artifact**
- Console: ✗
- API: ✗
- CLI: ✓
- IDE: ✗
- Terraform: ✗

**Verify a signature or attestation**
- Console: ✗
- API: ✗
- CLI: ✓
- IDE: ✗
- Terraform: ✗

**Detect unsigned and failed-signing pipelines**
- Console: Platform
- API: ✗
- CLI: ✗
- IDE: ✗
- Terraform: ✗

**Review attestation issues**
- Console: ✓
- API: ✗
- CLI: ✗
- IDE: ✗
- Terraform: ✗

**Query which pipelines sign**
- Console: ✗
- API: ✓
- CLI: ✗
- IDE: ✗
- Terraform: ✗

Note: "Platform" indicates detection performed automatically by Cortex Cloud during scans. "Cosign" indicates the open-source Sigstore tool, which generates the key pair; the Cortex CLI consumes the key but does not create it.
