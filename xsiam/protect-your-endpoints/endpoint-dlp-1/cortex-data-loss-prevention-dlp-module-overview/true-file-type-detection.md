---
description: Learn how Endpoint DLP detects true file types in Cortex.
---

# True-file type detection

True-file type detection identifies a file by its content instead of its file extension. This means you can't get sensitive files past DLP rules by renaming them.

{% hint style="info" %}
**Note**

True-file type detection is available on Windows and macOS endpoints running Cortex agent 9.4 and later, and requires the DLP add-on.
{% endhint %}

### How true-file type detection works

When Cortex DLP inspects a file, it reads the internal format of the file to identify the file type. For example, if a user renames `report.pdf` to `report.log,`Cortex DLP still identifies the file as a PDF, scans the sensitive data inside, and applies the matching data-in-motion rule.

True-file type detection doesn't add data profiles, actions, or channels. Your data-in-motion rules still decide whether Cortex DLP blocks, reports, or allows the file.

When a DLP issue involves a classified file, the **File** section of the issue card shows the detected file type as **Original File Type**.

### Benefits

* **Consistent enforcement:** Data-in-motion rules apply to a file based on what the file contains, whatever its extension.
* **Protection against renamed files:** Changing a file extension no longer gets a sensitive file past your DLP rules.
* **Faster investigation:** If the file extension doesn't match the **Original File Type** on the issue card, the user might have tried to disguise the file.

{% hint style="info" %}
**Note**

* Cortex DLP identifies text-based files, such as CSV, source code, and plain text files, by their extension.
* On Windows, Cortex DLP identifies a file by its extension when the file is saved to USB, or when an application opens a file that Cortex DLP hasn't classified yet.
* Cortex DLP keeps the detected file type until the file is modified, even after a policy change.
* On Windows, large directory copies or heavy use of removable media can increase CPU load.
{% endhint %}

For the list of supported file types, see [Supported file scans on Windows and macOS](..#windows-macos-supported-file-types-and-extensions).
