# Reference B Configuration and pipeline setup (operational reference)

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > CI Image scans > References > Reference B Configuration and pipeline setup (operational reference)
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/ci-image-scans/references/reference-b-configuration-and-pipeline-setup-operational-reference
Products: cortex-cloud, appsec
Summary: Policy and pipeline configuration for CI image scans.
#### Configure AppSec policy triggers

1. Navigate to **Application Security > AppSec Policies**.
2. Define **conditions** matching container image findings (Vulnerabilities, Secrets, Malware, or Image Misconfigurations).
3. In the **Triggers & Actions** step, under **Build**, enable **CI Image Scan**.
4. Select an action:
   1. **Block CI**: Returns a block result and exit code 1 when matching findings occur. Whether the build stops depends on the pipeline. See Blocked (red).
   2. **Create an issue**: Creates an issue for each matching finding. Optionally, override the issue severity.

#### Finding types for image triggers

The Finding Type list in a condition group includes both code and image finding types. The CI Image Scan and Registry Image Scan triggers evaluate image finding types only:

* **Vulnerabilities**, **Secrets**, and **Malware**: Findings detected in the packages, files, and layers of the image
* **Image Misconfigurations**: Image configurations that violate a Cloud Workload rule, for example a container image with no non-root user defined. Narrow the condition with the Cloud Workload Rule, Compliance Standard, or Compliance Control filters

Image-only filters, such as the Image Misconfigurations filters, cannot be combined with code-only filters in the same condition group. To enforce on both, add a second condition group.

#### Dynamic application testing findings

Dynamic application testing (DAST) findings are code findings, so the CI Image Scan and Registry Image Scan triggers do not evaluate them. To act on DAST findings, create a separate policy: select Dynamic application testing as the Finding Type, narrow the condition with the DAST Severity, DAST Domain, DAST Path, DAST Method, or CWE filters, and enable the Periodic trigger.

For more information on Application Security policies, refer to unified-application-security-policies.

### Integrate pipelines

Add the scanning step to container build scripts prior to registry push:

* **CLI execution**: Run cortexcli image scan --image \<image:tag>
* **Jenkins plugin**: Configure the Cortex Cloud Plugin for Jenkins as a build step
* **Upload results**: Run the scan step with an API key that has upload permission, and keep upload enabled

For detailed information on integrating and running CI Image scans, refer to refer to Cortex CLI.

#### Triage and response workflow

* **Pass**: The scan returned no block result. No action required
* **Block**: Confirm in the CI job log that the build stopped. Review the Cortex CLI output for matched policy names and IDs, resolve the findings in the container image source, and rerun the pipeline
* **Error**: Review runner console logs to resolve operational/execution issues, then rerun the pipeline. Treat the image as unassessed until a rerun passes
* **No row for a pipeline**: Confirm that the pipeline includes the scan step, runs with upload enabled, and uses an API key that has upload permission
