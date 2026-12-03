# ARM and Bicep deployments

## Read a template

| Concept | ARM JSON | Bicep |
|---|---|---|
| Input | `parameters` | `param` |
| Reusable expression | `variables` | `var` |
| Deployed resource | `resources` | `resource` |
| Result | `outputs` | `output` |
| Reuse | Linked/nested templates | Modules |
| Dependency | `dependsOn`, supported references | Usually inferred from symbolic references |

Resource type and API version define the available schema. A resource name is not its full resource ID. Resolve the deployment scope before interpreting resource IDs or location expressions.

## Worked Bicep example

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location

@allowed([
  'Standard_LRS'
  'Standard_ZRS'
])
param storageSku string = 'Standard_LRS'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${uniqueString(resourceGroup().id)}'
  location: location
  sku: {
    name: storageSku
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}

output storageId string = storage.id
```

- `@allowed` validates the parameter; it does not ensure regional SKU availability.
- `uniqueString` is deterministic for the same input; it is not a new random value each deployment.
- `storage.id` refers to the declared resource and creates a dependency when used by a resource that needs it.
- For an existing resource, use `existing` to reference it rather than redeploy its configuration.
- Secure parameters prevent ordinary parameter logging; do not expose secrets through outputs.

[Reference: Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)

## Deploy and inspect

```bash
# Substitute a lab resource group and save the example as main.bicep first.
az deployment group validate -g <resource-group> -f main.bicep
az deployment group what-if -g <resource-group> -f main.bicep
az deployment group create -g <resource-group> -f main.bicep \
  --parameters storageSku=Standard_LRS
az deployment operation group list -g <resource-group> -n <deployment-name>
```

| Failure | Investigate |
|---|---|
| Authorization failed | Deployment identity permissions at each target scope |
| Request disallowed by policy | Policy assignment and evaluated resource properties |
| SKU/capacity unavailable | Region, quota, SKU, and zone constraints |
| Invalid template | API schema, expressions, parameters, and dependencies |
| Name unavailable | Global uniqueness and naming rules for that resource type |

Incremental deployments retain unrelated resources, but redeploy the complete supplied resource configuration. Omitted properties may revert to defaults. Complete mode can delete resources absent from the template at the target scope; evaluate deletions carefully and know that deployment stacks offer managed resource lifecycle controls.

What-if is a preview, not a reservation of capacity or a guarantee of application health. Microsoft recommends deployment stacks for managed deletions and is gradually deprecating complete mode.

[Reference: deployment modes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-modes)

## Export and convert

```bash
az group export --name <resource-group> > exported-template.json
az bicep decompile --file exported-template.json
az bicep build --file main.bicep
```

Exported templates can contain environment-specific values and may omit unsupported resource details. Decompilation is a starting point: resolve warnings, replace hardcoded values with parameters, and inspect dependencies. Build compiles Bicep to ARM JSON; it does not deploy resources.

[Reference: decompilation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/decompile)

## Practice

- Change the storage SKU parameter and explain which resources change.
- Add a blob service/container declaration using a symbolic parent reference.
- Explain why changing a location property is not a generic region migration.
- Trace a failed deployment to its failed resource operation rather than reading only the top-level error.
