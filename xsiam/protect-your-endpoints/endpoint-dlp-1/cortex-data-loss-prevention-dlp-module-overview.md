---
description: >-
  Learn about the Cortex Data Loss Prevention (DLP) module in Cortex XSIAM,
  which provides a solution to prevent sensitive data exfiltration.
---

# Cortex Data Loss Prevention (DLP) module overview

{% hint style="warning" %}
### Prerequisite

* Endpoint DLP add-on license
* Cortex agent 9.1 and later for Windows and macOS
* Cortex agent 9.4 and later for the file share channel.
{% endhint %}

The Cortex Data Loss Prevention (DLP) module provides a unified, flexible solution for preventing the exfiltration of sensitive data. It continuously enforces policies on endpoints (even offline) across web, local application, USB, and file share channels, protecting both on-premises and cloud environments.

After endpoint DLP is enabled, the DLP module is downloaded to all eligible endpoints.

This capability proactively safeguards sensitive information. Future enhancements will include data-at-rest discovery, adaptive policies, and broader channel support.

<details>

<summary><strong>Supported platforms and browsers</strong></summary>

* Supported platforms:
  * Windows: x64 (ARM CPU architecture not supported)
  * macOS
* Windows Server: Supported from Cortex agent 9.1
* Supported browsers for the Cortex data security extension:
  * Google Chrome (Chrome Enterprise is not supported in MDM mode)
  * Microsoft Edge
* Some predefined local applications are supported only on one platform. See the predefined local applications table in [Create endpoint applications](configure-dlp-end-to-end/create-endpoint-applications).
* The endpoint must either link to a domain or use a managed browser.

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

<summary><strong>Key capabilities</strong></summary>

The Cortex Data Loss Prevention (DLP) module includes the following capabilities, which extend how DLP inspects files, where DLP enforces data-in-motion rules, and what evidence DLP keeps for investigation.

| Capability                                                                                                                               | What the capability does                                                                                                                                       | Availability                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| [Archive file classification](cortex-data-loss-prevention-dlp-module-overview/archive-file-classification)                               | Inspects the files inside archives, including compressed and nested archives up to 50 levels deep, and applies the matching rule action to the entire archive. | Cortex agent 9.3 and later                    |
| [True-file type detection](cortex-data-loss-prevention-dlp-module-overview/true-file-type-detection)                                     | Identifies binary files by their content instead of their file extension, so renaming a file doesn't bypass data-in-motion rules.                              | Cortex agent 9.4 and later                    |
| [File share channel](cortex-data-loss-prevention-dlp-module-overview/file-share-channel)                                                 | Applies data-in-motion rules to files that users copy or save from an endpoint to a network file share.                                                        | Cortex agent 9.4 and later, Windows and macOS |
| [File retrieval for Block and Report issues](cortex-data-loss-prevention-dlp-module-overview/file-retrieval-for-block-and-report-issues) | Retrieves the exact file version that triggered a Block or Report issue, even after the user changes or deletes the original file.                             | Cortex agent 9.4 and later                    |

</details>

<details>

<summary><strong>Agent limitations</strong></summary>

* Supported operating systems: Windows and macOS. Windows Server is supported from Cortex agent 9.1.
* The DLP module is downloaded only to endpoints that have active DLP rules.
* Installation package size: 80 MB to 110 MB.
* USB channel on Windows:
  * Before Windows 11 version 22H2, DLP tracks only files copied to USB drives through File Explorer, Command Prompt, PowerShell, robocopy, or xcopy.
  * On Windows 11 version 22H2 and later, DLP tracks files copied by any application that uses the Windows copy API. Third-party copy applications aren't supported.
* File share channel: Requires Cortex agent 9.4 and later. A data-in-motion rule applies to all external file shares. You can't limit the rule to specific shares or exclude approved shares.
* Email: Direct email channel monitoring isn't supported. DLP inspects files that Microsoft Outlook accesses as a local application. To monitor browser-based email, use web upload rules.
* AI coding tools on macOS: DLP doesn't follow the helper processes of Claude Code or Cursor. For example, if a user asks the AI agent to read a sensitive file with the `cat` command, the read succeeds.
* Supported file size: up to 300 MB.
* Classification depth: DLP extracts text from the first 50 MB of a file and classifies the first 10 MB of that text.
* Minimum number of occurrences: DLP issues don't show the configured minimum or the number of matches found. DLP counts occurrences only in the first 10 MB of extracted text.
* Minimum number of occurrences: DLP issues don't show the configured minimum or the number of matches found. DLP counts occurrences only in the first 10 MB of extracted text.
* Unclassified files: A file that DLP can't classify isn't blocked, even if the rule is set to follow the main action (Block).
* File retrieval: Backup copies for **Block** and **Report** issues require Cortex agent 9.4 and later. On earlier agent versions, you can retrieve only the current file on disk.
* Archive files:
  * DLP classifies up to 1,000 inner files per archive.
  * DLP traverses up to 50 levels of nested archives. Content nested deeper isn't classified.
  * tar.gz and tgz files aren't supported.
  * Single-file .bz2, .bz, .zst, and .xz files aren't classified. Tar archives with these compressions, such as .tar.bz2, are supported.
  * Highly compressed Office documents, such as .docx files, might not be classified inside an archive. The same documents are classified outside an archive.
* True file-type detection:
  * Text-based files, such as CSV, source code, and plain text files, have no file signature, so DLP identifies them by file extension.
  * On Windows, content-based detection doesn't apply to files saved directly to a USB drive.
  * On Windows, DLP identifies a file by its extension when a local application or command-line tool opens or copies the file for the first time.
  * DLP keeps the detected file type until the file is modified, even after a policy change.
* Handwritten text: Detection of handwritten text, such as in screenshots uploaded to AI applications, isn't supported.
* OCR: OCR doesn't run on images embedded in other files, such as Office documents.
* Exact data matching (EDM) and indexed document matching (IDM) aren't available for Endpoint DLP.
* Sensitivity labels: Supported through the Azure integration. Filtering might be limited to whether a file has a label.
* Data-in-motion rules: The **Action for Partial Classification** option isn't available.
* Issue card file details: File Creation Time, Last Modified, and Original File Type require Cortex agent 9.4 and later.
* Issue card: **Username** and **Hostname** appear only on issues with Medium severity and higher.
* Browser extension:
  * The endpoint must be joined to a domain, and Chrome and Edge must be managed browsers.
  * The extension always detects the account signed in to the browser. On Google and Microsoft websites, Cortex agent 9.4 and later detects the account signed in to the browser tab.
  * Extensions aren't enabled in Incognito or InPrivate mode by default.
  * The Cortex data security extension and the Prisma Browser extension (PBX) can't be installed together. Installing both can cause repeated scanning when users upload files.
  * Only custom web URLs can be a rule source. The predefined web application catalog can't be used as a source.
* Performance on Windows:
  * The DLP sandbox process uses about 200 MB of memory on average, and the agent uses less than 600 MB in total.
  * CPU usage can briefly reach 100% of one core during file uploads to supported applications.
  * Copying large folders or heavy use of removable media can increase CPU load.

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
