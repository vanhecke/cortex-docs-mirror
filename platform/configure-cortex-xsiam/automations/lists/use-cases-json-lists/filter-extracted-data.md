# Filter extracted data
> Filter data extracted from a Cortex JSON list.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/lists/use-cases-json-lists/filter-extracted-data, cortex-agentix/configure-cortex-agentix/automations/lists/use-cases-json-lists/filter-extracted-data

Filter an extracted data subset to analyze a specific information set. This example filters `Box1` information from the list created in [Extract data from a JSON object](extract-data-from-a-json-object.md).

1. Reopen the task you created.
2. Select the **value** field.
3. Under **Filter**, select **Add Filter**.
4.  Set the condition you want to filter.

[only XSIAM]

    In this example, retrieve the list of machines named `Box1` from `Test1` list by setting the filter `lists.Test1.domain.servers.machine Equals Box1`.

    1. Click Test.
    2. Check whether the data subset was accessed successfully by selecting the data source from an issue. You can see the results returned **`machine:`**` `` ``Box1 `.

[/only]

[only AGENTIX]

    In this example, retrieve the list of machines named `Box1` from `Test1` list by setting the filter `lists.Test1.domain.servers.machine Equals Box1`.
5. Click Test.
6. Check whether the data subset was accessed successfully by selecting the data source from an issue. You can see the results returned `machine: Box1`.

[/only]
