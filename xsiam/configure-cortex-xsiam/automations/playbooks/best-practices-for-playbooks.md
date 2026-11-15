---
description: >-
  Follow Cortex XSIAM playbook best practices for reliable, maintainable
  automation.
---

# Best practices for playbooks

Use these practices to build clear, efficient, and reliable playbooks.

Review them before creating workflows or optimizing existing playbooks.

### Build your playbook

<details>

<summary>Use the Agentic Playbook Builder (preview) to create and manage playbooks</summary>

The AI-powered Agentic Playbook Builder simplifies playbook creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query playbooks with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to "Add a step to block the domain in Okta" or ask it to explain how a specific conditional branch operates.

{% hint style="info" %}
### Note

The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
{% endhint %}

</details>

<details>

<summary>Use clear task names and descriptions</summary>

Describe tasks clearly for people unfamiliar with the workflow. Apply this to task names, descriptions, and the playbook description.

Users should understand the playbook by reading task names. They should not need to open every task.

| Clear                          | Unclear      |
| ------------------------------ | ------------ |
| **Check if the IP is Private** | **IP Check** |

</details>

<details>

<summary>Define inputs and outputs properly</summary>

* **Group related input fields.** Grouping provides context and clarifies each playbook flow.
* **Use PascalCase for input names.** Keep inherently capitalized terms uppercase. For example, use `EntityID` and `MITRETechnique`.
* **Define output sub-keys.** When configuring playbook outputs, configure sub-keys as much as possible, do not limit configuration to only the root keys. For example, instead of outputting `File`, output `File.Name`, `File.Size`, etc. This helps when viewing the outputs of the playbook within another playbook.

</details>

<details>

<summary>Configure task inputs correctly</summary>

Avoid Cortex XSIAM Transform Language (DT) in **Get** input definitions.

