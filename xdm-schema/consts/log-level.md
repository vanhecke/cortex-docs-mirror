---
tags:
  - cortex-xsiam
---

# XDM\_CONST.LOG\_LEVEL

The event's level of importance.

| Original | Mapped                               | Description                                                                                                                                                                                            |
| -------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 8000     | XDM\_CONST.LOG\_LEVEL\_EMERGENCY     | Indicates a catastrophic failure or system-wide issue or security incident requires immediate attention.                                                                                               |
| 7000     | XDM\_CONST.LOG\_LEVEL\_ALERT         | Indicates a severe issue or security event that requires immediate attention but does not necessarily mean that the application or system has completely failed or has been compromised.               |
| 6000     | XDM\_CONST.LOG\_LEVEL\_CRITICAL      | Indicates a critical error or problem which prevents the application from continuing to run.                                                                                                           |
| 5000     | XDM\_CONST.LOG\_LEVEL\_ERROR         | Indicates an error or problem that has occurred, but the application can still continue running.                                                                                                       |
| 4000     | XDM\_CONST.LOG\_LEVEL\_WARNING       | Indicates a potential problem or a potential security issue that should be addressed.                                                                                                                  |
| 3000     | XDM\_CONST.LOG\_LEVEL\_NOTICE        | Provides non-critical information that may be helpful for troubleshooting or debugging purposes. This level is typically used for messages that are more informational than warning or error messages. |
| 2000     | XDM\_CONST.LOG\_LEVEL\_INFORMATIONAL | Provides general information, such as startup messages or progress updates.                                                                                                                            |
| 1000     | XDM\_CONST.LOG\_LEVEL\_DEBUG         | Provides fine-grained informational messages that are typically only relevant during debugging or investigation.                                                                                       |
