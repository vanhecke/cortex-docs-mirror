---
tags:
  - cortex-xdr-agent-9.3
  - cortex-xdr-agent
---

# MacOS Bluetooth MDM profile

Follow these steps to deploy the MDM profile for macOS endpoints running the Cortex XDR agent with the device control Bluetooth feature, using the Palo Alto Networks Bluetooth configuration profile file. This configuration is only needed if you are using the Mac Bluetooth device control feature.

1. If this has not been done previously, follow the instructions for installing the unified configuration profile to your MDM tool. [Install with a unified configuration profile for MDMs](install-with-a-unified-configuration-profile-for-mdms)
2. Download the signed or unsigned configuration profile.
   *   [Download the Signed Bluetooth profile](#signed-bluetooth-profile) (CortexXDR\_Bluetooth\_Profile\_V1\_Signed.zip)

       SHA256: 4a57adc67db69f176acf8b57dcb8b5ba38f6b584eef3383f1ed7b559b8b47111

       MD5: ff66783e221e2ed9031813c0f99f0246
   *   [Download the Unsigned Bluetooth profile ](#unsigned-bluetooth-profile)(CortexXDR\_Bluetooth\_Profile\_V1\_Unsigned.zip)

       SHA256: bce9b1c0f168769b89ef5b61859b853fc9cf93120fce96c2c3e1516624d432da

       MD5: 6de66957617145252a65d4faf8d5c49d
3. Upload/install the profile.

#### Signed Bluetooth profile

{% file src="https://517755450-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FuBmMrMEHkk0xAv8axZos%2Fuploads%2Fgit-blob-ca3b5bc1ab2068aadd8c5c13600572a383a151a9%2FCortexXDR_Bluetooth_Profile_V1_Signed.zip?alt=media" %}

#### Unsigned Bluetooth profile

{% file src="https://517755450-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FuBmMrMEHkk0xAv8axZos%2Fuploads%2Fgit-blob-edbb3ea3467c40707d88918e099fe564acabdb3e%2FCortexXDR_Bluetooth_Profile_V1_Unsigned%20.zip?alt=media" %}
