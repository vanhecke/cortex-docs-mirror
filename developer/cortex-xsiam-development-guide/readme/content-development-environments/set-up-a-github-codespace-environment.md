---
description: >-
  Steps for setting up a GitHub Codespaces development environment in Cortex
  XSIAM.
tags:
  - cortex-xsiam
---

# Set up a GitHub Codespace environment

Set up a personal Codespace to develop Cortex XSIAM content.

### GitHub Codespaces

[GitHub Codespaces](https://github.com/features/codespaces) are cloud-based development environments. They provide remote environments with preinstalled tools and dependencies through a development container.

GitHub hosts each Codespace under your GitHub account. You can access it from any computer.

#### Cost and limitations

GitHub provides a free Codespaces quota. GitHub Pro users receive a higher quota.

Your quota is based on the hours that your Codespace runs. For included quota and paid usage options, see the [GitHub documentation](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#monthly-included-storage-and-core-hours-for-personal-accounts).

GitHub sends email notifications when you use 75%, 90%, and 100% of your quota. View quota usage in GitHub **Settings** → **Billing and plans**. For more information, see [Viewing your GitHub Codespaces usage](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/viewing-your-github-codespaces-usage).

{% hint style="info" %}
Codespaces created from the content repository or its forks use four cores by default.
{% endhint %}

### Create a Codespace

1. Sign in to your GitHub account. Create an account if you do not have one.
2. Open the [content repository](https://github.com/demisto/content).
3. Fork the repository to your account:
   1. Select **Fork** in the upper-right corner.
   2. Select your account as the owner. Keep the repository name unchanged.
   3. Keep the **Copy the master branch only** option selected.
   4.  Select **Create fork**.

       ![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-5782cbe2974b2fc44c8181627f4ba0d8eb720716%2F4dc1d2ed3436678156f9bc7bc67df0267e2c878844d31744a8d5429682cab448.gif?alt=media)
4. Wait for GitHub to open your forked repository.
5. Create a branch in your fork and give it a meaningful name.
6.  Select **Code**, open the **Codespaces** tab, then select **Create codespace on** your branch.

    ![create-a-new-codespace.gif](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-8f556bcf6f32d8d41940163c43e513421a27d11c%2F81d67d7800b73a29e901a8131f049ebfe2fffe52e96bbf4a7c4ff903f2bbda50.gif?alt=media)

    If **This Codespace is requesting additional permissions** appears, select **Continue without authorizing**.
7.  Select **New Codespace**.

    Codespace creation can take several minutes.

### **Configure an IDE**

<details>

<summary>Browser-based Visual Studio Code</summary>

GitHub provides a browser-based Visual Studio Code editor. It is automatically configured, authenticated, and connected to your Codespace through your GitHub account.

To open the editor, open your forked repository. Select **Code**, open the **Codespaces** tab, then select the newly created Codespace. The Codespace has a randomly generated name.

The Codespace can take several minutes to initialize. This delay occurs only when you first open it.

After initialization, GitHub opens the IDE. You can then start developing content.

![open-codespace-in-browser.gif](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-86d0671754c4961feb01143c7e89ea0f4d6c992c%2F76cb85f138ac09395b636163fea9311227e40a6e21db11bf08a11900d90204b0.gif?alt=media)

</details>

<details>

<summary>Visual Studio Code (local)</summary>

To connect from local Visual Studio Code and use the [Visual Studio Code extension](visual-studio-code-extension), install the official [GitHub Codespaces extension](https://marketplace.visualstudio.com/items?itemName=GitHub.Codespaces).

For installation and configuration instructions, see [Using GitHub Codespaces in your local development environment](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code). Skip **Creating a Codespace in VS Code** because you already created a Codespace.

</details>

<details>

<summary>JetBrains IDEs (PyCharm, IntelliJ IDEA, etc.) (local)</summary>

To connect from a JetBrains IDE, install and configure [JetBrains Gateway](https://www.jetbrains.com/remote-development/gateway).

For installation and configuration instructions, see [Using GitHub Codespaces in your JetBrains IDE](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-your-jetbrains-ide).

</details>

### Develop content

After you connect your IDE to the Codespace, start developing content. The environment includes the tools and dependencies needed for Cortex XSIAM content development. You do not need to configure SSH keys or other credentials because the Codespace uses your GitHub account for authentication.

### Additional resources

For more information, see the [GitHub Codespaces documentation](https://docs.github.com/en/codespaces).
