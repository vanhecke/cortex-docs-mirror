---
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# XDR Collectors 1.4.3 (Major)

The XDR Collectors major release for Windows 1.4.3.1686 was released as part of the following releases of Cortex Cloud:

* 1.0 on February 16, 2025
* 1.1 on April 27, 2025
* 1.2 on July 20, 2025
* 1.3 on November 9, 2025
* 2.0 on January 25, 2026
* 2.1 on May 3, 2026
* 2.2 on July 20, 2026
* 2.3 on October 18, 2026

The following table describes the changes integrated for this release:

| FEATURE/ISSUE                                                                   | DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| New XDR Collector release versions for supporting different versions of Windows | <p>To provide compatibility to older and newer versions of Windows, Cortex Cloud now supports the following XDR Collector major versions:</p><ul><li><strong>XDRC 1.4.3 (Old line)</strong>: Supports Windows 8 and Windows Server 2012 R2 versions, including supported older versions. These versions will be maintained in their current state and will only receive critical fixes going forward. This version is based on the existing 1.4.X XDRC line.</li><li><strong>XDRC 1.5.0 (New line)</strong>: Supports Windows 10 and above OS versions. These versions will receive all new features and development going forward, including OpenSSL 3+. This version is based on the new 1.5.X XDRC release.</li></ul> |
| CPATR-25963                                                                     | An issue with the XDR Collectors checking component tags is now fixed that sometimes caused duplicate logs, unnecessary downloads, and redundant copying operations.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| CPATR-27427                                                                     | An issue with an HTTP header in the XDR Collectors server is now fixed that caused duplicate logs in some cases.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
