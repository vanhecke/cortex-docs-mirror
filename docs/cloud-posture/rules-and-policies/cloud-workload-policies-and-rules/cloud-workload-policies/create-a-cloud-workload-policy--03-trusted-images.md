# Create a cloud workload policy

Path: Cortex Cloud Posture Management > Rules and Policies > Cloud workload policies and rules > Cloud workload policies > Create a cloud workload policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies/create-a-cloud-workload-policy
Products: cortex-cloud-posture, cortex-cloud
Summary: Create Cortex Cloud Posture Management cloud workload policies to address security risks and compliance requirements.
Part: 3 of 3
## Trusted Images
1. Enter a unique name and description. Note that these are mandatory fields. The **SDLC Evaluation Stage** is preset to **Runtime**.
2. Click **Next**.
3. Configure the policy's condition settings.
   1.  In the **Conditions** section, specify the criteria to identify relevant images.

       You can specify criteria to define both broad policies and strict policies, for example: `Trust images (from registryX or registryY) OR (digestA or digestB)`. An example of criteria for a broad policy could be `all images from gcr.io/myorg/` while an example of criteria for a strict policy could be: `gcr.io/myorg/app@sha256:abc123`.

       You can also include exclusion criteria to filter out any images that meet specific conditions for exclusion from this policy.

       Because trust is subjective, context-dependent, and scope-based, we recommend you create finely-tuned criteria. For example, an image might be trusted in a low-risk demo environment because it has relaxed patching requirements, but it would be instantly blocked as untrusted in a production environment. For more information, see [Trusted Image Policies](types-of-cloud-workload-policies/types-of-cloud-workload-policies.md).

**Considerations for specifying criteria for the policy's conditions**

* If you include a base image as a criterion in your trusted image policy, ensure that the base image itself is successfully scanned and pre-ingested into the system.
* Do not use Scanned by CLI = Yes as the sole criterion for establishing image trust. The CLI scanning status is generally used as an indicator that contributes to overall trustworthiness. Instead, combine the CLI scanning status with stronger, verifiable identifiers like the image registry, signature, and/or base image.
* Define trust criteria only using metadata that is consistently and explicitly included in your deployment files. The policy cannot establish trust if the required metadata (for example, a specific tag or label) is missing from the image definition.
* Avoid using mutable tags as criteria for establishing image trust. Because the underlying image associated with a mutable tag can change without warning, basing trust on it can lead to unexpected outcomes. We strongly recommend enforcing immutable tags—a hallmark of secure, mature CI/CD pipelines—which is supported by all major registries (such as Docker Hub, ACR, ECR, GAR).
* When using trust criteria that rely on image metadata, such as the base layer information or specific tags, we recommend that you pre-ingest the images into Cortex Cloud. While it is possible to base trust on an image which has not been pre-ingested, omitting this step can significantly impact the performance of your policy evaluation, which can slow down critical CI/CD workflows.

2. Click **Next**.

4\. Configure the policy's scope settings.

1. In the **Scope** section, for the **Scope Selection Method** select **Asset Groups** or **Default Asset Scopes**.
   *   **Asset Groups**. The policy applies only to Cloud workload container images, container instances, hosts (VM instances), serverless functions or Kubernetes workload asset types in those groups that are available at the Runtime SDLC stage. A list of available asset groups is displayed. You can then select the asset group to which you want this policy to apply.

       \
       We recommend narrowing the asset group scope to ensure that a policy only checks relevant assets. For more information, see Trusted Images Policies.

       Consider the following when specifying criteria for the policy's scope:

       * Exclude system-critical Kubernetes namespaces, such as **kube-system**, from the policy scope to avoid interfering with core cluster operations.
       * If you select an asset group that contains a specific namespace, the policy will apply only to resources in that namespace—not the entire cluster.
   * **Default Asset Scopes**. On selecting **Default Asset Scopes** , you can further select the **Asset Types**:
     * **All Cloud Workload Assets**
     * **All Cloud Workload Container Images**
     * **All Cloud Workload Kubernetes Workloads**
     * **All Cloud Workload Serverless Functions**
     * **All Cloud Workload Hosts (VM Instances)**
2. Click **Next**.

5\. Configure the policy's action settings. In the Action section:

1. For **Select an Action**, choose either **Create an issue** to log an issue if the policy is violated or **Prevent and create an issue** to prevent and create an issue. For more information, see Preventative action.
2. If you select **Prevent and create an issue** as the policy's action, an additional **Action when trust verdict is unavailable** option becomes available. This is for situations where there is insufficient information available for determining if the image is trusted. The default is **Prevent and create an issue**.
3. Under **Issue Severity**, choose **Critical**, **High**, **Medium**, or **Low** to define the issue severity.
4. In the **Remediation Guidance** field, enter optional remediation instructions.

Issues are automatically closed when the affected asset is removed from the inventory or when the policy is deleted. You can manually close issues at any time.

6\. Click **Done** to complete the process and create the new policy.
