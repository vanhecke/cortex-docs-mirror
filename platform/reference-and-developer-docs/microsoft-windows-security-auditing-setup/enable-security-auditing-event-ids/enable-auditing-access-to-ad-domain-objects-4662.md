# Enable auditing access to AD domain objects - 4662
> Enable auditing for Active Directory domain object access event 4662.
Applies to: XDR
Other versions: XSIAM `../../reference/microsoft-windows-security-auditing-setup/enable-security-auditing-event-ids/enable-auditing-access-to-ad-domain-objects-4662.md`
src: cortex-xdr/reference-and-developer-docs/microsoft-windows-security-auditing-setup/enable-security-auditing-event-ids/enable-auditing-access-to-ad-domain-objects-4662

1. Log in to a Domain Controller as a domain admin.
2. In the **Start** menu, under **Administrative Tools**, open **Active Directory Users and Computers**.
3. In the left pane, locate the domain you want to audit. This will typically be the name of your network.
4.  To see more details, in the **View** menu, select **Advanced Features**.

5.  To view detailed information about your domain, right-click its name and select **Properties**.

6. Click the **Security** tab, usually located near the top of the **Properties** window.
7.  Click **Advanced** which is located within the Security tab or near the bottom of the window.

8.  In the **Advanced Security Settings** window that opens, select the **Auditing** tab and click **Add**.

9.  Click **Select a principal**.

10. In the window that opens, under **Enter the object name to select**, type **Everyone**, click **Check Names**, and then **OK**.

11. In the **Auditing Entry** window, do the following:
    * **Type:** To track only successful attempts, select **Success**.
    *   **Applies to:** To monitor actions by users within this group and any subgroups, select **Descendant User objects**.

    *   **Permissions:** To remove any existing permissions from this audit entry, click **Clear all**.

    * Scroll up to **Permissions** to see view the list of permissions. Click the checkbox next to **Full Control** which automatically selects all the individual permissions below it.
    *   Uncheck the boxes next to the following:

        * **List contents**
        * **Read all properties**
        * **Read permissions**

    * Click **OK** to save the changes.
12. Repeat step 11, with the following values in **Applies to**:
    * **Descendant Group Objects**
    * **Descendant Computer Objects**
    * **Descendant msDS-GroupManagedServiceAccount Objects**
    * **Descendant msDS-ManagedServiceAccount Objects**
    *   **Descendant msDS-DelegatedManagedServiceAccount Objects**

### Note
The **Descendant msDS-DelegatedManagedServiceAccount Objects** configuration is relevant only for Windows Server 2025.
