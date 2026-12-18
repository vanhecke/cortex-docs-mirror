---
description: >-
  Configure assessments for custom compliance standards that are based on custom
  cloud security rules.
tags:
  - cortex-xsiam
---

# Configure assessments for custom compliance standards based on custom cloud security rules

When using custom compliance standards based on custom cloud security rules, to ensure that accurate assessment results are generated, follow these guidelines.

{% hint style="info" %}
While a majority of these guidelines reflect standard practices applicable to other use cases, when using custom compliance standards based on custom cloud security rules, make sure to create a cloud security policy that includes your custom rules to ensure that accurate assessment results are generated.
{% endhint %}

The following table describes the components that are necessary to configure custom compliance standards based on custom rules to ensure that the standard will be assessed against a configured scope of assets:

| **Component**                    | **Requirements**                                                                                                                                                                                                                                                                                                                                                                                                                                                           | **Documentation link**                                                                                                                                                                                               |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Custom compliance standard**   | Create a custom compliance standard as usual.                                                                                                                                                                                                                                                                                                                                                                                                                              | [Create a custom standard](../../choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-standard#create-a-custom-standard)                                                                 |
| **Custom compliance controls**   | Create custom compliance controls and populate the custom standard with the relevant custom control                                                                                                                                                                                                                                                                                                                                                                        | [#create-a-custom-control-to-use-in-a-custom-standard](../../choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-control#create-a-custom-control-to-use-in-a-custom-standard "mention") |
| **Custom cloud security rules**  | Create custom cloud security rules, which implement the detection capabilities necessary to determine the status of the corresponding controls. When creating the rules, make sure to associate them with the relevant custom compliance controls.                                                                                                                                                                                                                         | [Create custom cloud security rules](../../rules-and-policies/cloud-security-rules-and-policies/create-and-manage-cloud-security-rules)                                                                              |
| **Asset group**                  | Create an asset group which includes the appropriate scope of assets based on the intended purpose of the custom compliance standard.                                                                                                                                                                                                                                                                                                                                      | [Create an asset group](../../../detect-investigate-and-respond-to-threats/asset-management/asset-groups)                                                                                                            |
| **Assessment profile**           | Create an assessment profile for the custom standard using the asset group created above. Configure reporting as desired.                                                                                                                                                                                                                                                                                                                                                  | [Create an assessment profile]()                                                                                                                                                                                     |
| **Custom cloud security policy** | <p>To guarantee accurate assessment results, you must create a custom cloud security policy that incorporates all rules from the custom compliance standard. This is required because custom cloud security rules do not automatically generate findings. When creating the policy, make sure that the policy includes:</p><ul><li>The custom compliance standard as the rule scope.</li><li>The asset group used for the assessment profile as the asset scope.</li></ul> | [#create-a-cloud-security-policy-with-the-correct-rules-and-scope](#create-a-cloud-security-policy-with-the-correct-rules-and-scope "mention")(See below)                                                            |

## Create a cloud security policy with the correct rules and scope

When creating a cloud security policy, make sure it fulfills the requirements listed above.

1. Navigate to **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Security**.
2. Click **Create Policy**.
3. On the **Details** page, provide Policy Name, Description, and Labels (optional).
4. Click **Next**.
5.  (Important) On the **Rules** page, select **All Matching Filter Criteria**. Next, select “Compliance Standards”, “Contains”, and then select your custom compliance standard. This ensures that all the cloud security rules from your custom compliance standard are attached to the cloud security policy.<br>

    <figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-eab1d24c267e8105789282325d2dd445e92d5870%2Fimage%20(11).png?alt=media" alt=""><figcaption></figcaption></figure>
6. Click **Next**.
7.  (Important) On the **Scope** page, select **From Asset Groups** and then select the asset group used for the assessment profile:<br>

    <figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-d102a7a5fcc887f2ede31a713aec609945dca251%2Fimage%20(12).png?alt=media" alt=""><figcaption></figcaption></figure>
8. Click **Done** to save the policy.
