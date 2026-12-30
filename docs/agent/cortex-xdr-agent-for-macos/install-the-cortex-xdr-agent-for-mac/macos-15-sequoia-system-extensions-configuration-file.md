# macOS 15 Sequoia system extensions configuration file

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for MacOS > Install the Cortex XDR Agent for Mac > macOS 15 Sequoia system extensions configuration file
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-macos/install-the-cortex-xdr-agent-for-mac/macos-15-sequoia-system-extensions-configuration-file
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
This flow details how to deploy the Cortex XDR agent on macOS 15 Sequoia endpoints using the Palo Alto Networks system extensions configuration file.

When applying the configuration profile on older OS versions, and then upgrading to macOS 15 Sequoia, some fields may not be propagated properly due to known macOS issue. We recommend creating a smart/dynamic group of machines running macOS 15 Sequoia, and applying this profile only to this group.

1. If this has not been done previously, follow the instructions for installing the unified configuration profile to your MDM tool. [Install with a unified configuration profile for MDMs](install-with-a-unified-configuration-profile-for-mdms.md)
2. Download the signed or unsigned system extensions configuration profile.
   *   [Download the signed configuration profile ](#signed-configuration-profile)(CortexXDR_SystemExtensionsSequoia_V1_SignedPANW.mobileconfig)

       SHA256: 35796ab146072f9beef9fc0398d567cba23432244ff38268124b16aa000ab148

       MD5: e354fb7dcf7e17fe21982f3974537e61
   *   [Download the unsigned configuration profile ](#unsigned-configuration-profile)(CortexXDR_SystemExtensionsSequoia_V1_UnsignedPANW.mobileconfig)

       SHA256: f852abf35b525bc4eb25ad05b4590980c72ebfc623eeeda958f4e32cabcf9941

       MD5: 66aaf5535d5eba67ef8df9f2bf28980a
3. Create a smart/dynamic group of machines running macOS 15 Sequoia in your organization.
4. Upload/install the profile, and add this smart group to the profile’s targets.

#### Signed configuration profile

[spaces%2FF17StndVKnnS2AnrmZNW%2Fuploads%2Fgit-blob-2176676ef3399a2d68907b68540e14881e66162b%2FCortexXDR_SystemExtensionsSequoia_V1_SignedPANW.mobileconfig.zip](https://1768291249-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FF17StndVKnnS2AnrmZNW%2Fuploads%2Fgit-blob-2176676ef3399a2d68907b68540e14881e66162b%2FCortexXDR_SystemExtensionsSequoia_V1_SignedPANW.mobileconfig.zip?alt=media)

#### Unsigned configuration profile

[spaces%2FF17StndVKnnS2AnrmZNW%2Fuploads%2Fgit-blob-cda489fd903ae1383d69af0cdad7d3242686da60%2FCortexXDR_SystemExtensionsSequoia_V1_Unsigned.mobileconfig.zip](https://1768291249-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FF17StndVKnnS2AnrmZNW%2Fuploads%2Fgit-blob-cda489fd903ae1383d69af0cdad7d3242686da60%2FCortexXDR_SystemExtensionsSequoia_V1_Unsigned.mobileconfig.zip?alt=media)
