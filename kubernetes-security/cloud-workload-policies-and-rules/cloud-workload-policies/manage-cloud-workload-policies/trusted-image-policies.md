---
description: Learn how trusted image policies enforce image trust and create issues.
tags:
  - cortex-cloud
  - kspm
---

# Trusted image policies

### Overview

A trusted image policy defines which container images can run in a scope, such as a cluster, namespace, or asset group. For example, a policy can trust only images from your own registry or images built on an approved base image. Cortex Cloud reports images that don't match the policy and can also block them.

Unlike a vulnerability or malware finding, trust depends on where an image runs. A third-party image can be trusted in development and untrusted in production. A policy blocks images only when its action is **Prevent and Create an Issue,** and it applies to a cluster with the admission controller enabled. Otherwise, the policy only reports. Trusted image policies don't override malware, secret, or misconfiguration policies.

### Choose an action <a href="#choose-an-action" id="choose-an-action"></a>

Each policy takes one of two actions when an image is untrusted. Choose the action based on whether you want to audit or enforce.

| Action                          | New deployments                                                                     | Images already running                                         | Use when                                                                            |
| ------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Create an Issue**             | Allowed. Cortex Cloud creates a posture issue.                                      | Found by periodic scans. Cortex Cloud creates a posture issue. | You're auditing for compliance, or testing trust criteria before you enforce them.  |
| **Prevent and Create an Issue** | Blocked by the admission controller. Cortex Cloud creates a runtime security issue. | Not stopped. Cortex Cloud creates a posture issue.             | The trust criteria are tested and you want to stop untrusted images from deploying. |

**Prevent and Create an Issue** requires a Kubernetes cluster where the admission controller is enabled. **Create an Issue** also checks virtual machines.

### How Cortex Cloud decides whether an image is trusted <a href="#how-cortex-cloud-decides-whether-an-image-is-trusted" id="how-cortex-cloud-decides-whether-an-image-is-trusted"></a>

Cortex Cloud doesn't rank or order trusted image policies. The following rules decide the result:

* **A policy applies only to its scope.** A policy scoped to an asset group that contains one namespace applies only to that namespace, not to the whole cluster.
* **Scopes with no policy trust every image.** After you add a policy to a scope, every image in that scope that the policy doesn't explicitly trust is untrusted.
* **When prevent policies conflict, allow wins.** If several policies with **Prevent and Create an Issue** cover the same image, Cortex Cloud allows the image when at least one of the policies trusts it.
* **One untrusted image blocks the whole workload.** If a workload contains both trusted and prevented images, Cortex Cloud blocks the entire workload.
* **Policies with Create an Issue never block.** Every one of these policies that doesn't trust the image creates its own posture issue.

Because there's no rule order, define all the trust criteria for a scope in one policy when you can. If you combine cluster-wide policies with namespace-level or registry-level policies, remember that one permissive prevent policy allows an image that every other policy rejects.

### When Cortex Cloud can't reach a trust verdict <a href="#when-cortex-cloud-cant-reach-a-trust-verdict" id="when-cortex-cloud-cant-reach-a-trust-verdict"></a>

Sometimes Cortex Cloud doesn't have enough image data to decide whether an image is trusted:

* **The image hasn't been scanned yet.** The first time Cortex Cloud sees an image, data such as the base layer or the CLI scan status might not be available.
* **The deployment doesn't include the metadata.** For example, the policy requires a tag, but the deployment references the image only by digest.

When a policy uses **Create an Issue**, Cortex Cloud allows the image and creates an issue saying that information is missing. When a policy uses **Prevent and Create an Issue**, the **Action when trust verdict is unavailable** setting decides the result. The default for this setting is **Create an Issue**, which allows the image.

{% hint style="info" %}
#### Important

If you set **Action when trust verdict is unavailable** to **Prevent and Create an Issue**, a workload is blocked whenever the image data is incomplete. This includes images that haven't been scanned yet and deployments that leave out a tag.
{% endhint %}

### Issues that trusted image policies create <a href="#issues-that-trusted-image-policies-create" id="issues-that-trusted-image-policies-create"></a>

Each issue has a title, the image name, a link to the image asset, and, for Kubernetes workloads, the cluster and namespace. The following table shows when each type of issue is created.

| Issue type             | When Cortex Cloud creates it                                                                                 | Number of issues                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| Runtime security issue | A policy with **Prevent and Create an Issue** blocks an image, and no other prevent policy trusts the image. | One per blocked image, even if several policies reject the image. |
| Posture issue          | A running image fails a policy in its scope.                                                                 | One per untrusted image, for each policy the image fails.         |

Cortex Cloud doesn't create a posture issue for an image that it blocked, because there's no running image to fix.

Posture issue titles depend on the asset type:

* Kubernetes workload: **Untrusted image running in Kubernetes workload** workload name
* Virtual machine: **Untrusted image running in Virtual Machine** machine name

The issue description says that the image doesn't meet the trust criteria in the named policy, or that information is missing to decide.

### Create a trusted image policy <a href="#create-a-trusted-image-policy" id="create-a-trusted-image-policy"></a>

Follow these guidelines when you define trust criteria:

* **Base trust on identifiers that can't change.** Use registries, signatures, digests, or base images. Don't use mutable tags, because the image behind a tag can change. Enforce immutable tags in your registry.
* **Don't use Scanned by CLI as the only criterion.** Combine Scanned by CLI with a registry, signature, or base image.
* **Use only metadata that your deployment files always include.** If the criteria require a tag and the deployment uses a digest, Cortex Cloud can't reach a trust verdict.
* **Scan images before you deploy them.** Criteria that use image metadata, such as the base layer, need the image (and its base image) to be ingested first. If an image hasn't been ingested, evaluation is slower, and the trust verdict might not be available.
* **Keep system namespaces out of scope.** Exclude namespaces such as `kube-system` so that the policy doesn't interfere with core cluster operations.

{% hint style="info" %}
**Important**: If you set **Action when trust verdict is unavailable** to **Prevent and Create an Issue**, a workload is blocked whenever the image data is incomplete. This includes images that haven't been scanned yet and deployments that leave out a tag.
{% endhint %}

1. Go to **Posture Management** > **Rules & Policies** > **Policies** > **Cloud Workload**.
2. Select **Create Policy**, and then select **Trusted Images**.
3. Enter a unique name and description. The evaluation stage is set to **Runtime**.
4. In **Conditions**, define the images to trust. You can combine criteria, for example registry X or registry Y, or digest A or digest B. A broad criterion trusts every image under `gcr.io/myorg/`. A strict criterion trusts one digest, such as `gcr.io/myorg/app@sha256:abc123`. Add exclusions for images to leave out of the policy.
5. In **Scope**, select a scope selection method:
   * **Asset Groups**: Use asset groups to target specific clusters or namespaces. This is the recommended method.
   * **Default Asset Scopes**: Select an asset type, such as **All Cloud Workload Kubernetes Workloads**, to apply the policy to every asset of that type.
6. Select the action, **Create an Issue** or **Prevent and Create an Issue**. If you select **Prevent and Create an Issue**, also set **Action when trust verdict is unavailable**.
7. Select the issue severity, and optionally enter remediation guidance.
8. Select **Done**.

Cortex Cloud checks images against the policy when they're deployed and during periodic scans. The policy appears on the **Cloud Workload** policies page.
