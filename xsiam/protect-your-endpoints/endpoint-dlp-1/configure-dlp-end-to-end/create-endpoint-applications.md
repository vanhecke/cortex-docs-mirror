---
description: Create custom web applications for data-in-motion rules.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# Create endpoint applications

An effective DLP system lets an organization designate specific applications as sensitive. This enables the system to monitor and control the transmission of critical information, preventing its unauthorized release.

When creating a data-in-motion rule, you can specify the source of the sensitive data, but you must provide the intended destination. For the source and destination of the data-in-motion rule, select the relevant application groups (custom local application group). The application groups comprise of predefined endpoint applications as defined by Palo Alto (local application).

Predefined applications are indicated by **Created by: Palo Alto Networks** in the **All Applications** table. For predefined applications, you do not see details such as **URLS/Domains**, **Process names**, **or signers**. You cannot edit or delete these applications.

You can only create a Custom Web Application.

#### Endpoint application type

After creating the application, you can select it from the application groups.

**Predefined local applications**

The following table lists the supported apps and services by category and platform.

| Category                    | Windows and macOS                                                                          | Windows only                                       | macOS only                 |
| --------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------- | -------------------------- |
| AI apps                     | ChatGPT for Desktop, Claude Code, Claude for Desktop, Cursor, Microsoft Copilot            | None                                               | None                       |
| Cloud storage               | Box, Dropbox, Google Drive for Desktop, iCloud, OneDrive                                   | None                                               | None                       |
| Command-line tools          | curl (Command Line)                                                                        | Netcat (Command Line)                              | None                       |
| Email                       | None                                                                                       | Microsoft Outlook Classic, Microsoft Outlook (New) | Microsoft Outlook for Mac  |
| File transfer               | Cyberduck, FileZilla, PuTTY (PSCP), PuTTY (PSFTP), SCP (Command Line), SFTP (Command Line) | FTP (Command Line), WinSCP                         | None                       |
| Messaging and collaboration | Microsoft Teams, Signal, Slack, Telegram, WhatsApp, Zoom                                   | None                                               | Telegram Lite              |
| Remote access               | AnyDesk, TeamViewer                                                                        | Remote Desktop Protocol                            | Windows App Remote Desktop |
| Web browsers                | Mozilla Firefox                                                                            | None                                               | Safari                     |

{% hint style="warning" %}
**Important:** On macOS, the agent doesn't follow helper processes of Claude Code or Cursor. If a user asks Claude Code or Cursor to read a sensitive file, data-in-motion rules don't inspect the read.
{% endhint %}

{% hint style="info" %}
**Note:** The Cortex agent excludes each predefined local application's own data folders from DLP inspection. Normal use of the application, such as the application saving its own data, doesn't trigger data-in-motion rules.
{% endhint %}

**Custom Web application**

In DLP, a web application refers to any software accessed via a web browser (e.g., cloud services, webmail, social media). Web DLP focuses on inspecting and controlling sensitive data as it travels over these internet-based channels, preventing unauthorized sharing or exfiltration. Palo Alto Networks has its own predefined list of applications. You cannot edit or remove Palo Alto's predefined web applications.

<details>

<summary>New custom web application</summary>

Add a custom web application that appears in the **Custom Web-Application Group** of the **Endpoint Application Groups**. You can select the source or destination when defining the data-in-motion rule.

1. Navigate to **Modules** → **Endpoint Data-in-Motion Rules** → **Endpoint Applications**.
2. Click **New Application** and select **Custom Web Application**.
3.  In **New Custom Web Application**, enter the application name, enter the URLs or domain of the web application, and then click ![dlp\_enter\_icon.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-da91c850f1cf117531fb89177763e316632430be%2Ff29c57040949b4776a932fa22d57630355271ebd69956315186b970629a493ec.png?alt=media\&token=a1f5e901-5833-4351-81be-4448a7c6e738).

    A web application is added to the list. You can add other custom web applications.
4.  After adding all the web applications, click **Add**.

    The web application is successfully added to the **All Applications** table as **Type: Web**.

Example:

* **Web**: custom web applications that you define by URL or domain
* **Local**: predefined local applications
* **Catalog**: SaaS applications from the Palo Alto Networks catalog
* **Category**: predefined web application categories

</details>
