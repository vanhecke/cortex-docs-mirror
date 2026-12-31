# GCP HTTPS Load balancer is configured with SSL policy having TLS version 1.1 or lower
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_TARGET_HTTPS_PROXY
Clouds: GCP
FID: 60000278
FType: GCP HTTPS Load balancer is configured with SSL policy having TLS version 1.1 or lower
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-https-load-balancer-is-configured-with-ssl-policy-having-tls-version-1-1-or-lower

## Description

Using TLS versions 1.0 or 1.1 on Google Cloud Platform (GCP) HTTPS load balancers presents a significant security risk. These older protocols are vulnerable to known exploits and attacks, allowing attackers to intercept or manipulate data in transit. GCP HTTPS Load Balancers utilize SSL policies to define the security settings for encrypted communication. A misconfiguration involving the use of outdated TLS versions like 1.0 or 1.1 exposes the application and underlying infrastructure to various attacks such as man-in-the-middle attacks and session hijacking. This compromises confidentiality and integrity of data transmitted through the load balancer. The impact of this misconfiguration includes data breaches, service disruptions, and reputational damage. Modern TLS versions, like 1.2 and higher, offer robust encryption and protection against known vulnerabilities, ensuring secure communication and data protection. Employing stronger encryption is crucial for maintaining the confidentiality and integrity of sensitive data. To mitigate this, ensure all GCP HTTPS load balancers utilize TLS 1.2 or a later version in their SSL policies. Regularly review and update load balancer configurations to incorporate the latest security best practices and ensure compliance with industry standards.

## Remediation

Manual steps: Google Cloud Load Balancer Target HTTPS Proxy - Manual remediation steps: Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Click on 'load balancing components view' hyperlink at bottom of the page to view target proxies Click on 'TARGET PROXIES' tab Click on the reported HTTPS target proxy Click on the hyperlink under 'Load balancer' Click on the 'EDIT' button Select 'Frontend configuration', Click on HTTPS protocol rule Select SSL policy that uses TLS 1.2 version or create a new SSL policy with TLS 1.2 as Minimum TLS version from the dropdown for 'SSL policy' Click on 'DONE' Click on 'UPDATE'
