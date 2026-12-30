# CLI workflow

Path: Cortex Cloud Application Security > Software supply chain security > Supply Chain Attacks > CLI workflow
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/supply-chain-attacks/cli-workflow
Products: cortex-cloud, appsec
Summary: How the Cortex CLI enforces Block in CI policies for supply chain attacks.
The Cortex CLI does not provide a Supply Chain Attacks surface. The attack catalog, sidecar, and Block in CI action are tenant capabilities. The CLI is, however, the enforcement point for the policy that **Block in CI** generates: when the CLI performs the CI scan, the CLI evaluates findings against enabled policies, including the Block in CI policy that blocks the compromised package by name and version. A pipeline that attempts to introduce the blocked package is stopped at CI.

## References

For how the CLI evaluates and enforces policies, see the [CLI workflow in Unified Application Security Policies](../../application-security-posture-management-aspm/unified-application-security-policies/cortex-cli-workflow.md).

For the complete CLI reference, see Cortex CLI user guide.
