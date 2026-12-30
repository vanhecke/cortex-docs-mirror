# Supported frameworks and languages

Path: Cortex Cloud Application Security > Code Security > Code Security scanners > Infrastructure as Code (IaC) misconfiguration scanner > Supported frameworks and languages
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/code-security-scanners/infrastructure-as-code-iac-misconfiguration-scanner/supported-frameworks-and-languages
Products: cortex-cloud, appsec
Summary: Supported infrastructure-as-code frameworks for IaC misconfiguration scanning.
Cortex Cloud Application Security supports the following infrastructure-as-code (IaC) frameworks.

|  |  |  |
| --- | --- | --- |
| Ansible | Dockerfile | openAPI |
| ARM | Helm\* | OpenTofu |
| Bicep | Kubernetes | Terraform |
| CloudFormation | Kustomize\* | Terraform Plan |

### Supported versions and dependencies

* **Helm\*:** Requires Helm **v3.x** or **v4.x**
* **Kustomize\*:** Requires either `kubectl` **v1.14 (or later)**, or any version of a standalone `kustomize` binary
