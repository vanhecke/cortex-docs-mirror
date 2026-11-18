---
description: Inspect and control files copied from endpoints to network file shares.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# File share channel

The file share channel adds network file shares as a data-in-motion destination, alongside web, local application, and USB. When a user copies a file from an endpoint to a network file share, data loss prevention (DLP) inspects the file and applies the rule action: **Block**, **Report**, or **Allow**. The file share channel is available on Windows and macOS endpoints running Cortex agent 9.4 and later.

The file share channel inspects files when they're written to a share. The file share channel doesn't scan files that already exist on a share.

### Supported file share locations <a href="#supported-file-share-locations" id="supported-file-share-locations"></a>

The file share channel covers the following locations:

* **Windows:** Shared folders accessed by UNC path, for example, `\\server\share`, and mapped network drives.
* **macOS:** SMB and NFS network mounts.

### How DLP enforces file share rules <a href="#how-dlp-enforces-file-share-rules" id="how-dlp-enforces-file-share-rules"></a>

A data-in-motion rule that uses the file share channel applies to every network file share that the endpoint writes to, including approved corporate shares. You can't limit the rule to specific shares or exclude shares.

{% hint style="warning" %}
**Important:** Before you use **Block**, create the rule with **Report** on a few endpoints. Review the issues to see which shares receive sensitive files, and then change the action to **Block**.
{% endhint %}

When DLP blocks a transfer, the end-user dialog shows the network path that the user tried to copy the file to. If the rule has **Rule Override** turned on, the user can select **Override** in the dialog to allow the transfer. The override is temporary and applies only to the same file and the same share.

Each DLP issue records the destination path, so you can see which share the user targeted.

Archive file classification and true-file type detection also apply to files written to a file share.
