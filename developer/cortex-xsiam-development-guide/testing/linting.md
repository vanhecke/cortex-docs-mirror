---
description: Cortex XSIAM guidance for linting content and finding code issues.
tags:
  - cortex-xsiam
---

# Linting

The build process runs linters to detect common programming, style, and security issues. Linters run only with the package directory structure.

Run all linters with the [pre-commit](https://app.gitbook.com/s/nozw5MT5S8KZD2eF8roV/demisto-sdk-guide/demisto-sdk-commands/pre-commit) command.

{% hint style="info" %}
This script also runs pytest. See [Unit Testing](unit-testing).
{% endhint %}

An example of the result from running pre-commit checks on the HelloWorld package:

```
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

### Flake8

[Flake8](https://flake8.pycqa.org/en/latest/) is a basic linter that runs without all dependencies and detects common errors. It also enforces the standard Python PEP 8 formatting style. In rare cases, disable an error or warning by adding an inline comment on the affected line:

```python
#  noqa: <error-id>
```

For example:

```python
example = lambda: 'example'  # noqa: E731
```

Always include the disabled error code in an inline comment. Other errors on the same line are still reported. For more information, see [In-line Ignoring Errors](https://flake8.pycqa.org/en/latest/user/violations.html#in-line-ignoring-errors).

### Pylint

[Pylint](https://pypi.org/project/pylint/) is similar to Flake8 but detects additional errors. It runs with error reporting only. Pylint requires dependent modules, so it runs in a Docker image with all dependencies, like pytest unit tests. In rare cases, disable an error or warning by adding an inline comment on the affected line:

```python
# pylint: disable=<error-name>
```

For example:

```python
a, b = ... # pylint: disable=unbalanced-tuple-unpacking
```

You can also disable and enable an entire code block. For example, `CommonServerPython.py` includes:

```python
# pylint: disable=undefined-variable
if IS_PY3:
    STRING_TYPES = (str, bytes)  # type: ignore
    STRING_OBJ_TYPES = (str)
else:
    STRING_TYPES = (str, unicode)  # type: ignore
    STRING_OBJ_TYPES = STRING_TYPES  # type: ignore
# pylint: enable=undefined-variable
```

{% hint style="info" %}
Pylint accepts the error name and error code in inline disable comments. Use the error name because it is easier to understand.
{% endhint %}

For more information, see [messages control](https://pylint.readthedocs.io/en/latest/user_guide/messages/message_control.html).

For classes that generate members dynamically, such as Google API classes, Pylint can generate multiple `no-member` errors because it cannot detect the class members. Add a `.pylintrc` file with the following configuration:

```ini
[TYPECHECK]

ignored-classes=<Class Name List>
```

For an example, see the [Gmail `.pylintrc` file](https://github.com/demisto/content/blob/fe2bd5cddc6e521e08ef65fcd456a4214f8c4d93/Integrations/Gmail/.pylintrc).

### mypy

[mypy](https://mypy-lang.org/) uses type annotations to detect common code errors. It includes type information for many popular libraries through the typeshed project. You can also define annotations for your own functions and data structures. Python 3.6 and later support type annotations as a language feature. Earlier versions use comments for type annotations.

mypy runs in a relatively aggressive mode and checks functions without type definitions. This can cause additional errors. If needed, ignore an error with an inline comment:

```python
# type: ignore[<error-name>]
```

For example:

```python
a = 1
b = "2"
a = b  # type: ignore[assignment]
```

{% hint style="info" %}
**Note**

mypy introduced the `ignore[<error-name>]` syntax in version 0.730. See [Error code docs](https://mypy.readthedocs.io/en/latest/error_codes.html). Older code can contain `type: ignore` without an error name. Do not use this style because it ignores all errors, including unexpected serious errors.
{% endhint %}

If you receive a `Need type annotation` error, define the missing variable type instead of adding an `ignore` comment. This usually occurs when mypy cannot infer the type of an empty dictionary or list. Define the type as `dict` or `list`:

```python
my_list: list = []
```

If you know the list item type, specify it with the `list` type constructor. For example, use the following for a list of strings:

```python
my_list: list[str] = []
```

{% hint style="info" %}
Import types other than `list`, `dict`, `str`, `int`, and `tuple` from the `typing` module.
{% endhint %}

Read more about [mypy](https://mypy.readthedocs.io/en/latest/index.html).

### Bandit

[Bandit](https://github.com/PyCQA/bandit) detects common security issues in Python code.

Bandit runs with a `HIGH` confidence level. If it reports a false positive, exclude the code with the `# nosec` comment. For more information, see [Bandit exclusions](https://github.com/PyCQA/bandit#exclusions).

### XSOAR linter

The XSOAR linter is a custom linter based on Pylint. It detects violations of Cortex XSIAM code standards. The linter uses the Pylint plug-in loading capability and reports only custom Cortex XSIAM errors and warnings. In rare cases, disable an error or warning with an inline comment on the affected line:

```python
# pylint: disable=<error-name>
```

For example:

```python
print('Success!') # pylint: disable=print-exists
```

You can also disable and enable an entire code block. The following example is from `CommonServerPython.py`:

```python
# pylint: disable=sys-exit-exists
if IS_PY3:
    pass
else:
    sys.exit(1)
# pylint: enable=sys-exit-exists
```

{% hint style="info" %}
Pylint accepts the error name and error code in inline disable comments. Use the error name because it is easier to understand.
{% endhint %}
