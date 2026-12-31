# Filter and Transform data
> Filter and transform data in playbook tasks.
Applies to: XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/customize-your-playbook/filter-and-transform-data

[only AGENTIX]

### Filter and transform data

[/only]

Use filters and transformers to manipulate data. Add them to playbook tasks or instance mappings.

[only XDR CLOUD-PM CLOUD-RT]

In Cortex, data is extracted and collected from various sources, such as playbook tasks and command results, and presented in JSON format. The data can be manipulated by using filters and transformers.

[/only]

[only AGENTIX]

Cortex AgentiX collects data from playbook tasks, command results, and fetched issues. It presents this data in JSON format. Filters and transformers manipulate this data.

[/only]

### Filters

Filters extract relevant data for use elsewhere in Cortex. For example, an issue can contain files with different types and extensions. Filter these files by extension or type, then use them in a detonation playbook.

You can filter as many objects as needed. Cortex automatically calculates the context root for each filter. Change it only when necessary.

**Warning:**
**Caution:** Changing the context data root can affect filter results. The drop-down list displays the filter root for backward compatibility.

### Transformers

Transformers modify or format data for further processing or presentation. For example, convert a non-Unix date to Unix format. The `count` transformer returns the number of elements.

When you add multiple transformers, Cortex applies them in displayed order. Drag and drop transformers to reorder them.

### Add filters and transformers to a playbook task

1. Create or edit a playbook task.
2. In the relevant field, such as inputs or outputs, click the curly brackets.
3. Select **Filters and Transformers**.
4. In **Get**, enter or select the data to filter or transform. For example, `EWS.Items.Name`.
5. Optional: Add a filter.
   1. In **Filter**, click **Add filter**. The context root is populated automatically.
   2. Select the data to filter.
   3. Select the filter operators.
   4. Enter a value.
   5. Select the checkbox to save the filter.
6. Optional: Add a transformer.
   1. Click **Add transformer**.
   2. Select the transformer. The default is `To upper case(String)`.
   3. Select the transformer operators.
   4. Select the checkbox to save.
7. Optional: Click **Test** to test the filter or transformation. Select an investigation or add one manually.

**Example: Filter items with an EXE extension**

In this example, we want to filter all EWS Item names that have the extension **`exe`**.

[only XDR]

[icon: playbook context]

[/only]

1.  From the Filters & transformers window, in the Get field, type **`EWS.Items.Name`** to extract all Item names in EWS.

[only XDR CLOUD-RT]

    The context root to filter is **`EWS,Items`**.

[/only]

[only XDR]

    [icon: filter name]
2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5.  In the right-hand side add **`exe`**.

    [icon: filter exe]
6. Click the tick box to save the filter.
7.  Click Test.

[/only]

[only CLOUD-PM]

    The context root to filter is **`EWS,Items`**.\

2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5. In the right-hand side add **`exe`**.\

[/only]

[only CLOUD-RT]

2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5.  In the right-hand side add **`exe`**.

[/only]

[only CLOUD-PM CLOUD-RT]

6. Click the tick box to save the filter.
7.  Click Test.

[/only]

[only AGENTIX]

    The context root to filter is **`EWS,Items`**.
2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5. In the right-hand side add **`exe`**.
6. Click the tick box to save the filter.
7.  Click Test.

[/only]

    You should see Item names are filtered with the extension **`exe`**.

**Example (advanced): Filter hostname for the last resolved time**

This example returns the `LastResolved` time for the `demisto.com` hostname.

Use the following data:

```json
{
  "IP": [
    {
      "Address": "192.168.10.96",
      "AutoFocus": {
        "Resolutions": [
          {
            "Hostname": "79463wwfqq,dattolocal.net",
            "LastResolved": "2022-08-02 04:01:02"
          },
          {
            "Hostname": "demisto.com",
            "LastResolved": "2022-09-10 09:47:17"
          },
          {
            "Hostname": "securesense.call4pchelp.com",
            "LastResolved": "2022-04-22 11:49:06"
          }
        ]
      }
    },
    {
      "Address": "192.168.10.96",
      "AutoFocus": {
        "Resolutions": [
          {
            "Hostname": "79463wwfqq,dattolocal.net",
            "LastResolved": "2022-08-02 04:01:02"
          },
          {
            "Hostname": "demisto.com",
            "LastResolved": "2022-09-10 09:47:17"
          },
          {
            "Hostname": "securesense.call4pchelp.com",
            "LastResolved": "2022-04-22 11:49:06"
          }
        ]
      }
    }
  ]
}
```

[only XDR CLOUD-RT]

1.  From the Filters & transformers window, in the Get field, type **`IP.AutoFocus.Resolutions.LastResolve`**.

[/only]

[only XDR]

| [icon: playbook filter auto] |
|---|
2.  In the Filter section, click Add filter.

[/only]

[only CLOUD-RT]

2.  In the Filter section, click Add filter.

[/only]

[only XDR CLOUD-RT]

    Cortex automatically calculates that the context root to filter is **`IP.AutoFocus.Resolutions`**.

[/only]

[only XDR]

| [icon: playbook filter autores] |
|---|
3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6.  Click the checkbox to save.

| [icon: playbook filter autofilter] |
|---|
7.  Click Test.

| [icon: playbook filter autotest] |
|---|

[/only]

[only CLOUD-PM AGENTIX]

1. From the Filters & transformers window, in the Get field, type **`IP.AutoFocus.Resolutions.LastResolve`**.
2.  In the Filter section, click Add filter.

[/only]

[only CLOUD-PM]

    Cortex Cloud automatically calculates that the context root to filter is **`IP.AutoFocus.Resolutions`**.
3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6. Click the checkbox to save.
7. Click Test.\

[/only]

[only CLOUD-RT]

3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6.  Click the checkbox to save.

7.  Click Test.

[/only]

[only AGENTIX]

    Cortex AgentiX automatically calculates that the context root to filter is **`IP.AutoFocus.Resolutions`**.
3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6. Click the checkbox to save.
7. Click **Test**.

[/only]
