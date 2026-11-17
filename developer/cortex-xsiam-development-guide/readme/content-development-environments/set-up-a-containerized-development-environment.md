---
description: >-
  Set up a Docker-based Cortex XSIAM content development environment with Visual
  Studio Code and Dev Containers.
tags:
  - cortex-xsiam
---

# Set up a containerized development environment

Set up a [development environment in a Docker container](https://code.visualstudio.com/docs/remote/containers) to develop content in the [demisto/content](https://github.com/demisto/content) repository. The environment includes the required tools and dependencies.

### Requirements for a containerized development environment

Install these components on the host machine. See [System Requirements](https://code.visualstudio.com/docs/devcontainers/containers#_system-requirements) for details.

* [Docker](https://www.docker.com/get-started)
* [Visual Studio Code](https://code.visualstudio.com/)
* [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

The [devcontainer.json](https://github.com/demisto/content/blob/master/.devcontainer/devcontainer.json) file recommends this host configuration:

* Four CPUs
* 8 GB of memory
* 32 GB of free disk space

You also need a forked and cloned [content repository](https://code.visualstudio.com/docs/devcontainers/containers#_installation) on the host machine.

### Install a containerized development environment

Install Docker, Visual Studio Code, and the Dev Containers extension. Follow the [Visual Studio Code installation instructions](https://code.visualstudio.com/docs/devcontainers/containers#_installation).

#### Open the repository

1. In Visual Studio Code, select **File** → **Open Folder**.
2. Select the cloned/forked repository.
3. Create a branch for your development.

#### Open the development container

1.  In Visual Studio Code, select the remote indicator.

    ![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-f6b8560fd2e51df8bfcdf809a74b6066a1d0e68b%2F372e5547db9c48a08862a8512957fdfdb30aa5a4390a3cc250b26db48bb0f972.png?alt=media)
2.  Select **Reopen in Container**. Alternatively, open the Command Palette and search for `Reopen in Container`.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>The development container can take several minutes to become ready.</p></div>

### Use a containerized development environment

When the development container is ready, Visual Studio Code opens a new window with the content repository.

![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-ef8ab8d2c54802e8b0c1576c0dc45120c014c34f%2Fb50371a7b5428aa0e6ea0d541c302fc61b5cd5041e66dc8c6e5cc75b3018e7bf.png?alt=media)

The environment includes `demisto-sdk`, `zsh`, `git`, `pyenv`, and `poetry`. It also includes required system and Python dependencies, plus recommended extensions such as the [Cortex XSOAR Visual Studio Code Extension](https://xsoar.pan.dev/docs/concepts/vscode-extension).

### Troubleshoot containerized development environment errors

If the development container does not open, try these actions:

* Update Docker
* Clean up Docker by running `docker system prune -a --volumes`

{% hint style="warning" %}
This command removes unused Docker data, including volumes. It can permanently delete local container data.
{% endhint %}
