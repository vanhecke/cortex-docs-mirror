# Write integration code

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Create a sample integration > Write integration code
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/create-a-sample-integration/write-integration-code
Products: cortex-xsiam
Summary: Cortex XSIAM steps for writing sample integration code.
After you add the parameters, command, arguments, and outputs, write the integration code.

> **Note:** The sample code uses standard Python error handling, including `try`. For more information about Python errors and exceptions, see the [Python documentation](https://docs.python.org/3/tutorial/errors.html). Raise exceptions when errors occur. Use a main `try`/`except` block in `main()` to catch errors and call `return_error`.
>
> **Note:** The `return_error` function stops playbooks that call the function and reports the problem. In integrations and scripts, call `return_error` only from the main error-handling block.

### Import Python libraries for the integration

Import Python libraries when your integration requires them. Every integration runs in a Docker image. The standard Docker image includes common packages, such as JSON and collections. The Yoda Speak integration requires no additional libraries because CommonServerPython implicitly imports `BaseClient`.

For [debugging](../../testing/debugging.md) in Visual Studio Code, add the following imports at the top of your code.

```python
# Uncomment the import statements for debugging in PyCharm, VS Code, or other IDEs.
# import demistomock as demisto
# from CommonServerPython import *  # noqa # pylint: disable=unused-wildcard-import
# from CommonServerUserPython import *  # noqa
```

Create a custom Docker image when you need Python libraries outside the standard Cortex XSIAM image.

### Define the output context key prefix

Set `Phrase` as the prefix for output context keys.

```python
TRANSLATE_OUTPUT_PREFIX = 'Phrase'
```

### Disable insecure request warnings

Prevent Python from displaying warnings for insecure resource access.

```python
# Disable insecure warnings
requests.packages.urllib3.disable_warnings()  # pylint: disable=no-member
```

The `insecure` parameter lets the integration ignore TLS/SSL certificate validation errors. Disable the related warning.

### Create the integration API client

```python
class Client(BaseClient):
    def __init__(self, api_key: str, base_url: str, proxy: bool, verify: bool):
       super().__init__(base_url=base_url, proxy=proxy, verify=verify)
       
       self.api_key = api_key
       
       if self.api_key:
            self._headers = {'X-Funtranslations-Api-Secret': self.api_key}
 
    def translate(self, text: str):
        return self._http_request(method='POST', url_suffix='yoda', data={'text': text}, resp_type='json',  ok_codes=(200,))
```

The `Client` object communicates with the API. It creates a parent `BaseClient` with the configured proxy, certificate validation, and base URL settings. If the user provides an `api_key`, `Client` sets the required request headers.

For the [Yoda Speak API](https://funtranslations.com/api/yoda), the API key is passed in a header.

The number of `Client` methods usually matches the number of integration commands. Yoda Speak has one translation command, so `Client` has a method that sends the matching API request and returns its result.

### Implement the `test_module` command

```python
def test_module(client: Client) -> str:
    """
    Tests API connectivity and authentication'

    Returning 'ok' indicates that connection to the service is successful.
    Raises exceptions if something goes wrong.
    """

    try:
        response = client.translate('I have the high ground!')

        success = demisto.get(response, 'success.total')  # Safe access to response['success']['total']
        if success != 1:
            return f'Unexpected result from the service: success={success} (expected success=1)'

        return 'ok'

    except Exception as e:
        exception_text = str(e).lower()
        if 'forbidden' in exception_text or 'authorization' in exception_text:
            return 'Authorization Error: make sure API Key is correctly set'
        else:
            raise e
```

The `test_module` function runs when you select **Test** in the integration instance settings. It sends the preset string `I have the high ground` to the Yoda Speak API to test API connectivity and authentication. The function can return these results:

* An HTTP `200` response indicates a successful request. Return `ok` for a successful test.
* An authorization failure returns `Authorization Error: make sure API Key is correctly set`.
* Any other failure displays the error text.

### Implement the translation command

```python
def translate_command(client: Client, text: str) -> CommandResults:
    if not text:
        raise DemistoException('the text argument cannot be empty.')

    response = client.translate(text)
    translated = demisto.get(response, 'contents.translated')

    if translated is None:
        raise DemistoException('Translation failed: the response from server did not include `translated`.',
                               res=response)

    output = {'Original': text, 'Translation': translated}

    return CommandResults(outputs_prefix='YodaSpeak',
                          outputs_key_field=f'{TRANSLATE_OUTPUT_PREFIX}.Original',
                          outputs={TRANSLATE_OUTPUT_PREFIX: output},
                          raw_response=response,
                          readable_output=tableToMarkdown(name='Yoda Says...', t=output))
```

The `translate_command` function uses the provided client to translate the supplied text. `main()` creates the client. The function performs these steps:

1. Confirms that there is a non-empty string to translate. If the string input is empty, it raises an exception.
2. Calls the API through `Client`. If translation fails because of a rate limit, authentication, or connection error, the function raises an exception.
3. Returns the translation to Cortex XSIAM with `CommandResults`, which CSP defines. It uses these arguments:
   * `outputs`: Stores the original text and translation in an `outputs` dictionary.
   * `outputs_prefix`: Defines the first context data level. It usually matches the integration or service name.
   * `raw_response`: Attaches the service response for troubleshooting unexpected behavior.
   * `outputs_key_field`: Identifies the output to update or append when the command runs again. In this example, `Phrase.Original` identifies the original text. Later runs for the same text update its translation.
   *   `readable_output`: Displays formatted output in the War Room. Use the CSP `tableToMarkdown` function to convert JSON into a table with a title.

       > **Note:**
> The Script Helper provides an easy way to insert common functions into your code. If you click the Script Helper button and search for the `tableToMarkdown` command, you have the option to insert it directly into the code with placeholders for its `name` (title) and `t` (JSON) arguments.

### Implement the integration `main` function

`main` runs the integration. It retrieves the integration parameters, arguments, and command, then assigns parameters to variables. These parameters match the integration settings you configured earlier.

```python
def main() -> None:
    params = demisto.params()
    args = demisto.args()
    command = demisto.command()

    api_key = params.get('apikey', {}).get('password')
    base_url = params.get('url', '')
    verify = not params.get('insecure', False)
    proxy = params.get('proxy', False)
```

The function logs the command for debugging.

```python
demisto.debug(f'Command being called is {command}')
```

Create `Client` with the configured parameters.

```python
try:
    client = Client(api_key=api_key, base_url=base_url, verify=verify, proxy=proxy)
```

This integration passes one of these commands to `main`:

1.  `test-module`: The user selected **Test** while configuring or editing an integration instance.

    > **Note:**
> We did not explicitly create a command called `test-module`. It is a built-in command.

    Returning `ok` displays a `Success` message. Any other value displays an error. Return errors that identify which integration setting needs correction.
2. `yoda-speak-translate`: The primary integration command. It translates text.

```python
if command == 'test-module':
    # This is the call made when clicking the integration Test button.
    return_results(test_module(client))

elif command == 'yoda-speak-translate':
    return_results(translate_command(client, **args))

else:
    raise NotImplementedError(f"command {command} is not implemented.")
```

The `else` block returns an error when a command appears in the YAML file but not the Python file. For example, if you add `yoda-interpret` to the integration settings but not this file, the command returns `Yoda-interpret is not implemented`.

### Log and return integration errors

```python
# Log exceptions and return errors
except Exception as e:
    demisto.error(traceback.format_exc())  # print the traceback
    return_error("\n".join(("Failed to execute {command} command.",
                            "Error:",
                            str(e))))
```

When code execution fails, log the error, show it to the user, and return an error.

### Run the integration `main` function

```python
if __name__ in ('__main__', '__builtin__', 'builtins'):
    main()
```

This line identifies where the system starts the code. By convention, the entry-point function is named `main`.
