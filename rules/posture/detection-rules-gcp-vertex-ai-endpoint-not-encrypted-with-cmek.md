# GCP Vertex AI Endpoint not encrypted with CMEK
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: VERTEX_AI_AIPLATFORM_ENDPOINT
Clouds: GCP
FID: 60001478
FType: GCP Vertex AI Endpoint not encrypted with CMEK
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-endpoint-not-encrypted-with-cmek

## Description

GCP Vertex AI Endpoints lacking Customer Managed Encryption Keys (CMEK) pose a significant data security risk. Vertex AI Endpoints, used for deploying machine learning models, store sensitive model data and prediction results. Without CMEK, this data relies solely on Google's default encryption, potentially leaving it vulnerable to unauthorized access if Google's infrastructure is compromised. Attackers could exploit this misconfiguration to steal intellectual property or sensitive data used in model training. Failure to encrypt Vertex AI Endpoints with CMEK results in a significant data breach risk, impacting confidentiality and potentially leading to regulatory fines for non-compliance. Using CMEK provides granular control over encryption keys, improving data security posture and enabling compliance with data protection regulations. It allows for key rotation and revocation, minimizing the impact of potential key compromises. Implement CMEK for all Vertex AI Endpoints. Regularly rotate encryption keys to further enhance security. Ensure only authorized personnel have access to CMEK management. Monitor access logs and implement robust key management practices.

## Remediation

Manual steps: GCP Vertex AI Endpoint - Manual remediation steps: To Create a New Vertex AI Endpoint with CMEK Note: Google Cloud requires CMEK to be configured during the initial creation of the endpoint. You cannot retroactively encrypt an existing endpoint. Log in to the Google Cloud console Navigate to the Agent Platform service In the left-hand navigation panel, under the Models section, click on Endpoints Select the ENDPOINTS tab Click + CREATE Provide an Endpoint name and select your desired Region Configure your Access preferences (e.g., Standard, Private Service Connect) Expand the Advanced options dropdown Check the box for Use a customer-managed encryption key (CMEK) Select your specific Cloud KMS key from the dropdown menu (ensure the key resides in the same region as your endpoint) Click CONTINUE (Optional) Configure any immediate Model settings or Model monitoring requirements, clicking CONTINUE after each section Click CREATE to deploy your CMEK-encrypted endpoint To Delete an Existing Vertex AI Endpoint Note: Before deleting an endpoint, Google Cloud enforces that it must be empty. You cannot delete an endpoint that currently hosts active models. Log in to the Google Cloud console Navigate to the Agent Platform service In the left-hand navigation panel, under the Models section, click on Endpoints Select the ENDPOINTS tab Click on the name of the specific endpoint you want to delete Undeploy any models deployed to the endpoint before attempting to delete the endpoint For each model listed, click on the deployed model(s) or the three-dot menu (View More) and select Undeploy model from endpoint In the confirmation dialog, click Undeploy. Repeat this step until all models have been successfully removed Once the endpoint is entirely empty, navigate back to the main ENDPOINTS tab Check the box next to your alerting/unused endpoint Click the DELETE button (often represented by a trash can icon) at the top of the console and confirm the deletion
