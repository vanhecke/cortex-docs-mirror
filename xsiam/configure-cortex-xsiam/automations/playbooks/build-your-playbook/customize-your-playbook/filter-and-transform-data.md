---
description: >-
  Filter and transform Cortex XSIAM playbook data, JSON context, and task
  mappings for downstream automation tasks.
tags:
  - cortex-xsiam
---

# Filter and transform Cortex XSIAM playbook data

Use Cortex XSIAM filters and transformers to manipulate playbook data. Add them to playbook tasks or instance mappings for downstream security automation.

Cortex XSIAM collects data from playbook tasks, command results, and fetched issues. It presents this playbook context in JSON format. Filters and transformers extract, modify, and format this data.

### Filter Cortex XSIAM playbook data

Filters extract relevant data for use elsewhere in Cortex XSIAM playbooks. For example, an issue can contain files with different types and extensions. Filter these files by extension or type, then use them in a detonation playbook.

You can filter as many objects as needed. Cortex XSIAM automatically calculates the context root for each filter. Change it only when necessary.

{% hint style="warning" %}
**Caution:** Changing the context data root can affect filter results. The drop-down list displays the filter root for backward compatibility.
{% endhint %}

### Transform Cortex XSIAM playbook data

Transformers modify or format playbook data for further processing or presentation. For example, convert a non-Unix date to Unix format. The `count` transformer returns the number of elements.

When you add multiple transformers, Cortex XSIAM applies them in displayed order. Drag and drop transformers to reorder them.

### Add filters and transformers to Cortex XSIAM playbook tasks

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

<details>

<summary>Example: Filter items with an EXE extension</summary>

In this example, we want to filter all EWS Item names that have the extension **`exe`**.

![playbook-context.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-635ad515520f5752f71528a365a1cc946b6fb5a6%2Fa45428fc3ac15d4bea7746ba6263b4fc41cdb2b9b6ebfa613ab8e18b59d5ade8.png?alt=media)

1.  From the Filters & transformers window, in the Get field, type **`EWS.Items.Name`** to extract all Item names in EWS.

    The context root to filter is **`EWS,Items`**.

    ![filter-name.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-91466f85a9a57818bc240ec179444244fb42dafc%2Ffeb3de026e19785efe972381bfc2ea229216ce290ce6bfe9a937064e612c80fa.png?alt=media)
2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5.  In the right-hand side add **`exe`**.

    ![filter-exe.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-9bee4f9de08baa6e698f1aaab3b6468af89ad5e2%2Fc77a13a28562c3d4f96040a250bf744e6d70303b5bcc357814bb3df7fa4c8dab.png?alt=media)
6. Click the tick box to save the filter.
7.  Click Test.

    You should see Item names are filtered with the extension **`exe`**.

</details>

<details>

<summary>Example (advanced): Filter hostname for the last resolved time</summary>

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

1.  From the Filters & transformers window, in the Get field, type **`IP.AutoFocus.Resolutions.LastResolve`**.

    | ![playbook-filter-auto.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-f31f6490ae76169dca627b8a136bafb09825cf8b%2F3eb98a4aea697597e5832a5764b71b10af89667324bea74139edec2359a41e5f.png?alt=media) |
    | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
2.  In the Filter section, click Add filter.

    Cortex XSIAM automatically calculates that the context root to filter is **`IP.AutoFocus.Resolutions`**.

    | ![playbook-filter-autores.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-cf9ef9aca07aa7848db54d5687da4d9659d74a81%2F133c77b8ca3ad4eedd0daef78afe6497274fcea0584cc28b0d6b1c5095c94041.png?alt=media) |
    | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6.  Click the checkbox to save.

    | ![playbook-filter-autofilter.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-8cc634dcdf7e8c73721ca836605a61545d7b060b%2Fe9b6c230f0c209d682cdc37a452bed6c326f1f6c06e85ea50d921490d53958fb.png?alt=media) |
    | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
7.  Click Test.

    | ![playbook-filter-autotest.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-70c19e8300fc38b059e0f3bae950763c659812a6%2F27fc9b678bc65ea121977f782fb36ab93a7394553e81d7eb6fd91bdcb5faabb8.png?alt=media) |
    | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |

</details>
