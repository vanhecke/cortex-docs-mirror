# Run linters and unit tests

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Content development environments > Set up a local development environment > Run linters and unit tests
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/content-development-environments/set-up-a-local-development-environment/run-linters-and-unit-tests
Products: cortex-xsiam
Summary: Run demisto-sdk linters and unit tests to verify your local Cortex XSIAM development environment.
Cortex XSIAM content ships with a HelloWorld integration that provides basic functionality and is useful for understanding how to create integrations.

It's located in the `Packs/HelloWorld/Integrations/HelloWorld` folder. `demisto-sdk` runs the linting and unit testing to verify the dev environment is working (including Python and Docker).

1.  Verify you are running inside the Poetry virtual environment.

    ```shell
    sb@dddd:~/demisto/content$ poetry shell
    (.venv) sb@dddd:~/demisto/content$
    ```
2.  Run the `demisto-sdk pre-commit` command on the `Packs/HelloWorld/Integrations/HelloWorld` folder using the `-i` option, or if you want to run against all the committed files in your branch you can use `demisto-sdk pre-commit -g`. It will run both the linters and pytest (unit testing).

    > **Note:**
> The tests run within a Docker container, so if the tests pass, it means that your development environment is up and running correctly.

    ```shell
    (venv) sb@dddd:~/demisto/content$ demisto-sdk pre-commit -i Packs/HelloWorld/Integrations/HelloWorld
    Running pre-commit using template /Users/sfainberg/dev/demisto/content/.pre-commit-config_template.yaml
    Running pre-commit with Python 3.11 on:
    Packs/HelloWorld/Integrations/HelloWorld/HelloWorld.py
    Packs/HelloWorld/Integrations/HelloWorld/HelloWorld.yml
    Packs/HelloWorld/Integrations/HelloWorld/HelloWorld_description.md
    Packs/HelloWorld/Integrations/HelloWorld/HelloWorld_image.png
    Packs/HelloWorld/Integrations/HelloWorld/HelloWorld_test.py
    Packs/HelloWorld/Integrations/HelloWorld/README.md
    Packs/HelloWorld/Integrations/HelloWorld/command_examples
    Packs/HelloWorld/Integrations/HelloWorld/test_data/get_alert.json
    Packs/HelloWorld/Integrations/HelloWorld/test_data/incident_note_list_command.json
    Packs/HelloWorld/Integrations/HelloWorld/test_data/ip_reputation.json
    DockerHook - Unable to find image docker.io/devtestdemisto/python3:3.11.10.115186-12dd7198e064c21c217cc72c87ddadd5. Creating image based on docker.io/demisto/python3:3.11.10.115186 - Could take 2-3 minutes at first
    check json...............................................................Passed
    check yaml...............................................................Passed
    check python ast.........................................................Passed
    check for merge conflicts................................................Passed
    debug statements (python)................................................Passed
    python tests naming......................................................Passed
    check for added large files..............................................Passed
    check for case conflicts.................................................Passed
    poetry-check.........................................(no files to check)Skipped
    pycln....................................................................Passed
    ruff-py3.11..............................................................Passed
    autopep8.................................................................Passed
    mypy-py3.11..............................................................Passed
    xsoar-lint...............................................................Passed
    pylint-in-docker-demisto/python3:3.11.10.115186..........................Passed
    pytest-in-docker-demisto/python3:3.11.10.115186..........................Passed
    validate-deleted-files...................................................Passed
    validate-content-paths...................................................Passed
    validate-conf-json...................................(no files to check)Skipped
    validate.................................................................Passed
    secrets..................................................................Passed
    merge-pytest-reports.....................................................Passed
    coverage-pytest-analyze..................................................Passed
    ```
