# GCP Cloud Asset Inventory is disabled

ID: posture/detection-rules-gcp-cloud-asset-inventory-is-disabled
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Cloud Asset Inventory being disabled hinders comprehensive asset visibility and control, increasing the risk of misconfigurations and security breaches. Cloud Asset Inventory provides centralized metadata for all Google Cloud and Anthos assets. Disabling this service prevents monitoring of asset changes, hindering detection of unauthorized modifications or deployments. Attackers could exploit this lack of visibility to compromise resources undetected. Without Cloud Asset Inventory, identifying misconfigured or compromised assets becomes significantly more difficult. Comprehensive asset inventory is crucial for security analysis, compliance auditing, and efficient resource management, minimizing the attack surface. It is recommended to enable GCP Cloud Asset Inventory for centralized visibility and control over your cloud assets.

## Response

Login to the GCP console Under 'APIs and Services', navigate to the 'API Library' (Left Panel) Search and select 'Cloud Asset API' Click 'ENABLE'.
