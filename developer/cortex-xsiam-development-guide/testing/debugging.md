---
description: Cortex XSIAM debugging guidance for logs, War Room, and IDE tools.
tags:
  - cortex-xsiam
---

# Debugging

Debug integrations and scripts to identify unexpected behavior. Use the following approaches to debug code in Cortex XSIAM.

### Printing to the War Room

Log messages to the War Room to help diagnose issues. Add the following code to an integration or script:

```python
error_msg = "Here's your completely broken code"
demisto.log(error_msg)
```

This code prints the message in the War Room. Remove debugging messages before you finalize the code.

### Debugging using the IDE

When messages and logs are insufficient, use a debugger to inspect code line by line or at breakpoints. See [Python debugging in Visual Studio Code](https://code.visualstudio.com/docs/python/debugging).

{% hint style="info" %}
Use the [Cortex XSIAM Visual Studio Code extension](../readme/content-development-environments/visual-studio-code-extension) when developing content.
{% endhint %}

### Python environment

1. Prepare a Python environment with the required base dependencies. Follow [Set up a local development environment](../readme/content-development-environments/set-up-a-local-development-environment).
2. Open the integration in a virtual environment using the [Cortex XSIAM Visual Studio Code extension](../../readme/content-development-environments/visual-studio-code-extension#UUID-d7fd8217-1650-6334-4962-493fce34f1af_section-idm461090704812003367092331445).

### Using `demistomock`

The content repository includes the [`demistomock.py` file](https://github.com/demisto/content/blob/master/Tests/demistomock/demistomock.py). It usually appears as the first import in an integration or script:

```python
import demistomock as demisto
from CommonServerPython import *
from CommonServerUserPython import *
```

Use the `demistomock` module to mock integration configuration, arguments, and commands.

| Function            | Description                                                        |
| ------------------- | ------------------------------------------------------------------ |
| `demisto.params()`  | Returns the connection details entered when creating the instance. |
| `demisto.command()` | Returns the command name.                                          |
| `demisto.args()`    | Returns the command arguments.                                     |

Apply the same approach when you need other functions. For example, `demistomock` defines the following `params` function:

```python
def params():
    return {}
```

This function returns an empty dictionary when you run the Python file. Add the connection credentials needed to connect to the instance:

```python
def params():
    return {
        "credentials":{
            "identifier": "demisto",
            "password": "password"
        },
        "server": "https://1.2.3.4/",
        "insecure": True
    }
```

Commands such as the following then retrieve those values:

```python
    params: dict = demisto.params()
    username = params.get('credentials').get('identifier')  # demisto
    password = params.get('credentials').get('password')  # password
    verify_certificate = not params.get('insecure', False)
```

Retrieve their values from the mock.

This process mocks `demisto`.

Verify that every Cortex XSIAM function used by the tested functions is mocked correctly. Then use the IDE debugger or `ipdb` to debug the code as you would any Python file.
