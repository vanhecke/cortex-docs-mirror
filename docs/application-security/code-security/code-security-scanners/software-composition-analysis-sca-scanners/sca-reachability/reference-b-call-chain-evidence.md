# Reference B: Call-chain evidence

Path: Cortex Cloud Application Security > Code Security > Code Security scanners > Software Composition Analysis (SCA ) scanners > SCA reachability > Reference B: Call-chain evidence
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/code-security-scanners/software-composition-analysis-sca-scanners/sca-reachability/reference-b-call-chain-evidence
Products: cortex-cloud, appsec
Summary: How to read the call chain from your code to a vulnerable function.
A call chain is the path from your code to the vulnerable function.

```
flowchart TD
    A [Your code: OSS entry point] --> B[Direct dependency]
    B --> C[Intermediate packages, if any]
    C --> D[Vulnerable sink]
```

| Step tag | Where it is | Meaning |
| --- | --- | --- |
| Application entry point | Your code | Where the path starts, such as a request handler or job |
| OSS Entry point | Your code | The function that calls the dependency. Change this step to fix the issue in your own code instead of upgrading |
| Direct dependency (shown as a description, not a tag) | Your manifest | A package your project declares |
| Vulnerable sink | Direct or transitive dependency | The vulnerable function named by the CVE. The last step. Its description reads Direct dependency or Transitive dependency, depending on where the function is |

* Dependency depth is the number of packages in the chain after the direct dependency, including the vulnerable one. Intermediate packages are counted but not listed
* No depth shown: the vulnerable function is in the direct dependency, so upgrade it in your manifest
* Depth 1 or more: upgrade the intermediate package that pulls in the vulnerable package, or apply a dependency override
* Multiple chains: The evidence view shows the total count and up to four samples. Use the previous and next controls to move between samples. Choose the fix from the samples. The total is the number of call sites to change if you fix in your own code
