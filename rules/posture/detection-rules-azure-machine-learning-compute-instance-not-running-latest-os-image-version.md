# Azure Machine Learning compute instance not running latest OS Image Version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_MACHINE_LEARNING_COMPUTE
Clouds: AZURE
FID: 60000972
FType: Azure Machine Learning compute instance not running latest OS Image Version
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-machine-learning-compute-instance-not-running-latest-os-image-version

## Description

Azure Machine Learning compute instances operating on outdated OS images pose a significant security risk. Outdated images lack critical security patches, increasing the likelihood of exploitation and compromise. Azure Machine Learning compute instances rely on OS images for their functionality. Using outdated images leaves them susceptible to known vulnerabilities, potentially allowing attackers to gain unauthorized access and manipulate models or data. This misconfiguration exposes sensitive machine learning assets to various threats, including malware injection and data breaches. The impact of this misconfiguration could be severe, ranging from data loss and model corruption to full system compromise and reputational damage. Maintaining updated OS images is crucial for mitigating these risks and ensuring the confidentiality, integrity, and availability of machine learning resources. To remediate this, regularly update compute instances to the latest OS image version. Automate this process using infrastructure-as-code or scheduled updates. Establish a baseline configuration to ensure new instances always start with the most current OS image.

## Remediation

To ensure your Azure Machine Learning compute instances are running the latest available image version, follow these remediation steps: Recreate the Compute Instance. This will ensure it is provisioned with the latest VM image, including all recent updates and security patches. - Steps: Backup Important Data: Store notebooks in the User files directory to persist them. Mount data to persist files. Re-create the Instance: Delete the existing compute instance. Provision a new compute instance with latest OS image version. Restore Data: Restore notebooks and mounted data to the newly created instance. Note: This will result in the loss of data and customizations stored on the instance's OS and temporary disks.
