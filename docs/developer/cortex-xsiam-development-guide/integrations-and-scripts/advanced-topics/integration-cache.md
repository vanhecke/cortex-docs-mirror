# Integration cache

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Advanced topics > Integration cache
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/advanced-topics/integration-cache
Products: cortex-xsiam
Summary: Cortex XSIAM integration cache storage between command runs.
In some cases, you might need to store data between integration command runs. A common use case would be storing API tokens which have an expiration time, such as JSON Web Tokens (JTWs). Often JWTs are generated through an API call and have a validity of several minutes or hours. To avoid re-generating tokens every time a command is executed in Cortex XSIAM, you can cache them using `integrationContext` and retrieve them until they expire.

To store objects in the database per integration instance, Cortex XSIAM uses the cached object `integrationContext`.

> **Note:** The `integrationContext` object cannot be retrieved or set in the `test-module` command.

### Implement integration caching

The `integrationContext` supports two methods, `getter` and `setter`. Both methods are provided by the demisto class that has wrappers in the `CommonServerPython` script. If no object is stored, the method returns an empty dictionary.

* The `get_integration_context()` method is the getter of the cached object, which returns a key-value dictionary.
* The `set_integration_context()` method is the setter of the cached object. This method takes as an argument the object to store. Its keys and values must be strings. Note that this method overrides the existing object that is stored. In order to update a stored object, get it, make the requested changes, and then set it.

### Integration cache examples

#### General integration cache usage

```python
integration_context: Dict = get_integration_context()
demisto.results(integration_context)
>>> {}
integration_context_to_set = {'token': 'TOKEN'}
set_integration_context(integration_context_to_set)
integration_context = get_integration_context()
demisto.results(integration_context['token'])
>>> "TOKEN"
integration_context_to_set = {'token': 'NEW-TOKEN'}
set_integration_context(integration_context_to_set)
integration_context = get_integration_context()
demisto.results(integration_context['token'])
>>> "NEW-TOKEN"
```

#### Cache an access token with expiration

```python
integration_context = get_integration_context()
token = integration_context.get('access_token')
valid_until = integration_context.get('valid_until')
time_now = int(time.time())
if token and valid_until:
    if time_now < valid_until:
        # Token is still valid - did not expire yet
        return token
# get_token() should be the implementation of retrieving the token from the API 
token = get_token()
integration_context = {
    'access_token': token,
    'valid_until': time_now + 3600  # Assuming the expiration time is 1 hour
}
set_integration_context(integration_context)
```

For more examples, see the [Microsoft Graph](https://github.com/demisto/content/blob/master/Packs/ApiModules/Scripts/MicrosoftApiModule/MicrosoftApiModule.py) and [ServiceNow](https://github.com/demisto/content/blob/master/Packs/ApiModules/Scripts/ServiceNowApiModule/ServiceNowApiModule.py) integrations.
