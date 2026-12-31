# Configure an engine to use custom certificates
> Configure custom certificates for secure Cortex engine communication.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-an-engine-to-use-custom-certificates, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-an-engine-to-use-custom-certificates, cortex-agentix/configure-cortex-agentix/engines/configure-engines/configure-an-engine-to-use-custom-certificates

[only XSIAM]

You can replace the default self-signed engine certificate with your own certificate.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can replace the default self-signed certificate for the engine with your own certificate.

[/only]

1.  Find the two files created by the engine. The default location is `/usr/local/demisto`.

    `d1.key.pem`

[only XSIAM]

    `d1.cert.pem`
2. Replace the contents of these files with your own certificates.
3.  Change the file owner to demisto:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    **`d1.cert.pem`**
2. Replace the contents of these files with your own certificates.
3.  Change file owner to demisto:

[/only]

[only AGENTIX]

    `d1.cert.pem`
2. Replace the contents of these files with your own certificates.
3.  Change the file owner to `demisto`:

[/only]

    `chown -R demisto:demisto d1.key.pem`

    `chown -R demisto:demisto d1.cert.pem`
4.  Set the file permissions:

    `chmod 600 d1.key.pem`

    `chmod 644 d1.cert.pem`
