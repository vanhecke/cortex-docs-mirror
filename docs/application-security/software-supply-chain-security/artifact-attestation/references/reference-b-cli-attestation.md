# Reference B: CLI Attestation

Path: Cortex Cloud Application Security > Software supply chain security > Artifact attestation > References > Reference B: CLI Attestation
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/artifact-attestation/references/reference-b-cli-attestation
Products: cortex-cloud, appsec
Summary: Where to find Cortex CLI attestation commands.
cortexCLI scans Workloads, APIs and Code. For details see the[ CLI documentation](https://docs-cortex.paloaltonetworks.com/r/Cortex-XDR/Cortex-XDR-5.x-Documentation/Cortex-CLI).

#### How to get started

* Authentication: Authenticate using API keys. Set $CORTEX_API_BASE_URL, $CORTEX_API_KEY, and $CORTEX_API_KEY_ID, or use cortex.env / cortex.yaml
* Usage: Scan locally or integrate to your CI tool.

#### Global Options

To learn more about CortexCLI global options use cortexcli --help. This is mostly relevant for manual auth setup, proxy setup, log level and support.

#### Available modules

To learn more about each CortexCLI module, use the --help option (such as cortexcli code scan --help or cortexcli image scan --help).

* cortexcli code scan: Enables code scanning for IaC, SCA, Secrets, License and Package Integrity.
* Example (no upload): cortexcli code scan -d ./ -u no-upload
* cortexcli code pre-commit: Allows you to run secret scan locally before changes are committed.
* Example: cortexcli code pre-commit install --mode local
* cortexcli code pre-receive: Allows you to run on the remote server before changes are pushed.
* cortexcli image scan: Enables image scanning for Malware, Secrets and Vulnerabilities. In an attestation pipeline, run it before cortexcli attest sign
* Example (no upload): cortexcli image scan \<image name>
* cortexcli image sbom: Enables image SBOM export for archived images.
* Example (no upload): cortexcli image sbom \<image name>
* cortexcli api scan: Enables api scanning.

### Support

Use cortexcli --support options to output the debug logs.

#### Supply Chain Attestation Commands (cortexcli attest)

Usage cortexcli attest command \[command options]

Commands

* setting: Manage attestation signing keys
* view-keys: View registered keys as JSON (all keys, or one via --public-key-name)
* sign: Sign a container image and generate a SLSA provenance attestation. Run cortexcli image scan on the image before sign in the same pipeline. A pipeline that signs without scanning raises APPSEC-ATTEST-2, and a pipeline with no sign step raises APPSEC-ATTEST-5
* attach: Publish a signature and attestation produced earlier by attest sign --upload=false
* verify: Verify an image's signature against a public key
* verify-attestation: Verify an image's attestation and extract its predicate
* help, h: Shows a list of commands or help for one command

Each sign, attach, verify, and verify-attestation run prints a one-line JSON status report to the build log. Cortex Cloud reads the sign report from the log: a failed signing operation, or a signing run refused because the scan check failed, raises APPSEC-ATTEST-1. A failed sign returns a non-zero exit status, so a pipeline step can fail the build on it.

#### Attestation settings (cortexcli attest setting)

Usage: cortexcli attest setting command \[command options]

Commands

* register-key: Register a new cosign public key with the tenant
* delete-key: Remove a registered key from the tenant
* update-key: Rotate a key in place by replacing its public key value
* set-rotation-days: Set the rotation reminder period for a key
* help, h: Shows a list of commands or help for one command

#### Register Key (cortexcli attest setting register-key)

Usage: cortexcli attest setting register-key \[command options]

Options:

* \--public-key-name value: Customer-chosen friendly name for the key (unique per tenant)
* \--public-key-value value: Path to the PEM public key file, given as @\<path>
* \--help, -h: Show help
