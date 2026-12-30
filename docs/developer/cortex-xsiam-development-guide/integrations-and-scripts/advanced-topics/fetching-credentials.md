# Fetching credentials

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Advanced topics > Fetching credentials
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/advanced-topics/fetching-credentials
Products: cortex-xsiam
Summary: Integrate with third-party credential vaults for Cortex XSIAM to authenticate with integrations.
Integrate third-party credential vaults with Cortex XSIAM to authenticate integrations. This page uses a vault integration as an example.

### Credential vault integration requirements

To add credentials to the Cortex XSIAM credentials store, the vault integration must retrieve username and password credential objects as key-value pairs.

### Implement credential fetching

#### Configure the `isFetchCredentials` parameter

This example uses the **HashiCorp Vault** integration. It has a Boolean parameter named `isFetchCredentials`. When set to `true`, Cortex XSIAM fetches credentials from the vault.

The parameter appears when you configure an integration instance:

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
credentials_names_from_configuration = argToList(credentials_str)  # argToList is a wrapper to safely execute the str.split() function
credentials = []
for credentials_name in credentials_names_from_configuration:
    credentials.append(get_credentials(credentials_name))

demisto.credentials(credentials)
```

View the credentials store at **Settings** → **Configurations** → **Integrations** → **Credentials**.

These credentials cannot be edited or deleted. They reflect the vault contents. Stop fetching credentials by clearing **Fetch Credentials** in the integration settings.

#### Fetch specific vault credentials

A user can configure another integration with credentials fetched from a vault:

[image: Integration configuration showing credentials fetched from a vault]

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

> **Warning:** **Important**
>
> **Warning:** When retrieving a credential by name with the `identifier` key, always return a list with zero or one credential. Catch expected errors and return an empty list instead of raising them. Returning no list, or a list with multiple credentials, prevents the credentials tab from loading.

Both options together:

```python
params: dict = demisto.params()
args: dict = demisto.args()
credentials_str = params.get('credential_names')
credentials_names_from_configuration = argToList(credentials_str)  # argToList is a wrapper to safely execute the str.split() function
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
