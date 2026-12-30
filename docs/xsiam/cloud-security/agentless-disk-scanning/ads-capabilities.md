# ADS capabilities

Path: Cortex XSIAM Documentation > Cloud Security > Agentless disk scanning > ADS capabilities
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/agentless-disk-scanning/ads-capabilities
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/agentless-disk-scanning/agentless-disk-scanning/ads-capabilities
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/agentless-disk-scanning/agentless-disk-scanning/ads-capabilities
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Learn about the security checks and deployment capabilities of Agentless disk scanning.

ADS provides the following capabilities:

| Capability | Description |
| --- | --- |
| Agentless scanning | Requires no agent installation or configuration changes on your VMs. Once ADS is enabled during cloud account onboarding to Cortex Cloud, it scans VM disk snapshots without affecting running workloads. |
| Software bill of materials (SBOM) | Creates an inventory of the operating system packages and application libraries installed on each disk. |
| Vulnerability assessment | Finds known vulnerabilities in the installed software and prioritizes them by severity and risk. |
| Compliance checks | Checks operating system settings against CIS Benchmarks. |
| Secrets detection | Finds exposed credentials on the disk, such as API keys, passwords, tokens and private keys. |
| Malware detection | Finds malicious and suspicious files on the disk. |
| VM disk and VM image coverage | Scans running VMs, stopped VMs and VM images on all supported cloud providers. |
| Agentless File Integrity Monitoring (FIM) | Detects and reports unauthorized or unexpected creation, modification, or deletion of important files and directories on cloud VMs without requiring agent installation. |
