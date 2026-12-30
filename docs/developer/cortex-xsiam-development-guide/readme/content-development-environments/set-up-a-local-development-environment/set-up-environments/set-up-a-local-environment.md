# Set up a local environment

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Set up a local development environment > Set up environments > Set up a local environment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-local-development-environment/set-up-environments/set-up-a-local-environment
Products: cortex-xsiam
Summary: Set up a local Cortex XSIAM development environment with pyenv, Poetry, Node.js, pipx, and Demisto SDK.
### Verify your operating system folder structure

If you are using Windows with WSL and your code resides in a shared folder on the Windows tree (`/mnt/c/code/demisto`), verify the folder is set to be case-sensitive.

### Install pyenv and Python

You need Python 3 installed on your system. We recommend using `pyenv`.

1.  Verfiy `pyenv` is installed and the `eval "$(pyenv init -)"` expression is placed in your shell configuration (`~/.bashrc` or `~/.zshrc`).

    ```shell
    sb@dddd:~/demisto$ eval "$(pyenv init -)"
    sb@dddd:~/demisto$ pyenv -v
    pyenv 1.2.15
    sb@dddd:~/demisto$~/demisto$
    ```

    See more details about [pyenv installation](https://github.com/pyenv/pyenv#installation). Either Homebrew for macOS or the automatic installer on Linux/WSL works.
2.  If the required version of Python is missing, you need to install it. Because `pyenv` compiles CPython, you may need some libraries. See more [troubleshooting info](https://github.com/pyenv/pyenv/wiki/Common-build-problems).

    For example, install Python 3.10.5.

    ```shell
    sb@dddd:~/demisto$ pyenv install 3.10.5
    Downloading Python-3.10.5.tar.xz...
    -> https://www.python.org/ftp/python/3.10.5/Python-3.10.5.tar.xz
    Installing Python-3.10.5...
    Installed Python-3.10.5 to /home/sb/.pyenv/versions/3.10.5

    sb@dddd:~/demisto$ pyenv versions
      3.10.5
    sb@dddd:~/demisto$
    ```

### Install Poetry

1. Install [Poetry](https://python-poetry.org/docs/master/#installing-with-the-official-installer).
2.  Once you set up your development environment, you can activate Poetry with the `poetry shell` command. Include `(.venv)` in front of the prompt. Note that the shell command is available in a [plugin](https://github.com/python-poetry/poetry-plugin-shell).

    ```shell
    sb@dddd:~/demisto/content$ poetry shell
    (.venv) sb@dddd:~/demisto/content$
    ```

    > **Note:**
> You can leave the Poetry virtual environment using the deactivate command:
> ```
> (.venv) sb@dddd:~/demisto/content$ deactivate
>     sb@dddd:~/demisto/content$
>
> ```

### Install the nvm package manager

1. Install the [nvm package manager](https://github.com/nvm-sh/nvm#install--update-script).
2. Run `nvm install node`.

### Install pipx

Pipx is a package that enables you to install and run the Python application globally in an isolated Python environment.

To install Pipx, run the following commands:

```shell
pip install --user pipx
pipx ensurepath
```

### Install demisto-sdk

Demisto SDK is a tool that assists in the contribution process. It helps you to generate a [content pack](../../../../contributing-content/content-pack-structure.md), maintain your files, and validate them before committing to the branch.

1. Install Demisto SDK using the pipx command `pipx install demisto-sdk --force`.
2. To verify you have the latest version of the SDK, run: `demisto-sdk --version`.

### Run the bootstrap script

Before running the bootstrap script that creates the virtual environment, set up `pyenv` to work correctly in the content folder you just cloned.

Initially, no local Python interpreter has been set via `pyenv`.

```shell
sb@dddd:~/demisto$ cd content
sb@dddd:~/demisto/content$ pyenv local
pyenv: no local version configured for this directory
```

1.  Set `pyenv` to use the latest version of Python 3 you previously installed and verify that everything is set correctly.

    ```shell
    sb@dddd:~/demisto/content$ pyenv local 3.10.5

    sb@dddd:~/demisto/content$ pyenv local
    3.10.5

    sb@dddd:~/demisto/content$ which python3
    /home/sb/.pyenv/shims/python3

    sb@dddd:~/demisto/content$ python3 -V
    Ptyhon 3.10.5
    ```
2. Run the bootstrap script\
   The bootstrap script sets up a pre-commit hook that validates your modified files before committing. It also sets up a Python virtual environment for development with the package requirements for Python 3.\
   If you are using WSL and you see errors about "python.exe" being called, disable it in the App Execution Alias (see [more details](https://superuser.com/questions/1437590/typing-python-on-windows-10-version-1903-command-prompt-opens-microsoft-stor)).
   1.  Run the script from the root directory of the source tree: `.hooks/bootstrap`.

       ```shell
       sb@dddd:~/demisto/content$ .hooks/bootstrap
       Installing 'pre-commit' hooks
       =======================
       Configure poetry to install virtual environment in the project repo (will be available in (.venv)
       Check if poetry files are valid
       All set!
       Installing dependencies...
       Detected local env.
       Installing dependencies from lock file

       No dependencies to install or update
       ==========================
       Done setting up virtualenv with poetry
       Activate the venv by running: poetry shell
       Deactivate by running: deactivate
       =======================
       Running: npm install ...

       up to date, audited 230 packages in 1s
       ```
   2. After the bootstrap script completes, install an extra [plugin](https://github.com/python-poetry/poetry-plugin-shell) to get poetry shell to work by running **`poetry self add poetry-plugin-shell`**.
   3. After the plugin script completes, activate the newly created virtual environment by running **`poetry shell`**.
