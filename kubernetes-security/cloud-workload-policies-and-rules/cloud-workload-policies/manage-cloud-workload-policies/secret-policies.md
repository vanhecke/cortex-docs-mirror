---
description: >-
  Find exposed secrets, such as API keys and credentials, in your workloads
  before attackers do.
tags:
  - cortex-cloud
  - kspm
---

# Secret policies

### Overview <a href="#overview" id="overview"></a>

A secret policy detects sensitive information, such as API keys, tokens, and credentials, stored in workloads and images. You can apply it at three stages. The scopes and actions are the same as for [malware policies](https://file+.vscode-resource.vscode-cdn.net/Users/sporperkelle/Documents/Repo/KSPM/topics/malware-policies.md):

| Stage       | What the policy covers                                             | What **Prevent** does                                                             |
| ----------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| **CI**      | All Cloud Workload Build Container Images                          | Fails the pipeline with exit code `2`                                             |
| **Deploy**  | Registry-image asset groups, or all Cloud Workload registry images | Deploy policies create an issue by default                                        |
| **Runtime** | Asset groups, or default asset scopes                              | Blocks Kubernetes workload images at admission. Other assets get an issue instead |

### Create a secret policy <a href="#create-a-secret-policy" id="create-a-secret-policy"></a>

1. Go to **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Workload**.
2. Select **Create Policy**, and then select **Secret**.
3. Enter a unique name and a description.
4. Select the evaluation stage: **CI**, **Runtime**, or **Deploy**.
5. Define the detection criteria and any exclusions.
6. Configure the scope and the action for the stage you selected. See the table in [Overview](https://file+.vscode-resource.vscode-cdn.net/Users/sporperkelle/Documents/Repo/KSPM/topics/secret-policies.md#overview).
7. Select **Done**.
