# Reference A: Build step options

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Integrate CI tools > Jenkins plugin for CI image scans > References > Reference A: Build step options
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/integrate-ci-tools/jenkins-plugin-for-ci-image-scans/references/reference-a-build-step-options
Products: cortex-cloud, appsec
Summary: Options for the Scan container image with Cortex Cloud build step.
Options available on the Scan container image with Cortex Cloud build step. Only Image is shown by default; every other option is under **Advanced**.

| **Field label** | **Pipeline parameter** | **Description** | **Default** |
| --- | --- | --- | --- |
| Image | image | Image reference to scan. Required. Expands environment variables | — |
| Scan name | scanName | Name shown for the scan in the Cortex Cloud console. Expands environment variables | The image reference |
| Docker host | dockerHost | Docker daemon socket, for example unix:///var/run/docker.sock or tcp://host:2376. Expands environment variables | The Cortex Unified CLI default |
| Source | source | Scan source reported to the tenant, which lets source-scoped tenant policies apply to Jenkins scans. Passed through to the Cortex Unified CLI without interpretation. Expands environment variables | The Cortex Unified CLI default |
| Upload mode | uploadMode | Controls how much scan data the tenant receives and retains. Passed through to the Cortex Unified CLI without interpretation — for permitted values, see the [Cortex Unified CLI user guide](http://cortex-unified-cli-user-guide.md). Expands environment variables | The Cortex Unified CLI default |
| Timeout (seconds) | timeout | Maximum scan duration. A value of 0 or lower uses the Cortex Unified CLI default | 0 |
| Fail build on policy violation | failBuildOnPolicyViolation | Fails the build when the Cortex Unified CLI returns a non-zero exit code | Selected |
| Fail build on severity | severityThreshold | Fails the build when any vulnerability or compliance finding is at or above this severity. Values: `NONE`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, in any letter case. Any other value is treated as `NONE`, which turns the severity gate off. In the job configuration form, the values appear as **None (use CLI exit code only)**, **Low or higher**, **Medium or higher**, **High or higher**, and **Critical only** | NONE |
| Fail build if results can't be parsed | failOnUnparseableResults | When a severity threshold is set and no machine-readable findings are produced, fails the build closed | Selected |

Note: Environment-variable expansion applies to Image, Scan name, Docker host, Source, and Upload mode. Environment-variable expansion does not apply to Timeout (seconds) or to the three gating controls.
