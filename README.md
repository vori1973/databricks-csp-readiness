# Azure Databricks Compliance Security Profile Readiness

## Workspace Inventory and Validation Guide

A step-by-step method to find Azure Databricks workspaces across large
subscription estates, identify workspaces declared to process regulated data,
and validate their reported Compliance Security Profile status.

This directory is self-contained. The source assessment document is not
required to deploy or operate these controls.

Azure Policy cannot inspect workload data or determine whether a workspace is
regulated. The classification must come from the organization's data owners and
data-governance process.

Use the `RegulatoryStandard` tag as the declaration:

- `NONE` means the workspace has been reviewed and is not regulated.
- A value such as `HIPAA`, `HITRUST`, or `IRAP_PROTECTED` means the workspace is
  regulated under that standard.
- Regulated tag values must exactly match the values returned by the workspace's
  `properties.enhancedSecurityCompliance.complianceSecurityProfile.complianceStandards`
  property.

The files implement two complementary controls:

1. `audit-databricks-regulatory-classification.json` flags unclassified
   workspaces.
2. `audit-regulated-databricks-csp.json` flags declared regulated workspaces
   when CSP is not enabled or the declared standard is not selected.

Run the Azure Resource Graph queries in this order:

1. `databricks-workspaces-by-subscription.kql` identifies accessible
   subscriptions containing Databricks workspaces and summarizes workspace
   names, counts, and regions. Compare its scope with the subscriptions that
   the assessment is expected to cover; missing subscriptions can indicate an
   RBAC or query-scope gap.
2. `regulated-databricks-workspaces.kql` produces the workspace-level
   classification and CSP review list.

Use Resource Graph for inventory and Azure Policy compliance for the ongoing
governance signal. The subscription query identifies where Databricks exists;
it does not determine whether any workspace contains regulated data.

## Tenant-wide policy scope

Azure Policy is not assigned directly to a Microsoft Entra tenant. To cover all
subscriptions in a tenant, create and assign both custom policies at the
**Tenant Root Management Group**. The assignments are inherited by its child
management groups and subscriptions.

Confirm that:

- every in-scope subscription is under the Tenant Root Management Group;
- the policy assignments do not exclude required subscriptions through
  `notScopes`, exemptions, or assignment selectors;
- the deploying identity can create policy definitions and assignments at the
  Tenant Root Management Group; and
- Azure Resource Graph is run with all expected subscriptions selected and the
  operator has sufficient read access.

Compare the subscriptions returned by
`databricks-workspaces-by-subscription.kql` with the expected tenant inventory.
This provides evidence that Databricks-containing subscriptions are visible and
covered by the management-group policy assignments.

Before broad assignment, confirm the standard strings returned in your tenant
with:

```powershell
az databricks workspace show --ids "<workspace-resource-id>" `
  --query "enhancedSecurityCompliance.complianceSecurityProfile" `
  --output json
```

Assign both policies at the Tenant Root Management Group initially with
enforcement mode `DoNotEnforce`, validate representative workspaces, and then
retain the `Audit` effect for reporting.
