# Supported frameworks and languages
> Supported infrastructure-as-code frameworks for IaC misconfiguration scanning.
Applies to: APPSEC
Other versions: APPSEC `../../code-security-assets/infrastructure-as-code-iac-resources-as-assets/supported-frameworks-and-languages.md`
src: application-security/code-security/code-security-scanners/infrastructure-as-code-iac-misconfiguration-scanner/supported-frameworks-and-languages

Cortex Cloud Application Security supports the following infrastructure-as-code (IaC) frameworks.

| | | |
|---|---|---|
| Ansible | Dockerfile | openAPI |
| ARM | Helm\* | OpenTofu |
| Bicep | Kubernetes | Terraform |
| CloudFormation | Kustomize\* | Terraform Plan |

### Supported versions and dependencies

* **Helm\*:** Requires Helm **v3.x** or **v4.x**
* **Kustomize\*:** Requires either `kubectl` **v1.14 (or later)**, or any version of a standalone `kustomize` binary
