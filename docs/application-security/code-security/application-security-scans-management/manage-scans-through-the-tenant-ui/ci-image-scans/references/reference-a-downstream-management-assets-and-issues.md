# Reference A: Downstream management — assets and issues

Path: Cortex Cloud Application Security > Code Security > Manage Application Security scans > Manage scans through the tenant (UI) > CI Image scans > References > Reference A: Downstream management — assets and issues
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/ci-image-scans/references/reference-a-downstream-management-assets-and-issues
Products: cortex-cloud, appsec
Summary: How CI image scan findings become assets and issues through policy triggers.
Raw findings recorded in Scans Management transition into inventory tracking and issue management through AppSec policy triggers.

#### Asset registration

Every container image whose scan is uploaded registers as a managed asset in tenant inventory under **Inventory > All Assets**, as well as in **Container Images** (under the Compute section of All Assets). Use the **Image Name = \[Image Name]** filter (the image name as produced by a scan and displayed in the CI Image Scans page) to view specific assets produced by a scan.

#### Investigate issues

Issues exist for a scanned image only when an AppSec policy with the CI Image Scan trigger includes the Create an issue action.

* Navigate to **Issues and Cases > Issues** and filter by I**mage Name = \[Image Name]** produced in scan management
* Alternatively, view issues on an image asset: **Navigate to Inventory > All Assets >** and filter by **Image Name = \[Image Name]** produced in scan management
* **Findings vs. issues distinction**: Finding counts in Scans Management do not equal issue counts. An image may contain 15 vulnerability findings in Scans Management, but if only 3 match an active policy set to create issues, issues appear for those 3 findings only. Each matching policy creates its own issue, so 3 findings matched by two policies produce 6 issues

#### Investigate findings

To investigate the raw findings produced by a CI image scan, select an issue (see Investigate issues above) and select the **Findings** tab.
