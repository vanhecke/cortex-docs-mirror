---
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Configure XDR agent rule

The **XDR agent** scanner runs a Python script on the host and evaluates the script's return value to determine whether a compliance violation is present.

{% hint style="warning" %}
**Prerequisites**

The custom Python scripts are intended to be executed exclusively for compliance checks and validations. To ensure the scripts are used properly and no security risks or unintended changes occur, the system implements the following restrictions and safeguards:

* Only a predefined set of Python libraries and functions required for compliance checks are available for use.
* Scripts are designed to perform **read-only** operations. Libraries or functions that enable writing, deleting, or creating operations are excluded.
* Only authorized users with specific permissions can create or update custom scripts. This ensures that only trusted individuals can define compliance checks. Only the following roles can enable this capability:
  * Account Admin
  * Instance Administrator
  * Deployment Admin
  * Privileged Security Admin
{% endhint %}

### Rule structure

Your script must define a top-level function named `run` that accepts positional and keyword arguments:

```python
def run(*args, **kwargs):
    ...
```

The scanner evaluates the return value of the `run` function as follows:

| Return value                                  | Result                                                                      |
| --------------------------------------------- | --------------------------------------------------------------------------- |
| `None`                                        | Pass. No violation is reported.                                             |
| `{"result": True}`                            | Pass. No violation is reported.                                             |
| `{"result": False, "cause": "<description>"}` | Fail. A finding is created, and `cause` is used as the finding description. |

{% hint style="warning" %}
**Note**

If the script does not define a `run` function, or if the script raises an exception during execution, the rule reports an error.
{% endhint %}

### Example

The following script checks the Secure Shell (SSH) configuration on the host and reports a violation if `PermitRootLogin yes` is configured.

```
def run(*args, **kwargs):
    try:
        with open("/etc/ssh/sshd_config", "r") as f:
            contents = f.read()
    except FileNotFoundError:
        return {
            "result": False,
            "cause": "/etc/ssh/sshd_config not found",
        }

    for line in contents.splitlines():
        stripped = line.strip()

        if stripped.startswith("#"):
            continue

        if stripped.replace(" ", "").lower() == "permitrootloginyes":
            return {
                "result": False,
                "cause": "SSH allows root login (PermitRootLogin yes)",
            }

    return {"result": True}
```
