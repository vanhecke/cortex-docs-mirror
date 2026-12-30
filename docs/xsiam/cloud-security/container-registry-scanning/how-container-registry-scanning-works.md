# How Container Registry Scanning Works

Path: Cortex XSIAM Documentation > Cloud Security > Registry scanning > How Container Registry Scanning Works
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/container-registry-scanning/how-container-registry-scanning-works
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/registry-scanning/registry-scanning/how-container-registry-scanning-works
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/registry-scanning/registry-scanning/how-container-registry-scanning-works
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM discovers, scans, and evaluates container images in onboarded registries to identify and continuously monitor security risks.

Container Registry Scanning continuously monitors container images in your onboarded registries for security risks. After you onboard a registry, Cortex XSIAM automatically discovers new and updated images, scans them, and evaluates the results against the latest threat intelligence.

The process of container registry scanning consists of three key phases:

1. **Discovery**: The connector automatically discovers registries, repositories, and image tags across the onboarded account.
2. **Scanning**: The connector scans newly discovered or updated images and extracts software bills of materials (SBOMs), secrets, and malware indicators. To reduce bandwidth and compute usage, the connector scans immutable container images only once. The connector rescans an image if the scanning engines are updated or if the previous scan failed.
3. **Evaluation**: Extracted artifact metadata is evaluated against current threat intelligence to identify vulnerabilities, secrets, and malware. Findings and risk scores are re-evaluated dynamically whenever new CVE data is published, without needing to re-download or rescan the container image.
