# Scan issue types by Urgency level
> Urgency classification criteria for each issue type.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/urgency/prioritize-issues-by-urgency-levels

The following table describes the urgency classification criteria for each issue type. Rows that start with **Image** apply to issues on Build images and Registry images:

| Issue Type | Top Urgent | Urgent | Not Urgent | Not Applicable |
|---|---|---|---|---|
| **Vulnerabilities** | High EPSS score, listed in CISA KEV, deployed to production, internet-exposed, critical application, active exploit maturity | Moderate EPSS score, fixable, deployed to staging, or moderate application criticality | Low EPSS score, not reachable, not deployed, or development/testing environment with low application criticality | No code-to-cloud trace and no SCA-specific signals (EPSS, KEV, Reachability) available |
| **Secrets** | Valid or Privileged validation, public repository, deployed to production, critical application | Valid validation, private repository, or staging environment | Not validated (Unavailable), private repository, or development/testing environment with low application criticality | No code-to-cloud trace and no secrets-specific signals (validation, visibility) available |
| **IaC Misconfigurations** | Deployed to production, internet-exposed, critical application | Deployed to staging, or moderate application criticality | Not deployed, or development/testing environment with low application criticality | No code-to-cloud trace |
| **Code Weaknesses** | CWE Top 25 membership, deployed to production, internet-exposed, critical applications | OWASP Top 10 membership, deployed to staging, or moderate application criticality | Not deployed, or development/testing environment with low application criticality | No code-to-cloud trace |
| **Malicious Packages** | Deployed, internet-exposed or with access to sensitive data or privileged capabilities, critical application, no effective agent protection | Any Top Urgent combination with effective agent protection, or a single runtime exposure factor with moderate application criticality, or present in an image not yet deployed for a critical application | Not deployed and not present in an image, or deployed with no runtime exposure — not internet-exposed, not loaded into memory, no sensitive data or privileged capability access | No code to cloud trace |
| **Image Vulnerabilities** | Deployed, exploitable, and no effective agent protection, plus one of: high runtime impact, internet exposure, or loaded into memory in a High or Critical application; high runtime impact with internet exposure; or high runtime impact with no linked application. Also Top Urgent regardless of agent protection: reachable, exploitable, deployed, and internet-exposed, with high runtime impact or a High or Critical application | Exploitable, plus one of: deployed in a High or Critical application with high runtime impact, internet exposure, or loaded into memory, and effective agent protection; deployed with high runtime impact in a Medium, Low, or Info application or with no linked application; deployed and internet-exposed in a Medium, Low, or Info application without effective agent protection, or with no linked application; reachable and deployed; or not yet deployed in a High or Critical application with high runtime impact | Not exploitable, no usage found in code, or not deployed with low application criticality | Not used. Missing traceability results in Not Urgent |
| **Image Secrets** | Valid or Privileged validation, with a public repository or a High or Critical application | Valid or Privileged validation in any other case, or not validated (Unavailable) with a public repository or a High or Critical application | Invalid, or not validated with a private repository in an application that isn't High or Critical | Not used. Missing traceability results in Not Urgent |
| **Image Malware** | Deployed, with high runtime impact and internet exposure, and either no effective agent protection or a High or Critical application | Deployed, plus one of: high runtime impact and internet exposure with effective agent protection; high runtime impact without internet exposure, with no effective agent protection or a High or Critical application; internet exposure without high runtime impact, with no effective agent protection or a High or Critical application; or a High or Critical application with no internet exposure, no high runtime impact, and no effective agent protection | Not deployed, or deployed with no runtime exposure and low application criticality | Not used. Missing traceability results in Not Urgent |

### Signal definitions for image issues

The image rows in the table use the following terms:

* **Exploitable**: The vulnerability has an EPSS score of 0.4 or higher, has exploit maturity Active, or is listed in CISA KEV
* **High runtime impact**: A deployed asset that runs the image can access sensitive data or use privileged capabilities. For Vulnerability issues, a CVSS score of 7 or higher also counts
* **Effective agent protection**: 80% or more of the affected deployed VM instances and serverless functions have a Cortex XDR agent that communicated within the last 12 hours. For Vulnerability issues with an ASM license, the **Compensating control** value is used instead
* **Reachable**: The most severe reachability among the matching code issues in the linked code repository is Reachable. Reachability applies to Vulnerability issues only

### Recommended response for image issues

* **Image vulnerabilities**
  * **Top Urgent:** Remediate within the critical SLA window. Upgrade the package and rebuild the image
  * **Urgent**: Assign within the current sprint. Fix the image before it is deployed
  * **Not Urgent**: Schedule in the standard remediation cycle
* **Image secrets**
  * **Top Urgent**: Revoke and rotate the secret immediately, then rebuild the image without the secret
  * **Urgent**: Rotate the secret within the high-priority SLA window
  * **Not Urgent**: Remove the secret from the image in the standard cycle
* **Image malware**
  * **Top Urgent:** Isolate the workload, remove the image, and investigate the deployed asset
  * **Urgent**: Replace the image within the high-priority SLA window
  * **Not Urgent**: Remove the image from the registry. Not Urgent reflects the absence of runtime exposure, not the legitimacy of the image

**Warning:**
Not Urgent on an image issue can mean that the image lineage is incomplete rather than that the risk is low. An image with no link to a runtime asset is treated as not deployed. An image with no link to a code repository has Unknown reachability. For Secret issues, repository visibility is treated as Private and validation as Unavailable. An image with no linked application has no application criticality, so rules that depend on a High or Critical application don't apply.
