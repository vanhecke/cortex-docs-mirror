---
description: >-
  Integrate with third-party credential vaults for Cortex XSIAM to authenticate
  with integrations.
tags:
  - cortex-xsiam
---

# Fetching credentials

Integrate third-party credential vaults with Cortex XSIAM to authenticate integrations. This page uses a vault integration as an example.

### Credential vault integration requirements

To add credentials to the Cortex XSIAM credentials store, the vault integration must retrieve username and password credential objects as key-value pairs.

### Implement credential fetching

#### Configure the `isFetchCredentials` parameter

This example uses the **HashiCorp Vault** integration. It has a Boolean parameter named `isFetchCredentials`. When set to `true`, Cortex XSIAM fetches credentials from the vault.

![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-7b0fefb07b8215ffcd019b16b3405375a594aa04%2F794ce8d20cc091d98ace0e6e9cf4a1d38deae947d256795a3a400aebc2d70c0d.png?alt=media)

The parameter appears when you configure an integration instance:

![](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-8970387f62521b2146a3d69065a0563b1fc4e886%2F08e2f962890f957e33f8abdcccc2a93b28caa32e2b41543bc0f522ab3c1993cf.png?alt=media)

#### Implement the `fetch-credentials` command

When Cortex XSIAM fetches credentials from a vault integration, it calls `fetch-credentials`. Implement the credential retrieval logic in this command:

```python
if demisto.command() == 'fetch-credentials':
   fetch_credentials()
```

In `fetch_credentials`, retrieve credentials from the vault and create JSON objects in this format:

```json
{
  "user": "username",
  "password": "password",
  "name": "name"
}
```

The resulting credentials list contains these objects:

```json
[
  {
    "user": "username_foo",
    "password": "password_foo",
    "name": "name_foo"
  },
  {
    "user": "username_bar",
    "password": "password_bar",
    "name": "name_bar"
  }
]
```

After creating the credential objects, send them to the credentials store:

```python
demisto.credentials(credentials)
```

The `fetch_credentials` command can fetch all credentials or a specific credential.

#### Fetch all vault credentials

To make vault credentials available to other integrations, support fetching multiple credentials through `fetch-credentials`. Add a vault integration parameter that lets users select the credentials to fetch. This example uses `credential_names`:

```python
params: dict = demisto.params()
credentials_str = params.get('credential_names')
credentials_names_from_configuration = argToList(credentials_str)  # argToList is a wrapper to safely execute the str.split() function
credentials = []
for credentials_name in credentials_names_from_configuration:
    credentials.append(get_credentials(credentials_name))

demisto.credentials(credentials)
```

View the credentials store at **Settings** → **Configurations** → **Integrations** → **Credentials**.

These credentials cannot be edited or deleted. They reflect the vault contents. Stop fetching credentials by clearing **Fetch Credentials** in the integration settings.

#### Fetch specific vault credentials

A user can configure another integration with credentials fetched from a vault:

![Integration configuration showing credentials fetched from a vault](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-1e753263f4eca594d6b4e182a48f97431c00833a%2Fc9a02f98051062ad6655ed6d6c33e29a12d1f7516c677f821decdd33edee801d.png?alt=media)

Cortex XSIAM does not store these credentials in its database. Each use queries the vault integration. To retrieve a specific credential, use the `identifier` argument from `demisto.args()`:

```python
args: dict = demisto.args()
credentials_name: str = args.get('identifier')
try:
    credentials: list = [get_credentials(credentials_name)]
except Exception as e:
    demisto.debug(f"Could not fetch credentials: {creds_name}. Error: {e}")
    credentials = []

demisto.credentials(credentials)
```

{% hint style="warning" %}
**Important**

When retrieving a credential by name with the `identifier` key, always return a list with zero or one credential. Catch expected errors and return an empty list instead of raising them. Returning no list, or a list with multiple credentials, prevents the credentials tab from loading.
{% endhint %}

Both options together:

```python
params: dict = demisto.params()
args: dict = demisto.args()
credentials_str = params.get('credential_names')
credentials_names_from_configuration = argToList(credentials_str)  # argToList is a wrapper to safely execute the str.split() function
credentials_name: str = args.get('identifier')
if credentials_name:
    try:
        credentials: list = [get_credentials(credentials_name)]
    except Exception as e:
        demisto.debug(f"Could not fetch credentials: {creds_name}. Error: {e}")
        credentials = []
else:
    credentials = []
    for credentials_name in credentials_names_from_configuration:
        credentials.append(get_credentials(credentials_name))

demisto.credentials(credentials)
```

### Troubleshoot credential fetching

* To debug an error, add a test command that calls `fetch_credentials`. Return a properly formatted, valid JSON credentials list.
* Cortex XSIAM caches fetched credentials briefly to reduce API calls. This can affect debugging for a specific credential.
