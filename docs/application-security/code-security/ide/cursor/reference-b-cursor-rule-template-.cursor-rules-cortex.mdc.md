# Reference B: Cursor rule template (.cursor/rules/cortex.mdc)

Path: Cortex Cloud Application Security > Code Security > IDE > Cursor > Reference B: Cursor rule template (.cursor/rules/cortex.mdc)
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/ide/cursor/reference-b-cursor-rule-template-.cursor-rules-cortex.mdc
Create `.cursor/rules/cortex.mdc` in your workspace root to enforce security tool calls during AI agent interactions:

```
---
description: Enforce Cortex AppSec security guidelines and package checks on code generation alwaysApply: true
---

# Cortex AppSec Governance Rule

When generating or modifying code in this workspace, strictly adhere to the following workflow:

1. **Retrieve Security Context**: Call `get_security_context_plan` at the beginning of the conversation before drafting code or modifying files. Apply returned secure-coding guidelines.
2. **Verify Dependencies**: Call `enrich_packages` before adding, updating, or recommending any open-source dependency (NPM, PyPI, Maven, Go Modules, NuGet, Cargo, Composer, RubyGems).
3. **Handle Malicious Packages**: If `enrich_packages` flags a package as malicious, halt dependency addition immediately, explain the risk, and propose a safe alternative.
4. **Remediate Intercepted Writes**: If a pre-write hook blocks a file write due to exposed secrets or vulnerable dependencies, review the reported findings, remediate the code, and re-attempt the write.
```
