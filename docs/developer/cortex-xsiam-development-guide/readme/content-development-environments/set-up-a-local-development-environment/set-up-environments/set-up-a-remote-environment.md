# Set up a remote environment

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Set up a local development environment > Set up environments > Set up a remote environment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-local-development-environment/set-up-environments/set-up-a-remote-environment
Products: cortex-xsiam
Summary: Set up a remote development environment using VS Code Dev Containers, Docker, and WSL.
Follow these steps to set up a fully configured remote environment with [VS Code Dev Containers](https://code.visualstudio.com/docs/remote/containers).

### Verify prerequisites

* **VS Code:**
  1. Download and install [VS Code](https://code.visualstudio.com/download).
  2. Install the [Remote Development pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).\
     If you are not familiar with VS Code, follow the [VS Code getting started guide](https://code.visualstudio.com/docs/introvideos/basics).
* **Docker:** Follow the instructions [here](https://code.visualstudio.com/docs/remote/containers#_installation) to install Docker to your operating system.
  * Windows: Docker Desktop 2.0+ on Windows 10 Pro/Enterprise. Windows 10 Home (2004+) requires Docker Desktop 2.3+ and the WSL 2 back-end.
  * macOS: Docker Desktop 2.0+.
  * Linux: Docker CE/EE 18.06+ and Docker Compose 1.21+

### Install and enable WSL and Docker

For Windows users, we recommend using Windows Subsystem for Linux (WSL) for better performance.

1. [Install WSL](https://code.visualstudio.com/docs/remote/wsl#_installation).
2. [Open WSL in VS Code](https://code.visualstudio.com/docs/remote/wsl#_open-a-remote-folder-or-workspace).
3. [Enable Docker support](https://docs.docker.com/desktop/windows/wsl/#enabling-docker-support-in-wsl-2-distros).
4.  Verify `WSL 2` is installed by running:

    ```powershell
    wsl --list --verbose
    ```

    Verify the installed distribution is running `WSL 2`.

    To change versions, use the command:

    ```powershell
    wsl --set-version <distro name> 2
    ```

    Replace `<distro name>` with the name of the Linux distribution that you want to update. For example, `wsl --set-version Ubuntu 2` sets your Ubuntu distribution to use WSL 2.

### Clone the repository

You can clone the terminal and work directly with VS Code. To work with GitHub in VS Code, follow the instructions [here](https://code.visualstudio.com/docs/editor/github#_setting-up-a-repository).

#### **Open the repository in VS Code**

If you already cloned the repository with VS Code, open the dev container directly.

1. In VS Code, go to File > Open Folder.
2. Select your GitHub repository.

#### **Open the Dev Container**

1.  Click the green button.

    
2. Click **Reopen in Container**.
3. It may take a few minutes until the Dev Container is ready.

### Troubleshooting

#### **Docker performance issues**

* For Windows, use WSL2.
* Update Docker.
* Disable **Autosave** in VS Code.

Since Docker is not native to Mac or Windows, there may be performance issues.

#### **Errors opening the dev container**

* Update Docker.
*   Clean up Docker.

    ```bash
    docker system prune -a --volumes
    ```
