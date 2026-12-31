# Extract a subset of the data
> Extract a subset of data from a Cortex JSON list.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/lists/use-cases-json-lists/extract-a-subset-of-the-data, cortex-agentix/configure-cortex-agentix/automations/lists/use-cases-json-lists/extract-a-subset-of-the-data

In a playbook, you can extract subsets of context data to analyze a specific information set. This approach also applies when working with lists, such as extracting a subset of data from a JSON object. In this example, we extract server information from the list created above.

[only XSIAM]

1. In a playbook, create a task.
   1. In the **Choose Script** field, select **Set**.
   2. In the **key** field, define a context key name for the data; for example, `JSONDataSubset`.
   3. In the **value** field, set the list you want to extract by clicking the curly brackets.
   4. Click **Filters And Transformers**.
   5. In the **Get** field, enter `lists.Test1.domain.servers`.
   6. In the **Fetch data** field, select an issue to test the data.
   7. Click **Test**.
   8. When the test completes, click **Save**.
   9. Save the task and the playbook.
2. Check that all the data is stored in the context key you defined by testing the playbook using the debugger.
   1. Click **Run** **Debugger Panel**.
   2. The key you defined (`JSONDataSubset`) holds the subset of the data in context from the JSON object

[/only]

[only AGENTIX]

1. In a playbook, create a task.
   1. In the **Choose Script** field, select **Set**.
   2. In the **key** field, define a context key name for the data; for example, `JSONDataSubset`.
   3. In the **value** field, set the list you want to extract by selecting the curly brackets.
   4. Select **Filters And Transformers**.
   5. In the **Get** field, enter `lists.Test1.domain.servers`.
   6. In the **Fetch data** field, select an issue to test the data.
   7. Select **Test**.
   8. When the test completes, select **Save**.
2. Select **Save** for the task and playbook.
3. Check that all the data is stored in the context key you defined by testing the playbook using the debugger.
   1. Select **Run** in the **Debugger Panel**.
   2. The key you defined (`JSONDataSubset`) holds the subset of the data in context from the JSON object.

[/only]
