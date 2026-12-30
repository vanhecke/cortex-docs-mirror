# Cloud Workload Protection command line reference

Path: Cortex Cloud Runtime Security > Cortex CLI > Cortex CLI for Cloud Workload Protection > Cloud Workload Protection command line reference
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cli/cortex-cli-for-cloud-workload-protection/cloud-workload-protection-command-line-reference
Products: cortex-cloud-runtime, cortex-cloud
Summary: Reference Cloud Workload Protection commands and flags for image scans.
This reference guide documents the Cloud Workload Protection commands and flags for the Cortex CLI, including the structure of base commands and subcommands. Refer to [Cortex CLI common command line reference guide](../cortex-cli-common-command-line-reference-guide.md) for common flags that apply across all supported modules and global flags shared with Application Security.

| Command | Description |
| --- | --- |
| `--image scan` | Scans a container image archive |
| `--ci-pipeline-id value` | The CI pipeline identifier |
| `--ci-build-id value` | The CI build identifier |
| `--timeout value` | Timeout (in seconds) after which the scan will be terminated if it has not completed (default: 60) |
| `--output-format value` | Output format options: `human-readable`, `json` (default: human-readable) |
| `--archive-format value` | The image archive format options: `docker-archive`, `oci-archive` (default: docker-archive) |
| `--name value` | The name assigned to the image |
| `--docker-host <path>` | Specifies the path to the Docker socket |
| `--archive` | Specifies that the image scan should use an archive file |
