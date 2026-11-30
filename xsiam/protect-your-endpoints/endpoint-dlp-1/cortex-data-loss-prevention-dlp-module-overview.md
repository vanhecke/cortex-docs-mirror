---
description: >-
  Learn about the Cortex Data Loss Prevention (DLP) module in Cortex, which
  provides a solution to prevent sensitive data exfiltration.
tags:
  - cortex-xsiam
---

# Cortex Data Loss Prevention (DLP) module overview

{% hint style="warning" %}
### Prerequisite

* Endpoint DLP add-on license
* Cortex agent 9.1 and later for Windows and macOS
{% endhint %}

The Cortex Data Loss Prevention (DLP) module provides a unified, flexible solution for preventing the exfiltration of sensitive data. It continuously enforces policies on endpoints (even offline) across web, local application, USB, and file share channels, protecting both on-premises and cloud environments.

The DLP module is active only on endpoints that have the Endpoint DLP add-on and an enabled DLP rule assigned.

This capability proactively safeguards sensitive information.

<details>

<summary><strong>Supported platforms and browsers</strong></summary>

The following table lists the platform, browser, and endpoint requirements for the Cortex DLP module.

| Requirement                                     | Supported                                                                                                                                                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Operating systems                               | <ul><li>Windows: x64 (ARM CPU architecture isn't supported)</li><li>macOS</li></ul>                                                                                                                                 |
| Windows Server                                  | Cortex agent 9.1 and later                                                                                                                                                                                          |
| Browsers for the Cortex data security extension | <ul><li>Google Chrome (Chrome Enterprise isn't supported in MDM mode)</li><li>Microsoft Edge</li></ul>                                                                                                              |
| Local applications                              | Some predefined local applications are supported on only one platform. For details, see the predefined local applications in [Create endpoint applications](configure-dlp-end-to-end/create-endpoint-applications). |
| Endpoint management                             | The Cortex Data Security Extension requires the endpoint to be joined to a domain or the browser to be managed, depending on the activation mode.                                                                   |

</details>

<details>

<summary><strong>Windows/macOS supported file types and extensions</strong></summary>

| Category/application                                | Supported formats and extensions                                                                                                       |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Office                                    | doc, docx, dotx, ppsx, potx, ppt, pptx, xls, xlsx, xsltx                                                                               |
| Microsoft Visio                                     | vsd, vsdm, vsdx                                                                                                                        |
| iWork                                               | key, numbers, pages                                                                                                                    |
| Standard documents                                  | csv, pdf, rtf, txt, xps, oxps                                                                                                          |
| Image files and storage                             | bmp, jpeg, jpg, png, tif, tiff                                                                                                         |
| Source code/development (C-family)                  | c, cpp, cxx, c++, h, hpp, cs, m                                                                                                        |
| Source code/development (scripting and programming) | cgi, jav, java, js, pl, ps1, py, r, rb, vbs                                                                                            |
| Source code/development (hardware and assembly)     | asm, s, v, verilog, vh, vhd1, vlg                                                                                                      |
| Archived and compressed files (supported from 9.3)  | <p>zip, 7z, rar, tar, gz, tar.bz2, tbz2, tar.bz, tbz, tar.xz, txz, tar.zst, tzst<br><code>tgz</code> will not be supported in 9.4.</p> |

</details>

<details>

<summary><strong>Agent limitations</strong></summary>

**Platform**

* Supported operating systems: Windows and macOS. Windows Server is supported from Cortex agent 9.1 and later.
* Installation package size: 80 MB to 110 MB.
* Performance on Windows: Copying large folders or heavy use of removable media can increase CPU load.

**Channels**

* USB channel on Windows:
  * Before Windows 11 version 22H2, DLP tracks only files copied to USB drives through File Explorer, Command Prompt, PowerShell, `robocopy`, or `xcopy`.
  * On Windows 11 version 22H2 and later, DLP tracks files copied by any application that uses the Windows copy API. Third-party copy applications aren't supported.
* File share channel:
  * Requires Cortex agent 9.4 and later. A data-in-motion rule applies to all network file shares. You can't limit the rule to specific shares or exclude approved shares.
  * Limitation on macOS: The file share channel requires configuring a second channel (for example, USB or local applications) in the same rule. A fix is planned for the upcoming release.
* Email: DLP inspects the content of both local Microsoft email clients and web-based email, but it doesn't evaluate the recipient. For example, if a user sends financial information, DLP blocks the email based solely on the restricted content, regardless of the recipient.
* AI coding tools on macOS: DLP doesn't track the child/helper processes of Claude Code or Cursor. So if the file isn't directly uploaded into these tools, it isn't inspected. A fix is planned for the upcoming release.

**Browser extension**

* Activation mode requirements: **Forced activation (by XDR)** requires the endpoint to be joined to a domain. **MDM** requires Chrome and Edge to be managed by a supported management tool, such as Microsoft Intune or JAMF.
* Only custom web application groups are supported as the rule **Source**. You can't select predefined web applications.
* Extensions aren't enabled in Incognito or InPrivate mode by default. We recommend disabling Incognito or InPrivate mode with browser policies.
* Installing both the Cortex Data Security Extension and the Prisma Browser extension can cause repeated scanning when users upload files.

**File inspection**

* Supported file size: Up to 300 MB.
* Archive file support: The system can scan up to 50 levels of nested archives.
* True-file type detection: On Windows, content-based detection doesn't apply to files saved directly to a USB drive.
* OCR: OCR doesn't run on images embedded in other files, such as Office documents.
* Handwritten text: Detection of handwritten text, such as in screenshots uploaded to AI applications, isn't supported.
* Sensitivity labels: Configuring the Microsoft Office data integration is required to read specific labels. If the integration isn't configured, the system can only detect whether a label is present on a file, but can't identify the specific label.

**Issues**

* Enhanced file retrieval that supports deleted or backup copies for **Block** and **Report** issues requires Cortex agent 9.4 and later. On earlier agent versions, you can retrieve only the current file on disk.
* Issue card file details: **Creation Time**, **Modification Time**, and **Original File Type** require Cortex agent 9.4 or later.
* Issue card: **Username** and **Hostname** appear only on issues with Medium severity and higher.

</details>

<details>

<summary><strong>Use cases</strong></summary>

* Protecting personal information: Protects information like names, addresses, and credit card numbers to adhere to privacy policies (like GDPR or HIPAA).
* Guarding company secrets: Prevents valuable designs, formulas, and business plans from falling into the wrong hands (like competitors).
* Meeting legal rules: Helps businesses in specific industries (like healthcare or finance) follow strict laws about handling data.
* Stopping leaks (accidental or intentional): Catches employees trying to email sensitive files to their accounts or upload them to unauthorized websites. It also helps prevent cybercriminals from stealing data.
* Seeing and controlling data: Helps you locate all your important data and allows you to determine who can access it and how it can be used.

</details>

<details>

<summary><strong>User roles and permissions</strong></summary>

Cortex DLP now includes two new out-of-the-box roles:

* Data security admin: Defines the policy and its key components, including applications.
* Data security viewer: Reviews and analyzes DLP-related issues.

Refer to the [Personas workflow for DLP](personas-workflow-for-dlp) for steps on how to create and manage endpoint DLP in your environment.

Verify that the user has the correct permissions in the linked role for access and configuration permissions to DLP capabilities.

1. Go to **Settings** → **Configuration** → **Access Management** → **Roles**.
2. Go to the relevant role, right-click and select **Edit Role**, and in the **Components** tab, verify under **Data Security** that the settings are configured to **View/Edit**.

</details>
