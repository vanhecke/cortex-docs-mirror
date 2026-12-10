---
description: Cortex XSIAM guidance for writing and running unit tests.
tags:
  - cortex-xsiam
---

# Unit testing

Use unit tests to test small code units in isolation and with deterministic results. Mock external APIs rather than calling them directly. Use test playbooks to test interactions with external APIs.

Unit testing supports Python and PowerShell. This topic covers Python. For PowerShell guidance, see [Unit testing in PowerShell](../integrations-and-scripts/developing/powershell).

Before you begin, [set up the development environment](../readme/content-development-environments/set-up-a-local-development-environment) and the [integration and script environment](../readme/content-development-environments/visual-studio-code-extension) in Visual Studio Code (VS Code).

Develop integrations and automation scripts using a [package directory structure](../integrations-and-scripts/components/integration-directory-structure). Keep the YAML file in a separate directory from the Python file.

{% hint style="info" %}
Use VS Code with the [Cortex XSOAR extension](https://marketplace.visualstudio.com/items?itemName=CortexXSOARext.xsoar) to write, run, and debug unit tests locally with the matching image. You can also use another IDE, such as PyCharm. In PyCharm, select the [Poetry environment interpreter](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html) and enable [pytest](https://www.jetbrains.com/help/pycharm/pytest.html).
{% endhint %}

### Use `main` in the integration or script

Unit tests import the integration or script file. Prevent the file from running when a test imports it. Define a `main` function and call it only when Cortex XSIAM runs the integration or script. Cortex XSIAM sets `__name__` to `builtins`, so add the following code:

```python
if __name__ == "builtins":
    main()
```

### Write unit tests

Write unit tests in a separate Python file named `INTEGRATION_NAME_test.py`. Name each test function `test_$FUNCTION_TESTED_NAME`. For test formats, see the [pytest documentation](https://docs.pytest.org/en/latest/contents.html). For an example, see the [Proofpoint TAP v2 integration tests](https://github.com/demisto/content/blob/master/Packs/ProofpointTAP/Integrations/ProofpointTAP_v2/ProofpointTAP_v2_test.py).

### Use a Docker network for unit tests

Unit-test containers do not have network access by default. If an integration or script needs network access during testing, see the [.pack-ignore documentation](../contributing-content/content-pack-structure).

### Mock dependencies in unit tests

Use `pytest-mock` to mock dependencies. It is enabled by default and installed in the base environment. Pass a `mocker` object to the test function. Use it to mock the `demisto` object and external APIs. See an [example using a mocker object](https://github.com/demisto/content/blob/master/Packs/CommonScripts/Scripts/ParseEmailFiles/ParseEmailFiles_test.py).

### Run unit tests

#### Run unit tests from the command line

Run unit tests from the command line within the virtual environment:

```shell
pytest -v
```

![Terminal output from a unit test run](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-ece7b5ef05dd8e0de95d83f264b798454e843a85%2F986a95c4cbe43d6d29b84df8f6988523fb3b4ff5057ea21e2bdfb9daa777589b.png?alt=media)

Or run tests outside the virtual environment:

```shell
pipenv run pytest -v
```

#### Run unit tests with Docker

The build runs unit tests in the Docker image used by the integration or script. To run tests locally as the build does, run the [pre-commit command](https://app.gitbook.com/s/nozw5MT5S8KZD2eF8roV/demisto-sdk-guide/demisto-sdk-commands/pre-commit).

Run the command with `-h` to view available options.

#### Use remote Docker for unit tests

When running unit tests in Docker, you can use a remote Docker engine over SSH. For example, use a Docker engine on a remote Linux cloud machine. This helps when testing advanced integrations that require Linux, such as the Rasterize integration that uses Chrome. Set the `DOCKER_HOST` environment variable to an SSH connection URL.

For example:

`DOCKER_HOST=ssh://myuser@myhost.com demisto-sdk pre-commit -i Packs/rasterize/Integrations/rasterize`

Verify that you can connect to the target machine over SSH without a password prompt. For details, see [Passwordless SSH using public-private key pairs](https://www.redhat.com/sysadmin/passwordless-ssh).

To use a Google Cloud Platform (GCP) machine through an IAP tunnel, see [Remote to a VM over an IAP tunnel with VS Code](https://medium.com/@albert.brand/remote-to-a-vm-over-an-iap-tunnel-with-vscode-f9fb54676153). Add a suitable `Host` entry to `~/.ssh/config`, then use it in the `DOCKER_HOST` environment variable.

### Common unit testing use cases

### Test multiple input and output values

Most functions have edge cases. Test each edge case. For example:

```python
def convert_string_to_type(string: str) -> Union[str, bool, int]:
    """
    Converts the input string to it's object type
    :param string: The input string
    :return: The converted object
    """
    if string.isnumeric():
        return int(string)
    elif string in ['true', 'false', 'True', 'False']:
        return bool(string)
    return string
```

A basic unit test might look like this:

```python
def test_convert_string_to_type():
    from File import convert_string_to_type
    string = 'true'
    assert convert_string_to_type(string) == True
    
    string = '432'
    assert convert_string_to_type(string) == 432

    string = 'str'
    assert convert_string_to_type(string) == 'str'
```

Use the `@pytest.mark.parametrize` fixture to test this function:

```python
@pytest.mark.parametrize('string, output', [('true', True), ('432', 432), ('str', 'str')])
def test_convert_string_to_type(string, output):
    assert convert_string_to_type(string) == output
```

Declare inputs and outputs using this format: `'input, output', [(case1_input, case1_output), (case2_input, case2_output), ...]`. You can provide more than two variables.

After declaring the variables and values, pass them to the test function. In this example, the test function receives `string` and `output`.

For details, see [how to parametrize fixtures and test functions](https://docs.pytest.org/en/latest/how-to/parametrize.html). You can also view an [example using the parametrize fixture](https://github.com/demisto/content/blob/master/Packs/CommonScripts/Scripts/ExtractDomainFromUrlFormat/ExtractDomainFromUrlFormat_test.py#L7).

### Test exceptions

When a function raises an exception, test the exception type and message. For example:

```python
def function():
    raise ValueError('this is an error msg')
```

Import `raises` from pytest:

```python
from pytest import raises
```

Then test the exception:

```python
def test_function():
    from File import function
    with raises(ValueError, match='this is an error msg'):
        function()
```

The test passes when the function raises a `ValueError` with the expected message.

### Troubleshoot unit tests

* By default, `demisto-sdk pre-commit` prints minimal output. If it fails without a clear reason, run it with `-v` for verbose output.
*   The script creates a container image for pytest and pylint. The image name follows this format: `devtest<origin-image>-[deps hash]`. For example: `devtestdemisto/python:1.3-alpine-1b9f5bee16a24c3f5463e324c1bb075`. To inspect the image, use `docker run`:

    ```shell
    docker run --rm -it devtestdemisto/python:1.3-alpine-1b9f5bee16a24c3f5463e324c1bb075e sh
    ```
