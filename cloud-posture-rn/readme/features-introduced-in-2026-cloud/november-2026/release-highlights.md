---
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Release Highlights

The following are the key highlights for this release.

### General

| FEATURE                                       | DESCRIPTION                                                                                                                                                                                                                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Introducing SaaS Security                     | Extend cloud security across SaaS configuration, data, identity and AI with support for \~ 100 applications spanning data classification, identity governance, AI agent security and threat detection and response.                                                        |
| Security Initiatives                          | Set and track security goals aligned to business outcomes, with recommended initiatives based on posture and finding trends to help teams prioritize remediation beyond simply addressing the highest-priority alerts.                                                     |
| Cloud Optimized Agent                         | A lightweight eBPF Cortex agent designed specifically for Linux cloud workloads and Kubernetes deployments.                                                                                                                                                                |
| Azure Container Apps Support                  | Extend vulnerability management, compliance, runtime drift detection and real-time protection to Azure Container Apps.                                                                                                                                                     |
| Unified Identity Security Dashboard           | Connect identity posture risk with real-time ITDR signals across cloud, SaaS and on-premises environments to identify and investigate risky human identities, non-human identities and AI agents from one view.                                                            |
| DLP Harmonization                             | Ingest and normalize policies from first- and third-party DLP vendors into a unified inventory for easier analysis of policy coverage across supported integrations, starting with Cortex Endpoint DLP and Microsoft Purview.                                              |
| Expanded AI Security for AWS and GCP          | Secure more of the AI ecosystem with coverage for AWS Bedrock AgentCore, AWS SageMaker, and GCP Gemini Enterprise Agent Platform, including visibility and risk detection across agents, datasets, identities, MCP servers, and supporting AI infrastructure.              |
| Fix-Oriented Vulnerability Policies           | Turn vulnerability findings into more manageable remediation tasks. New policies aggregate CVEs that can be resolved with the same fix into a single issue, reducing ticket volume and helping teams systematically remediate more effectively. Available as a limited GA. |
| Agentless File Integrity Monitoring           | Detect unauthorized changes to system files, binaries and configurations across cloud workloads without deploying agents.                                                                                                                                                  |
| Support for IBM Cloud                         | Extend continuous posture management, automated compliance and risk detection across IBM Cloud for unified multi-cloud security.                                                                                                                                           |
| Kubernetes Advanced Admission Security Policy | Prevent risky Kubernetes deployments that are associated with active threats with Admission Controller security policies infused by Unit42 threat research.                                                                                                                |

### Application Security

| FEATURE                                         | DESCRIPTION                                                                                                                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ensure Only Trusted Software Reaches Production | Evaluate artifact trust across the SDLC with the new Supply Chain Security Dashboard and Artifact Attestation, enabling teams to sign and verify software artifacts for integrity and provenance. |
| Native Integrations with Claude Code and Cursor | Start secure by embedding code scanning directly into AI-assisted development through the Cortex Cloud MCP Server to prevent insecure code generation.                                            |
| Discover and Assess MCP Risk                    | Identify MCP servers across your environment and analyze associated risks to improve visibility into AI development infrastructure.                                                               |
| Prioritize Reachable Open-Source Risk           | Cut through CVE noise by identifying which vulnerable packages and functions are actually reachable, helping teams focus remediation on the risks that matter most.                               |
| Expanded AppSec Ecosystem                       | Seamlessly ingest GitHub Advanced Security SAST and SCA findings into Cortex Cloud to centralize visibility, improve prioritization and prevention without disrupting development workflows.      |
