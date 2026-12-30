# How DLP classifies files

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint DLP > How DLP classifies files
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-dlp-1/how-dlp-classifies-files
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/endpoint-dlp-1/how-dlp-classifies-files
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Learn how Cortex Data Loss Prevention identifies file types and inspects files, including archives, before it applies data-in-motion rules.

## How DLP classifies files

Before data loss prevention (DLP) applies a data-in-motion rule, DLP classifies the file: DLP identifies the file type and inspects the file content against the data profiles in your rules. Your data-in-motion rules then decide whether DLP blocks, reports, or allows the file. Classification applies on every channel, including files written to a network file share.

#### Supported file types

For the file types that DLP classifies on Windows and macOS, see [Windows/macOS supported file types and extensions](cortex-data-loss-prevention-dlp-module-overview.md).

#### How DLP identifies the file type

On endpoints running Cortex XDR agent 9.4 and later, DLP identifies a file by its content instead of its file extension. Renaming a file doesn't get the file past your rules. For example, if a user renames `report.pdf` to `report.log`, DLP still identifies the file as a PDF, scans the sensitive data inside, and applies the matching data-in-motion rule.

DLP identifies text-based files, such as CSV, source code, and plain text files, by their file extension. On Windows, DLP also uses the file extension when a file is saved to USB, or when an application opens a file that DLP hasn't classified yet.

When a DLP issue involves a classified file, the issue card shows the detected file type as **Original File Type**. If the file extension doesn't match the **Original File Type**, the user might have tried to disguise the file. For more information, see View the DLP issue card panel.

#### How DLP inspects archives

On endpoints running Cortex XDR agent 9.3 and later, DLP opens archives, including compressed archives, and classifies each supported file inside them. This includes files in folders and in archives nested inside the archive.

DLP enforces the result on the archive as a whole. If any file inside the archive matches a data profile in a data-in-motion rule, DLP applies the rule action (**Block**, **Report**, or **Allow**) to the entire archive. DLP doesn't block or allow individual files inside the archive.

To control password-protected archives, add the password-protected filter to a data profile and use the data profile in a data-in-motion rule. DLP applies the rule action to any password-protected archive that matches.
