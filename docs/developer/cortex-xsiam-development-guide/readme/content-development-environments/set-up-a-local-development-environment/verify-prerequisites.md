# Verify prerequisites

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Set up a local development environment > Verify prerequisites
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-local-development-environment/verify-prerequisites
Products: cortex-xsiam
Summary: Verify Cortex XSIAM, GitHub, and Docker prerequisites before setting up local development.
Verify the following prerequisites:

* **Cortex XSIAM:** Ensure you have an active Cortex XSIAM tenant and review [Contribution requirements](../../../contributing-content/contribution-requirements.md).
* **GitHub:** Go to [GitHub](https://github.com/) and sign in or sign up for an account.
*   **Docker:** Make sure Docker is installed on your system and is working correctly by running the `hello-world` container:

    ```shell
    sb@dddd:~/demisto$ docker run --rm hello-world
    Hello from Docker!
    This message shows that your installation appears to be working correctly.

    [... output omitted for brevity ...]

    For more examples and ideas, visit:
     https://docs.docker.com/get-started/

    sb@dddd:~/demisto$
    ```

> **Note:** If you are using Windows with Windows Subsystem for Linux (WSL) 2, you can still use Docker Desktop from WSL. See [here](https://docs.docker.com/desktop/windows/wsl/#enabling-docker-support-in-wsl-2-distros) for details.
