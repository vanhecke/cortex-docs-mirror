# Scan issue types by Urgency level

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Urgency > Scan issue types by Urgency level
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/urgency/prioritize-issues-by-urgency-levels
Products: cortex-cloud, appsec
Summary: Urgency classification criteria for each issue type.
The following table describes the urgency classification criteria for each issue type. Rows that start with **Image** apply to issues on Build images and Registry images:

****Vulnerabilities****
- Top Urgent: High EPSS score, listed in CISA KEV, deployed to production, internet-exposed, critical application, active exploit maturity
- Urgent: Moderate EPSS score, fixable, deployed to staging, or moderate application criticality
- Not Urgent: Low EPSS score, not reachable, not deployed, or development/testing environment with low application criticality
- Not Applicable: No code-to-cloud trace and no SCA-specific signals (EPSS, KEV, Reachability) available

****Secrets****
- Top Urgent: Valid or Privileged validation, public repository, deployed to production, critical application
- Urgent: Valid validation, private repository, or staging environment
- Not Urgent: Not validated (Unavailable), private repository, or development/testing environment with low application criticality
- Not Applicable: No code-to-cloud trace and no secrets-specific signals (validation, visibility) available

****IaC Misconfigurations****
- Top Urgent: Deployed to production, internet-exposed, critical application
- Urgent: Deployed to staging, or moderate application criticality
- Not Urgent: Not deployed, or development/testing environment with low application criticality
- Not Applicable: No code-to-cloud trace

****Code Weaknesses****
- Top Urgent: CWE Top 25 membership, deployed to production, internet-exposed, critical applications
- Urgent: OWASP Top 10 membership, deployed to staging, or moderate application criticality
- Not Urgent: Not deployed, or development/testing environment with low application criticality
- Not Applicable: No code-to-cloud trace

****Malicious Packages****
- Top Urgent: Deployed, internet-exposed or with access to sensitive data or privileged capabilities, critical application, no effective agent protection
- Urgent: Any Top Urgent combination with effective agent protection, or a single runtime exposure factor with moderate application criticality, or present in an image not yet deployed for a critical application
- Not Urgent: Not deployed and not present in an image, or deployed with no runtime exposure — not internet-exposed, not loaded into memory, no sensitive data or privileged capability access
- Not Applicable: No code to cloud trace

****Image Vulnerabilities****
- Top Urgent: Deployed, exploitable, and no effective agent protection, plus one of: high runtime impact, internet exposure, or loaded into memory in a High or Critical application; high runtime impact with internet exposure; or high runtime impact with no linked application. Also Top Urgent regardless of agent protection: reachable, exploitable, deployed, and internet-exposed, with high runtime impact or a High or Critical application
- Urgent: Exploitable, plus one of: deployed in a High or Critical application with high runtime impact, internet exposure, or loaded into memory, and effective agent protection; deployed with high runtime impact in a Medium, Low, or Info application or with no linked application; deployed and internet-exposed in a Medium, Low, or Info application without effective agent protection, or with no linked application; reachable and deployed; or not yet deployed in a High or Critical application with high runtime impact
- Not Urgent: Not exploitable, no usage found in code, or not deployed with low application criticality
- Not Applicable: Not used. Missing traceability results in Not Urgent

****Image Secrets****
- Top Urgent: Valid or Privileged validation, with a public repository or a High or Critical application
- Urgent: Valid or Privileged validation in any other case, or not validated (Unavailable) with a public repository or a High or Critical application
- Not Urgent: Invalid, or not validated with a private repository in an application that isn't High or Critical
- Not Applicable: Not used. Missing traceability results in Not Urgent

****Image Malware****
- Top Urgent: Deployed, with high runtime impact and internet exposure, and either no effective agent protection or a High or Critical application
- Urgent: Deployed, plus one of: high runtime impact and internet exposure with effective agent protection; high runtime impact without internet exposure, with no effective agent protection or a High or Critical application; internet exposure without high runtime impact, with no effective agent protection or a High or Critical application; or a High or Critical application with no internet exposure, no high runtime impact, and no effective agent protection
- Not Urgent: Not deployed, or deployed with no runtime exposure and low application criticality
- Not Applicable: Not used. Missing traceability results in Not Urgent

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

> **Warning:** #### Warning
>
> **Warning:** Not Urgent on an image issue can mean that the image lineage is incomplete rather than that the risk is low. An image with no link to a runtime asset is treated as not deployed. An image with no link to a code repository has Unknown reachability. For Secret issues, repository visibility is treated as Private and validation as Unavailable. An image with no linked application has no application criticality, so rules that depend on a High or Critical application don't apply.