Use a filter or transformer for complex processing whenever possible. Use [DT](https://xsoar.pan.dev/docs/integrations/dt) only when it simplifies the playbook or improves performance significantly.

</details>

<details>

<summary>Define playbook logic carefully</summary>

**Avoid race conditions**

Do not run multiple context-setting scripts simultaneously for the same key. This includes `Set` and `SetAndHandleEmpty`.

Concurrent writes can overwrite data. Run tasks sequentially or use scripts that append values.

**Identify input sources**

Confirm whether task data is **As value** or **From Previous Tasks**. The latter reads from context.

**Filter inputs efficiently**

Tasks take their inputs from the context, not directly from the previous tasks (even if it says from previous tasks). For an example of a task not receiving the right context, see this bug (since fixed) in a playbook:

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FnkSuuDslArrCSi4UV1BD%2Fimage.png?alt=media&#x26;token=23526cfb-711a-4886-b40a-7ea340622c51" alt=""><figcaption></figcaption></figure>

The playbook begins by classifying the emails as internal or external. It then checks the reputation of external email addresses if any were found. That happens on the right side of the image. We expect that branch to run only if external addresses are found.

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FhVi00IxiEH20sVwveWjW%2Fimage.png?alt=media&#x26;token=5aa6108c-5962-4c97-a4e3-35641898af85" alt=""><figcaption></figcaption></figure>

However, we did not apply a filter to the last task that gets the reputation on the right side:

This means that if both internal and external email addresses are found, we proceed with both branches (internal and external) of the playbook, and the task that gets the reputation runs without an applied filter, effectively taking all the emails we have in the inputs. The correct task input should have been:

[![transformerfortask.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2F1RdU62nyVOBU5jW6H2bf%2Ftransformerfortask.png?alt=media\&token=de63aa93-c2c5-47fa-b2ed-dd1eb3a692b4)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/tq1XP0X224IZ~MrhUBARIQ-5CAbsl8idaK8R43ZLhoTOw)

**Ignore case for input names**

Use the `ignore-case` option when possible. This avoids failures from value casing differences, such as `True` and `true`.

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Ffb8K6j4r8aX7FileXbFi%2Fimage.png?alt=media&#x26;token=bab7a0a2-2bf0-4014-b2e0-8125db6ccd29" alt=""><figcaption></figcaption></figure>



**Filter lists using `in` instead of `equals` or `contains`**

When working with two lists, if you need multiple items from list A which are also in list B use the `in` filter instead of the `equals` or `contains` filters.

| Correct Method                                                                                                                                                                                                                                                                                                                                                                          | Incorrect Method                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>Get the IP addresses that are in the list of inputs.</p><p><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FGFKOTS9rtrmUzgjltHSl%2F22eb51d054fee22041f27767e438516308bcdd5174eb64dd1f0a82124768dd1e.png?alt=media&#x26;token=b5f43f06-0958-41c8-846e-14ea2aa1f0df" alt="" data-size="original"></p> | Get the IP addresses where the addresses contain the list. This is incorrect because they don't contain the list, they contain individual items from it. |

**Check for exists vs is equal to**

Differentiate between checking if a specific element exists versus checking if an element equals something. This is a common mistake that can lead to tests working in some situations, but not all.

| Correct Method                                                                                                                                                                                                                                                                                                                                                                                   | Incorrect Method                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>Check if any object where the NetworkType is External exists.</p><p><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FHKa7G8IAUmCf5Qso6vds%2F97bb7d7a13d78fea30f55bafcc2fb5a347ba4a63db06031dd2c2ccb1f12325e8.png?alt=media&#x26;token=f85d19fb-bced-4347-b45a-772fcfe8d256" alt="" data-size="original"></p> | <p>Check if the NetworkType of the IP object is External. This is incorrect because the IP object may contain multiple IPs, some internal and some external.</p><p><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FRJOVozznNW9WOhYJo3h9%2F7394fb27649b5dd914643b21ade85ae3da85f1b03a7023b37533ef534724ff3f.png?alt=media&#x26;token=24296631-8b24-449c-9f0b-5f75b4c727c3" alt="" data-size="original"></p> |

**Run tasks that include all types**

Run one or more tasks based on the object types versus running either one task or the other based on the type of one object.

| Correct Method                                                                                                                                                                                                                                                                                                                                                                                                 | Incorrect Method                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>Check the existence of both object types and run tasks for the types found.</p><p><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fmjqh1JBdS4mW2pDWmIvk%2F4674ffcb0532f23a2226f6f1a4d11cf0edce5310397b63336abaae22ab42aa68.png?alt=media&#x26;token=2d644e03-bae1-4e67-a7db-4337b93d5dca" alt="" data-size="original"></p> | <p>Check if there is either an internal or an external IP, and take only one path even if both types exist.</p><p><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FY2YQiTXJswzlYPrbgS4R%2F9c2cec7bef6421ae2e59e5bf42c200a77322744004a978a64c9b08e17bcd18b3.png?alt=media&#x26;token=e0106826-4fef-4cfb-8a73-6d67f6339f6f" alt="" data-size="original"></p> |

</details>

<details>

<summary>Define loops correctly</summary>

Use [playbook loops](build-your-playbook/customize-your-playbook/configure-a-sub-playbook-loop) only when actions require specific data pairs.

| Correct Method Example                                                                                                            | Incorrect Method Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Either use filters and transformers or loop through each separate indicator to verify they're creating the correct relationships. | <p>A user has a playbook that creates relationships for multiple indicator types. All indicator types and malware families are in their <code>${inputs.Domain}</code> and <code>${inputs.MFam}</code> playbook inputs.</p><p>The user wrongly assumes that when creating the relationships, the correct malware families in <code>${inputs.MFam}</code> correspond to the correct domains in ${inputs.Domain}.</p><p><a href="https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/xxoWscZ_zjX2OptTaH31RQ-5CAbsl8idaK8R43ZLhoTOw"><img src="https://docs-cortex.paloaltonetworks.com/api/khub/maps/5CAbsl8idaK8R43ZLhoTOw/resources/xxoWscZ_zjX2OptTaH31RQ-5CAbsl8idaK8R43ZLhoTOw/content?v=cc0c54d4e61eab26&#x26;Ft-Calling-App=ft/turnkey-portal" alt="inputa_2025.png"></a></p> |

</details>

### Optimize design and performance

<details>

<summary>Use the latest playbook and script versions</summary>

When resuming playbook work, verify that you use the latest version. Reattach detached playbooks and update them before editing.

If you retain a custom version, review release notes. Copy relevant out-of-the-box changes into your version.

{% hint style="warning" %}
Reattaching a detached playbook overwrites customizations when it updates.
{% endhint %}

Update scripts and integration commands to their current versions. A yellow triangle identifies deprecated or outdated tasks.

![](https://docs-cortex.paloaltonetworks.com/api/khub/maps/5CAbsl8idaK8R43ZLhoTOw/resources/uN_WeIeLirDIUny76HNNjQ-5CAbsl8idaK8R43ZLhoTOw/content?Ft-Calling-App=ft%2Fturnkey-portal\&Ft-Calling-App-Version=5.3.24\&filename=img-d46b16bc7e2ae120f9bb3a140ec4c5fb.png)

</details>

<details>

<summary>Break up large playbooks</summary>

If a playbook has more than thirty tasks, consider breaking the tasks into multiple sub-playbooks. Sub-playbooks can be reused, managed easily when upgrading, and they make it easier to follow the main playbook.

Sub-playbooks are playbooks that are used from within a parent playbook, as building blocks. The parent playbook is the main playbook that runs on the investigation, and each sub-playbook has a specific goal/responsibility.

* Parent playbooks usually have a `closeInvestigation` task at the end because they are the main playbook for that issue.
* Parent playbooks usually contain inputs that are passed down to sub-playbooks. Certain `True`/`False` flags may come from the parent playbook inputs.

</details>

<details>

<summary>Remove unused tasks</summary>

Remove tasks not connected to the workflow from production playbooks.

</details>

<details>

<summary>Run in quiet mode</summary>

Use quiet mode to reduce issue size and improve execution speed. Use it for indicator enrichment in job-based playbooks.

</details>

<details>

<summary>Extract indicators only when needed</summary>

When indicator extraction is enabled for a playbook task, the task by default tries to extract all indicator types from the task Results. (The Results entry is the information printed to the War Room, not the outputs of the task). Extracting all indicator types can slow down the playbook, so it is important to only extract indicators as needed.

For example, for the ParseEmailFilesV2 script which prints email information to the War Room, extraction should be enabled in order to extract email addresses, URLs, and other indicators. However, if your task runs the Sleep script, there is no point in extracting indicators.

Set **Indicator Extraction mode** to **None** in the task **Advanced** tab when extraction is unnecessary.

</details>

<details>

<summary>Use retries</summary>

Use retries when a task may temporarily fail but should later succeed. Retries help with network interruptions, service downtime, and rate limits.

{% hint style="info" %}
Retries do not support data collection email delivery errors. They only retry automation execution failures.
{% endhint %}

</details>

<details>

<summary>Use polling</summary>

Use polling to monitor a process or condition over time. It helps playbooks wait for asynchronous tasks or required states.

Common uses include waiting for jobs to finish or systems to reach a target state.

</details>

<details>

<summary>Minimize disk, CPU, and API usage</summary>

Review the following:

* Can tasks run in parallel rather than sequentially?
* Are timeouts, search windows, and intervals realistic?
* Can one API call replace multiple calls?
* Can an integration accept arrays instead of repeated task runs?
* Is the data already available instead of being stored twice?
* Can you avoid a loop or unnecessary extraction?

</details>

<details>

<summary>Get data from XQL datasets</summary>

Use XQL to track playbook and script performance. These datasets support queries and dashboards:

* `playbook_tasks`: Failed and retried tasks.
* `playbook_runs`: Playbook runs and statuses.
* `scripts_and_commands_metrics`: Scripts and commands used in playbook tasks.

</details>
