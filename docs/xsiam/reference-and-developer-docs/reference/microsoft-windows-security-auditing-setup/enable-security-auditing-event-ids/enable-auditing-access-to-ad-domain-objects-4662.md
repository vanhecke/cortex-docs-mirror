# Enable auditing access to AD domain objects - 4662

Path: Cortex XSIAM Documentation > Reference and developer docs > Reference > Microsoft Windows security auditing setup > Enable security auditing event IDs > Enable auditing access to AD domain objects - 4662
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/reference/microsoft-windows-security-auditing-setup/enable-security-auditing-event-ids/enable-auditing-access-to-ad-domain-objects-4662
Products: cortex-xsiam
Summary: Configure Active Directory domain object auditing for Windows Event ID 4662 in Cortex XSIAM.
1. Log in to a Domain Controller as a domain admin.
2. In the **Start** menu, under **Administrative Tools**, open **Active Directory Users and Computers**.
3. In the left pane, locate the domain you want to audit. This will typically be the name of your network.
4.  To see more details, in the **View** menu, select **Advanced Features**.

    [image: image5.png]{width=70%}
5.  To view detailed information about your domain, right-click its name and select **Properties**.

    [image: image2.png]{width=70%}
6. Click the **Security** tab, usually located near the top of the **Properties** window.
7.  Click **Advanced** which is located within the Security tab or near the bottom of the window.

    [image: image4.png]{width=70%}
8.  In the **Advanced Security Settings** window that opens, select the **Auditing** tab and click **Add**.

    [image: image1.png]{width=70%}
9.  Click **Select a principal**.

    [image: image3.png]{width=70%}
10. In the window that opens, under **Enter the object name to select**, type **Everyone**, click **Check Names**, and then **OK**.

    [image: image34.png]{width=70%}
11. In the **Auditing Entry** window, do the following:
    * **Type:** To track only successful attempts, select **Success**.
    *   **Applies to:** To monitor actions by users within this group and any subgroups, select **Descendant User objects**.

        [image: image16.png]{width=70%}
    *   **Permissions:** To remove any existing permissions from this audit entry, click **Clear all**.

        [image: image23.png]{width=70%}
    * Scroll up to **Permissions** to see view the list of permissions. Click the checkbox next to **Full Control** which automatically selects all the individual permissions below it.
    *   Uncheck the boxes next to the following:

        * **List contents**
        * **Read all properties**
        * **Read permissions**

        [image: image35.png]{width=70%}
    * Click **OK** to save the changes.
12. Repeat step 11, with the following values in **Applies to**:
    * **Descendant Group Objects**
    * **Descendant Computer Objects**
    * **Descendant msDS-GroupManagedServiceAccount Objects**
    * **Descendant msDS-ManagedServiceAccount Objects**
    *   **Descendant msDS-DelegatedManagedServiceAccount Objects**

        > **Note:**
> NoteThe **Descendant msDS-DelegatedManagedServiceAccount Objects** configuration is relevant only for Windows Server 2025.
