---
description: >-
  Configure Active Directory domain object auditing for Windows Event ID 4662 in
  Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Enable auditing access to AD domain objects - 4662

1. Log in to a Domain Controller as a domain admin.
2. In the **Start** menu, under **Administrative Tools**, open **Active Directory Users and Computers**.
3. In the left pane, locate the domain you want to audit. This will typically be the name of your network.
4.  To see more details, in the **View** menu, select **Advanced Features**.

    ![image5.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-3b7da58b160f861f2fa91d5a9211499677fbefb9%2Fe9c834431ca13c9932ada260624602ad9e93688a692d544828ade5fe4b03ab6c.png?alt=media\&token=926ae9a9-c283-4e04-8292-a9a25f327701){width=70%\}
5.  To view detailed information about your domain, right-click its name and select **Properties**.

    ![image2.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-ba2f783fdb9637d4c6911d855550db8bb3ecebcd%2F8b9c0465f7fced758daf5dc61811577d37453b8cc61221dac4d004cf4c479afc.png?alt=media\&token=4892a440-f936-447d-b8a9-7db0ab6ca209){width=70%\}
6. Click the **Security** tab, usually located near the top of the **Properties** window.
7.  Click **Advanced** which is located within the Security tab or near the bottom of the window.

    ![image4.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-3838b55dbfb030c18991114485acaf2237a68b87%2Fb143c3c4b2582aa3c62279bfbe4fd4dfee379125433f4d0c6ab5ea506bc56516.png?alt=media\&token=3291852f-870f-4790-8f20-c2cfc739827a){width=70%\}
8.  In the **Advanced Security Settings** window that opens, select the **Auditing** tab and click **Add**.

    ![image1.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-4b67ce4826687ad331a6c53a8ef7f67768d54a63%2F56a9fabe5157856d233b92fb74303bf2db62eb2ca66d64be9b83b3fcb29434fc.png?alt=media\&token=37c89a5e-b413-4bdc-ac85-8d234022f360){width=70%\}
9.  Click **Select a principal**.

    ![image3.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-caf2ee74bedab427fc208d57ea61dcf705ba942a%2F6d9cbd62f04931221077cfc8f71e1f7b68d4b8b274b29f775fae31f39646d0e9.png?alt=media\&token=7cc241a4-f0ff-49a0-8446-f31024c831f1){width=70%\}
10. In the window that opens, under **Enter the object name to select**, type **Everyone**, click **Check Names**, and then **OK**.

    ![image34.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-be09f65bbf1bb809538b64aaf2055dd0de4c86d8%2F3987669e5badd47fb1747d38f368afa229e3860da1121e656bfd25d40a3ae912.png?alt=media\&token=5e7273e9-00fd-4a1d-b56b-ddcb026b5b29){width=70%\}
11. In the **Auditing Entry** window, do the following:
    * **Type:** To track only successful attempts, select **Success**.
    *   **Applies to:** To monitor actions by users within this group and any subgroups, select **Descendant User objects**.

        ![image16.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-ddc4240709e04b724dfcc460606415d1600bd950%2Fa70f6e11eec48ece3d9d8c7971c1cf890b397a1dbf5df6be8b1cc9e910c80513.png?alt=media\&token=108d8a9d-49e5-488c-9d68-89e1237726ad){width=70%\}
    *   **Permissions:** To remove any existing permissions from this audit entry, click **Clear all**.

        ![image23.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-370b33eb26f0a2ff2952db1bf396b5b4a0c080c6%2F75d0b62d363192ab0f6856db9fd9e73c40cba23defca568a2a99793061fb92d4.png?alt=media\&token=a568f5f4-482c-4af3-9952-e55647bbdaa8){width=70%\}
    * Scroll up to **Permissions** to see view the list of permissions. Click the checkbox next to **Full Control** which automatically selects all the individual permissions below it.
    *   Uncheck the boxes next to the following:

        * **List contents**
        * **Read all properties**
        * **Read permissions**

        ![image35.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-69dc2aeafef7fb5f42cb59058467a828589e7350%2F26479eddca55e9def6e3632551e4070c72cb0d026bf1290c13b4e8b89c6824f0.png?alt=media\&token=32b0bd77-b374-4751-b54b-3b40f37a8355){width=70%\}
    * Click **OK** to save the changes.
12. Repeat step 11, with the following values in **Applies to**:
    * **Descendant Group Objects**
    * **Descendant Computer Objects**
    * **Descendant msDS-GroupManagedServiceAccount Objects**
    * **Descendant msDS-ManagedServiceAccount Objects**
    *   **Descendant msDS-DelegatedManagedServiceAccount Objects**

        <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>The <strong>Descendant msDS-DelegatedManagedServiceAccount Objects</strong> configuration is relevant only for Windows Server 2025.</p></div>
