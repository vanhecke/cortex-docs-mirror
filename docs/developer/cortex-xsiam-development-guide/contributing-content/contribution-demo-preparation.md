# Contribution demo preparation

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Contributing content > Contribution demo preparation
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/contributing-content/contribution-demo-preparation
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for preparing a content contribution demo.
A demo is the last stage required before the contribution is merged into the content internal repo. To be as prepared as possible and to avoid post-demo change requests, review all of the steps below.

> **Note:** A contribution demo is not required for community-supported content packs.

### General notes

* The purpose of the demo is to verify the contribution meets Cortex XSIAM standards and to check that features work as expected, while providing a satisfactory user experience.
* The contributor, the PR reviewer, and in some cases a security reviewer, participate in the demo.
* The demo can take up to one hour.

### Before the demo

* Verify the change requests from your code review are fully addressed and fixed.
* Prepare a Cortex XSIAM tenant that has all recent changes and has the most updated version of your content pack. The demo is performed in this environment.

### Demo agenda and workflow

The following may vary based on the size and scope of the contribution.

- Product Overview: Short general explanation about the product.
- Use Cases Overview: The specific use cases for the customer.
- Integration Commands Overview: Review which commands are implemented.
- Demo Integration Instance Configuration: Verify it's clear how to retrieve required credentials.
- Demo Integration Instance Configuration: Verify correct error handling - what happens when credentials are incorrect.
- Demo Integration Commands: [Python code conventions](../integrations-and-scripts/developing/python-code-conventions.md)
- Demo Integration Commands: [Context and outputs](../integrations-and-scripts/developing/context-and-outputs.md)
- Demo Integration Commands: [Context standards](../integrations-and-scripts/developing/context-standards.md)
- Demo Fetch Incidents (if applicable): Verify that incidents are fetched and displayed correctly.
- Demo Playbooks (if applicable): Verify that playbooks run as expected.
- Review Layouts, Alert and Indicator Types, Alert and Indicator Fields, and Classifiers (if applicable).: Verify layout is bound to incident/indicator type.
- Review Layouts, Alert and Indicator Types, Alert and Indicator Fields, and Classifiers (if applicable).: 
- Review Layouts, Alert and Indicator Types, Alert and Indicator Fields, and Classifiers (if applicable).: Verify alert/indicator fields are bound to alert/indicator types.
- Review Layouts, Alert and Indicator Types, Alert and Indicator Fields, and Classifiers (if applicable).: Verify classifier is bound to incident type.
- Review Layouts, Alert and Indicator Types, Alert and Indicator Fields, and Classifiers (if applicable).: Verify playbook is bound to an incident type.

### After the demo

* If changes were requested during the demo by the reviewers, make and commit these changes.
* After all requested changes are made, the PR is merged.
