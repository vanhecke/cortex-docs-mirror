# Configure an engine to use custom certificates

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Configure engines > Configure an engine to use custom certificates
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/configure-engines/configure-an-engine-to-use-custom-certificates
Products: cortex-xsiam
Summary: Configure custom certificates for secure Cortex XSIAM engine communication.
You can replace the default self-signed engine certificate with your own certificate.

1.  Find the two files created by the engine. The default location is `/usr/local/demisto`.

    `d1.key.pem`

    `d1.cert.pem`
2. Replace the contents of these files with your own certificates.
3.  Change the file owner to demisto:

    `chown -R demisto:demisto d1.key.pem`

    `chown -R demisto:demisto d1.cert.pem`
4.  Set the file permissions:

    `chmod 600 d1.key.pem`

    `chmod 644 d1.cert.pem`
