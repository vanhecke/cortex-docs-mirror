# Application Security - Policy Management permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Cloud Security and Posture Management permissions > Application Security permissions > Application Security - Policy Management permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/cloud-security-and-posture-management-permissions/application-security-permissions/application-security-policy-management-permissions
Products: cortex-xdr
Summary: Configure permissions for Application Security policy management.
This section describes how to configure Application Security Policy Management (rules and policies) permissions.

AppSec Rules

AppSec Rules are individual security detection rules that define what security issues to detect in code, IaC templates, packages, and CI/CD configurations. Each rule has a severity, category, and detection logic. Rules are the building blocks of AppSec Policies. To access AppSec Rules, go to Modules → Application Security → Policy Management → AppSec Rules.

For more information, see Application Security rules.

- None: No access to AppSec Rules. — SOC Tier-1 and 2 Analysts: Rule configuration is outside the scope of case investigation.
- View: SOC Tier-3 Analyst: May need to review detection rules to understand why specific findings were generated.
- View: Threat Hunter: Reviews detection rules to understand coverage and identify detection gaps.
- View/Edit: Full access to manage AppSec Rules. Includes all View capabilities plus: create new rules via the Rules Wizard, edit existing rules, enable/disable rules, delete rules, and clone rules. Also grants access to the Rules Wizard steps (Code/Logic and Details). — Security Engineer: Creates custom detection rules, tunes built-in rules, and manages rule severity.

AppSec Policies

AppSec policies are collections of rules with configurable actions (detect or prevent). Policies define the enforcement behavior, whether findings should be reported only (detect) or should block PRs/CI-CD pipelines (prevent). Policies can be scoped to specific assets/repositories and configured with triggers and actions. They are the primary mechanism for enforcing security guardrails in the development lifecycle. To access AppSec Policies, go to Modules → Application Security → Policy Management → AppSec Policies.

For more information, see Application Security policies.

- None: No access to AppSec Policies. — SOC Tier-1 and 2 Analysts: Rule configuration is outside the scope of case investigation.
- View: SOC Tier-3 Analyst: May need to review policies to understand enforcement behavior during investigations.
- View: Threat Hunter: Reviews policies to understand what is being enforced and identify policy gaps
- View/Edit: Full access to manage AppSec Policies. Includes all View capabilities plus: create new policies via the Policies Wizard, edit existing policies, enable/disable policies, delete policies, and clone policies. Also grants access to all Policies Wizard steps (General, Conditions, Scope, Triggers & Actions, Summary). — Security Engineer: Creates and manages security policies, configures detection/prevention actions, and guardrails.

Required and recommended permissions

To effectively configure Application Security policies, administrators need visibility into the broader cloud environment to understand how policies map to cloud workloads and external integrations.

- Policies: View: Recommended for AppSec Rules and Policies to view related cloud workload policies for policy and rule context.
- Policies: View/Edit: Recommended for AppSec Rules and Policies to edit cloud workload policies alongside AppSec rules and policies.
- Integrations: View — Recommended for AppSec Policies to view the integration context for policy scoping.
