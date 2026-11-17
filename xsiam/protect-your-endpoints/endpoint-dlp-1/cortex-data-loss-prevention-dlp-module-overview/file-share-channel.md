---
description: Inspect and control files copied from endpoints to network file shares.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# File share channel

Apply [data-in-motion rules](../configure-dlp-end-to-end/create-data-in-motion-rules) to files that users copy from an endpoint to a network file share.

The file share channel adds network file shares as a data-in-motion destination, alongside web, local application, and USB. When a user copies a file to a share, DLP inspects the file and applies the rule action: **Block**, **Report**, or **Allow**. Each issue records the destination path, so you can see which share the user targeted.

The file share channel is available with Cortex agent 9.4 and later on Windows and macOS, and covers the following locations:

* **Windows**: Shared folders accessed by UNC path (for example, `\\server\share`) and mapped network drives.
* **macOS**: SMB and NFS network mounts.

When DLP blocks a transfer, the user can select **Override** in the end-user dialog to allow it. The override applies to the same file and the same share for 15 minutes by default.

{% hint style="info" %}
Override only appears when the rule has **Rule Override** turned on.
{% endhint %}

{% hint style="warning" %}
**Important**

A file share rule applies to every network file share, including approved corporate shares. You can't limit the rule to specific shares or exclude shares. Before you use **Block**, create the rule with **Report** on a few endpoints, review the hits to see which shares receive sensitive files, and then change the action to **Block**.
{% endhint %}

{% hint style="info" %}
**Note**

The file share channel inspects files when they're written to a share. It doesn't scan files that already exist on a share.
{% endhint %}
