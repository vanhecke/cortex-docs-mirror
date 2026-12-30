# Visual Studio Code extension

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Visual Studio Code extension
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/visual-studio-code-extension
Products: cortex-xsiam
Summary: Use Visual Studio Code extension to design and author scripts and integrations for Cortex XSIAM directly from VS Code.
The Cortex XSOAR extension for Visual Studio Code works with Cortex XSOAR and Cortex XSIAM. Use it to design and author Cortex XSIAM scripts and integrations directly in Visual Studio Code. The extension provides autocomplete for Cortex XSIAM and Python functions. It also provides `demisto-sdk` commands to format, lint, and validate packs. You can use it to set up virtual environments for integrations and scripts.

> **Note:** Clone or fork the GitHub content repository. Keep the default folder name, `content`. Run the Visual Studio Code extension from the content repository folder. Otherwise, the `command 'xsoar.updateDSDK'` error appears.

### Prerequisites

* Python 3.9 or later
* [Visual Studio Code](https://code.visualstudio.com/Download)
*   Docker

    See the [Visual Studio Code instructions](https://code.visualstudio.com/docs/remote/containers#_installation) to install Docker.

### Install the extension

Install the extension from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=CortexXSOARext.xsoar). On Windows, open the Command Palette with `Ctrl+Shift+P`, then select **Connect to WSL**.

### Configuration

Keep `xsoar.autoFindProblems.readProblems` set to `false`, which is the default. This setting improves performance. When set to `true`, the extension runs `demisto-sdk validate` each time you save a file.

### Commands

Extension commands begin with `XSOAR`. For example:

* `XSOAR: Demisto-SDK Validate/Update Release Notes...`: Run `demisto-sdk` commands.
* `XSOAR: Configure XSOAR unit tests`: Configure integration unit tests.
* `XSOAR: Configure XSOAR connection`: Configure environment variables for `demisto-sdk`.

### Set up your development environment

#### Remote development

For a configured remote development environment, use a [local development environment](set-up-a-local-development-environment.md), [GitHub Codespace](set-up-a-github-codespace-environment.md), or [containerized development environment](set-up-a-containerized-development-environment.md). The containerized environment includes the extension by default.

#### Local development

On Linux, macOS, or Windows Subsystem for Linux 2 (WSL 2), the extension can set up your development environment automatically. Run `XSOAR: install local development environment` from the [Visual Studio Code Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette), or right-click the file and select the command.

To install dependencies manually, follow [this guide](https://github.com/demisto/content-docs/blob/master/docs/concepts/dev-setup.md#option-3-manual-setup) through the Bootstrap step.

### Set up an integration or script environment

Each Cortex XSIAM integration or script runs in a separate environment with its own dependencies. Set up its environment to debug it and run unit tests. You can also open the environment in a new workspace with a virtual environment for autocomplete.

#### Set up the environment

1. Navigate to the integration or script.
2. Right-click the integration or script, then select **Setup integration/script environment**.
3. In the dialog box, select the current workspace or a new workspace with a virtual environment.

The current workspace is faster to set up, but some integrations might not have autocomplete. A new workspace takes longer to open, but provides autocomplete for all integrations. Both options let you debug integrations and scripts, run unit tests, and identify problems in the IDE.

### Debug an integration or script

1. [Set up the integration or script environment](https://github.com/demisto/content-docs/blob/master/docs/concepts/vscode-extension.md#open-integrations-and-scripts-in-python-virtual-environment).
2. Review [Debugging using your IDE](https://github.com/demisto/content-docs/blob/master/docs/integrations/debugging#Debugging%20using%20your%20IDE).
3. Open **Run and Debug** and verify that `Docker: debug (<integration>)` is selected.
4. Select the start debugging arrow or press `F5`.

> **Note:** If one or more Python packages fail to install, setup continues. The extension creates the virtual environment with the packages that installed successfully.

### Troubleshoot setup failures

#### Integration or script environment setup fails

* Verify Docker is running.
* Verify the **Allow the default Docker socket to be used (requires password)** option is enabled in Docker advanced settings.
* If Docker is running, [prune unused Docker objects](https://docs.docker.com/config/pruning/) or [sign in to Docker](https://www.docker.com/blog/seamless-sign-in-with-docker-desktop-4-4-2/) to avoid the [Docker pull rate limit](https://docs.docker.com/docker-hub/download-rate-limit/).
