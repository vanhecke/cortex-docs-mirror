# Extract a subset of the data

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Automations > Lists > Use cases: JSON lists > Extract a subset of the data
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/lists/use-cases-json-lists/extract-a-subset-of-the-data
Products: cortex-xsiam
Summary: Extract a subset of data from a Cortex XSIAM JSON list.
In a playbook, you can extract subsets of context data to analyze a specific information set. This approach also applies when working with lists, such as extracting a subset of data from a JSON object. In this example, we extract server information from the list created above.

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
