# Set up a GitHub Codespace environment

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Set up a GitHub Codespace environment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-github-codespace-environment
Products: cortex-xsiam
Summary: Steps for setting up a GitHub Codespaces development environment in Cortex XSIAM.
Set up a personal Codespace to develop Cortex XSIAM content.

### GitHub Codespaces

[GitHub Codespaces](https://github.com/features/codespaces) are cloud-based development environments. They provide remote environments with preinstalled tools and dependencies through a development container.

GitHub hosts each Codespace under your GitHub account. You can access it from any computer.

#### Cost and limitations

GitHub provides a free Codespaces quota. GitHub Pro users receive a higher quota.

Your quota is based on the hours that your Codespace runs. For included quota and paid usage options, see the [GitHub documentation](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#monthly-included-storage-and-core-hours-for-personal-accounts).

GitHub sends email notifications when you use 75%, 90%, and 100% of your quota. View quota usage in GitHub **Settings** → **Billing and plans**. For more information, see [Viewing your GitHub Codespaces usage](https://docs.github.com/en/billing/managing-billing-for-github-codespaces/viewing-your-github-codespaces-usage).

> **Note:** Codespaces created from the content repository or its forks use four cores by default.

### Create a Codespace

1. Sign in to your GitHub account. Create an account if you do not have one.
2. Open the [content repository](https://github.com/demisto/content).
3. Fork the repository to your account:
   1. Select **Fork** in the upper-right corner.
   2. Select your account as the owner. Keep the repository name unchanged.
   3. Keep the **Copy the master branch only** option selected.
   4.  Select **Create fork**.

       
4. Wait for GitHub to open your forked repository.
5. Create a branch in your fork and give it a meaningful name.
6.  Select **Code**, open the **Codespaces** tab, then select **Create codespace on** your branch.

    [image: create-a-new-codespace.gif]

    If **This Codespace is requesting additional permissions** appears, select **Continue without authorizing**.
7.  Select **New Codespace**.

    Codespace creation can take several minutes.

### **Configure an IDE**

**Browser-based Visual Studio Code**

GitHub provides a browser-based Visual Studio Code editor. It is automatically configured, authenticated, and connected to your Codespace through your GitHub account.

To open the editor, open your forked repository. Select **Code**, open the **Codespaces** tab, then select the newly created Codespace. The Codespace has a randomly generated name.

The Codespace can take several minutes to initialize. This delay occurs only when you first open it.

After initialization, GitHub opens the IDE. You can then start developing content.

[image: open-codespace-in-browser.gif]

**Visual Studio Code (local)**

To connect from local Visual Studio Code and use the [Visual Studio Code extension](visual-studio-code-extension.md), install the official [GitHub Codespaces extension](https://marketplace.visualstudio.com/items?itemName=GitHub.Codespaces).

For installation and configuration instructions, see [Using GitHub Codespaces in your local development environment](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-visual-studio-code). Skip **Creating a Codespace in VS Code** because you already created a Codespace.

**JetBrains IDEs (PyCharm, IntelliJ IDEA, etc.) (local)**

To connect from a JetBrains IDE, install and configure [JetBrains Gateway](https://www.jetbrains.com/remote-development/gateway).

For installation and configuration instructions, see [Using GitHub Codespaces in your JetBrains IDE](https://docs.github.com/en/codespaces/developing-in-codespaces/using-github-codespaces-in-your-jetbrains-ide).

### Develop content

After you connect your IDE to the Codespace, start developing content. The environment includes the tools and dependencies needed for Cortex XSIAM content development. You do not need to configure SSH keys or other credentials because the Codespace uses your GitHub account for authentication.

### Additional resources

For more information, see the [GitHub Codespaces documentation](https://docs.github.com/en/codespaces).
