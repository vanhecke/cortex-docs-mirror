# Configure an engine to use custom certificates

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Configure engines > Configure an engine to use custom certificates
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime

You can replace the default self-signed certificate for the engine with your own certificate.

1.  Find the two files created by the engine. The default location is **`/usr/local/demisto`**.

    **`d1.key.pem`**

    **`d1.cert.pem`**
2. Replace the contents of these files with your own certificates.
3.  Change file owner to demisto:

    **`chown -R demisto:demisto d1.key.pem`**

    **`chown -R demisto:demisto d1.cert.pem`**
4.  Set the file permissions:

    **`chmod 600 d1.key.pem`**

    **`chmod 644 d1.cert.pem`**
