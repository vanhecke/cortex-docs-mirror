# XDM_CONST.REGISTRY_VALUE_TYPE
Applies to: XSIAM
src: xsiam-data-model-schema/consts/registry-value-type

Registry value type. See https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types.

| Original | Mapped | Description |
|---|---|---|
| REG\_BINARY | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_BINARY | Binary data in any form. |
| REG\_DWORD | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD | A 32-bit number. |
| REG\_DWORD\_LITTLE\_ENDIAN | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_LITTLE\_ENDIAN | A 32-bit number in little-endian format. Windows is designed to run on little-endian computer architectures. Therefore, this value is defined as REG\_DWORD in the Windows header files. |
| REG\_DWORD\_BIG\_ENDIAN | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_BIG\_ENDIAN | A 32-bit number in big-endian format. Some UNIX systems support big-endian architectures. |
| REG\_EXPAND\_SZ | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_EXPAND\_SZ | A null-terminated string that contains unexpanded references to environment variables (for example, "%PATH%"). It will be a Unicode or ANSI string depending on whether you use the Unicode or ANSI functions. To expand the environment variable references, use the ExpandEnvironmentStrings function. |
| REG\_LINK | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_LINK | A null-terminated Unicode string that contains the target path of a symbolic link that was created by calling the RegCreateKeyEx function with REG\_OPTION\_CREATE\_LINK. |
| REG\_MULTI\_SZ | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_MULTI\_SZ | A sequence of null-terminated strings, terminated by an empty string (\0). The following is an example: String1\0String2\0String3\0LastString\0\0 The first \0 terminates the first string, the second to the last \0 terminates the last string, and the final \0 terminates the sequence. Note that the final terminator must be factored into the length of the string. |
| REG\_NONE | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_NONE | No defined value type. |
| REG\_QWORD | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_QWORD | A 64-bit number. |
| REG\_QWORD\_LITTLE\_ENDIAN | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_QWORD\_LITTLE\_ENDIAN | A 64-bit number in little-endian format. Windows is designed to run on little-endian computer architectures. Therefore, this value is defined as REG\_QWORD in the Windows header files. |
| REG\_SZ | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_SZ | A null-terminated string. This will be either a Unicode or an ANSI string, depending on whether you use the Unicode or ANSI functions. |
