# Enable LDAP server events logging using RegEdit

Path: Cortex XSIAM Documentation > Reference and developer docs > Reference > Microsoft Windows security auditing setup > Enable LDAP server events logging (1644) > Enable LDAP server events logging using RegEdit
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/reference/microsoft-windows-security-auditing-setup/enable-ldap-server-events-logging-1644/enable-ldap-server-events-logging-using-regedit
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/microsoft-windows-security-auditing-setup/enable-ldap-server-events-logging-1644/enable-ldap-server-events-logging-using-regedit
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure LDAP server Event ID 1644 logging through Registry Editor for Cortex XSIAM.

Make the following changes on all LDAP servers in the domain for which you want to configure auditing.

1. Log in as an administrator to a computer in the domain that you want to configure.
2. In the **Start** menu, type **regedit** to open the Registry Editor.
3.  Add the following values on the Domain controller registry.

    ```programlisting
    [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics]
    "15 Field Engineering"=dword:00000005
    [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Parameters]
    "Expensive Search Results Threshold"=dword:00000001
    "Inefficient Search Results Threshold"=dword:00000001
    "Search Time Threshold (msecs)"=dword:00000001
    ```
