---
description: >-
  Cortex XSIAM development FAQs covering IDEs, tools, languages, operating
  systems, licensing, and CLA troubleshooting.
tags:
  - cortex-xsiam
---

# Frequently asked questions

<details>

<summary>Which integrated development environment should I use?</summary>

You can use several external integrated development environments (IDEs).

Cortex XSIAM provides a [Visual Studio Code extension](content-development-environments/visual-studio-code-extension) that automates tasks such as:

* Running unit tests
* Creating a blank integration or automation script
* Uploading and downloading integration code to and from Cortex XSIAM

If you use another IDE, such as Sublime, vi, or Emacs, you must perform some tasks manually. Use the [Demisto SDK](https://app.gitbook.com/s/nozw5MT5S8KZD2eF8roV/demisto-sdk-guide/readme) to automate them.

You can also write code directly in Cortex XSIAM. This approach is not recommended for supported content contributions. See [Getting started]() for details.

{% hint style="info" %}
Use IDEs only to write integrations and scripts. Develop other resources, such as playbooks, dashboards, and layouts, in the Cortex XSIAM user interface (UI).

After you develop a resource in the Cortex XSIAM UI, download it with `demisto-sdk download -i "$NAME_OF_RESOURCE"` or export it from the UI.
{% endhint %}

</details>

<details>

<summary>Which software development tools should I use?</summary>

You can write code and change configuration options in the Cortex XSIAM tenant. Complex solutions and supported contributions usually require the Cortex XSIAM tenant and external tools. See [Content development environments](content-development-environments) for more information.

Use Visual Studio Code with the Cortex XSOAR extension when contributing content to Marketplace. The extension works with Cortex XSOAR and Cortex XSIAM.

Use the Cortex XSIAM tenant for these tasks:

* Create [playbooks](../playbooks).
* Create non-code entities, such as:
  * Issue fields, types, and layouts
  * Indicator fields, types, and layouts
  * Classifiers and mappers
  * Widgets
  * Dashboards
* Configure integration or script properties, including parameters, commands, arguments, and outputs, in the [YAML](../integrations-and-scripts/components/integration-metadata-yaml-file) file. You can also do this with the [Visual Studio Code extension](content-development-environments/visual-studio-code-extension).
* Test the user experience for developed content.

</details>

<details>

<summary>What programming languages do you support for integrations and scripts?</summary>

*   Python

    Python is the preferred development language because it provides a broad set of capabilities and tools. Cortex XSIAM supports Python 3. New contributions must use Python 3.7 or later.
*   PowerShell

    Cortex XSIAM supports PowerShell integrations and scripts.

</details>

<details>

<summary>Which operating systems are supported for development?</summary>

Use macOS or Linux for development. Some validation and testing flows use Bash and Docker.

On Windows, use a Linux virtual machine (VM) or [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).

</details>

<details>

<summary>What license applies to the Cortex XSIAM content repository?</summary>

The Cortex XSIAM content repository has an [MIT License](https://github.com/demisto/content/blob/master/LICENSE).

</details>

<details>

<summary>Why is my contributor license agreement pending?</summary>

All branch committers must sign the contributor license agreement (CLA). The CLA bot marks unsigned committers with a red X.

![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-98d17fcb0f7d72c0cdbf4992d64e975db914fa08%2Fd1ab12bc87bbe24b8e84e6389b0c7f8ee2faea724646efe62626a79ffc337b63.png?alt=media)

If the missing user appears on one of your commits, open the **Commits** tab in the pull request (PR). A commit was likely created with that user's identity. Try these actions:

1. If you have the missing user's credentials, sign the CLA, then select **recheck** at the bottom of the CLA message.
2. Add the missing user's email address to your GitHub email settings. Then select **recheck** at the bottom of the CLA message.
3. If the missing user is not a real user or is named `Root`, create a branch:
   1. In your local environment, copy the edited code to another location. You can usually copy the entire content pack.
   2. Check out the master branch.
   3. Create a new branch.
   4. Paste the copied code into the new branch.
   5. Commit and push the new branch.
   6. Open a pull request for the new branch.
4.  If the license or CLA status remains **Pending** after all contributors accept the CLA, recheck the CLA status using this link. Replace `[PRID]` with the PR ID:

    [https://cla-assistant.io/check/demisto/content?pullRequest=\[PRID\]](https://cla-assistant.io/check/demisto/content?pullRequest=%5BPRID%5D%20)

{% hint style="warning" %}
Close the old pull request and delete the old branch.
{% endhint %}

For more information, see the GitHub [Troubleshooting Guide](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/troubleshooting-commits/why-are-my-commits-linked-to-the-wrong-user).

</details>
