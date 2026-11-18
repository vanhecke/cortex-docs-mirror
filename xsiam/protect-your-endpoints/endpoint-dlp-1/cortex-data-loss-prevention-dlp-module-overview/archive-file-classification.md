---
description: >-
  Learn how Cortex Data Loss Prevention inspects archive files and applies
  data-in-motion rules to protect sensitive data.
tags:
  - cortex-xdr
  - cortex-xsiam
---

# Archive file classification

Archive file classification lets data loss prevention (DLP) inspect the files inside an archive, even when the archive is compressed. DLP applies your data-in-motion rules to the files inside the archive, so sensitive data stays protected even when a user packages it in an archive. Archive file classification is available on Cortex XDR agent 9.3 and later, and also applies to files written to a file share.

### Supported formats and file size <a href="#supported-formats-and-file-size" id="supported-formats-and-file-size"></a>

Archive file classification supports common archive formats, which vary by operating system. For the complete list, see [Supported files](..#windows-macos-supported-file-types-and-extensions).

The archive must be within the maximum supported file size. For more information, see [Agent limitations](..#agent-limitations).

### How archive file classification works <a href="#how-archive-file-classification-works" id="how-archive-file-classification-works"></a>

DLP opens the archive and classifies each supported file inside it, including files in folders and in archives nested inside the archive.

DLP enforces the result on the archive as a whole. If any file inside the archive matches a data profile in a data-in-motion rule, DLP applies the rule action (**Block**, **Report**, or **Allow**) to the entire archive. DLP doesn't block or allow individual files inside the archive.

### Password-protected archives <a href="#password-protected-archives" id="password-protected-archives"></a>

To control password-protected archives, add the password-protected filter to a data profile and use the data profile in a data-in-motion rule. DLP applies the rule action to any password-protected archive that matches.
