---
description: Filter and transform data within a playbook.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Filter and Transform data

Use filters and transformers to manipulate data. Add them to playbook tasks or instance mappings.

In Cortex Cloud, data is extracted and collected from various sources, such as playbook tasks and command results, and presented in JSON format. The data can be manipulated by using filters and transformers.

### Filters

Filters extract relevant data for use elsewhere in Cortex Cloud. For example, an issue can contain files with different types and extensions. Filter these files by extension or type, then use them in a detonation playbook.

You can filter as many objects as needed. Cortex Cloud automatically calculates the context root for each filter. Change it only when necessary.

{% hint style="warning" %}
**Caution:** Changing the context data root can affect filter results. The drop-down list displays the filter root for backward compatibility.
{% endhint %}

### Transformers

Transformers modify or format data for further processing or presentation. For example, convert a non-Unix date to Unix format. The `count` transformer returns the number of elements.

When you add multiple transformers, Cortex Cloud applies them in displayed order. Drag and drop transformers to reorder them.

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

<details>

<summary>Example: Filter items with an EXE extension</summary>

In this example, we want to filter all EWS Item names that have the extension **`exe`**.

<figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-3edce29bc046e75bc20c130b3410a3fa434a785e%2Fimage%20(40).png?alt=media" alt=""><figcaption></figcaption></figure>

1.  From the Filters & transformers window, in the Get field, type **`EWS.Items.Name`** to extract all Item names in EWS.

    The context root to filter is **`EWS,Items`**.

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-91466f85a9a57818bc240ec179444244fb42dafc%2Ffeb3de026e19785efe972381bfc2ea229216ce290ce6bfe9a937064e612c80fa.png?alt=media" alt=""><figcaption></figcaption></figure>
2. In the Filter section, click Add filter.
3. In the left-hand side, add **`Extension`** to the filter.
4. Select Equals (String) → ignore case.
5.  In the right-hand side add **`exe`**.<br>

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-9bee4f9de08baa6e698f1aaab3b6468af89ad5e2%2Fc77a13a28562c3d4f96040a250bf744e6d70303b5bcc357814bb3df7fa4c8dab.png?alt=media" alt="" width="375"><figcaption></figcaption></figure>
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

1.  From the Filters & transformers window, in the Get field, type **`IP.AutoFocus.Resolutions.LastResolve`**.<br>

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-634c9de3f44e0495b1b15904f302ed6fe5a10cbc%2Fimage%20(43).png?alt=media" alt="" width="549"><figcaption></figcaption></figure>
2.  In the Filter section, click Add filter.

    Cortex Cloud automatically calculates that the context root to filter is **`IP.AutoFocus.Resolutions`**.<br>

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-3751d7fa919211b598f6dd86d96308106ed71b74%2Fimage%20(44).png?alt=media" alt=""><figcaption></figcaption></figure>
3. In the left-hand side, add **`Hostname`** to the filter.
4. Select Equals (String) → Ends with.
5. In the right-hand side, add **`demisto.com`**.
6.  Click the checkbox to save.<br>

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-1513fd02b23fb5df2c65f3efd2e46ebb2399f227%2Fimage%20(45).png?alt=media" alt="" width="366"><figcaption></figcaption></figure>
7.  Click Test.<br>

    <figure><img src="https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-d5e720b752be5eb359a608849941bf8f1bdb6667%2Fimage%20(46).png?alt=media" alt="" width="355"><figcaption></figcaption></figure>

</details>
