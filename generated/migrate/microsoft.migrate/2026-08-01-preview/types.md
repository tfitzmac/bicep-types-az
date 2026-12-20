# Microsoft.Migrate @ 2026-08-01-preview

## Resource Microsoft.Migrate/migrateProjects/migrationEntities@2026-08-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[^<>&:\?/#]{1,260}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [MigrationEntityProperties](#migrationentityproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/migrationEntities' (ReadOnly, DeployTimeConstant): The resource type

## Resource Microsoft.Migrate/migrateProjects/migrationEntityGroups@2026-08-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[^<>&:\?/#]{1,260}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [MigrationEntityGroupProperties](#migrationentitygroupproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/migrationEntityGroups' (ReadOnly, DeployTimeConstant): The resource type

## Resource Microsoft.Migrate/migrateProjects/runbooks@2026-08-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-zA-Z0-9](?:[a-zA-Z0-9._-]{0,258}[a-zA-Z0-9])?$"} (Required, DeployTimeConstant): The resource name
* **properties**: [RunbookProperties](#runbookproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/runbooks' (ReadOnly, DeployTimeConstant): The resource type

## Resource Microsoft.Migrate/migrateProjects/runbooks/executions@2026-08-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-zA-Z0-9](?:[a-zA-Z0-9._-]{0,258}[a-zA-Z0-9])?$"} (Required, DeployTimeConstant): The resource name
* **properties**: [RunbookExecutionProperties](#runbookexecutionproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/runbooks/executions' (ReadOnly, DeployTimeConstant): The resource type

## Resource Microsoft.Migrate/migrateProjects/tasks@2026-08-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[^<>&:\?/#]{1,260}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [TaskProperties](#taskproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/tasks' (ReadOnly, DeployTimeConstant): The resource type

## Resource Microsoft.Migrate/migrateProjects/waves@2026-08-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-08-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **eTag**: string (ReadOnly): If eTag is provided in the response body, it may also be provided as a header per the normal etag convention.  Entity tags are used for comparing two or more entities from the same requested resource. HTTP/1.1 uses entity tags in the etag (section 14.19), If-Match (section 14.24), If-None-Match (section 14.26), and If-Range (section 14.27) header fields.
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[^<>&:\?/#]{1,260}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [WaveProperties](#waveproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'Microsoft.Migrate/migrateProjects/waves' (ReadOnly, DeployTimeConstant): The resource type

## Arg
### Properties
* **query**: string (Required): The query to create workloads within the wave.

## MigrationEntityGroupProperties
### Properties
* **applicationDisplayName**: string (Required): Display Name of the Workload.
* **applicationId**: string (Required): Application id
* **associatedAssessmentId**: string: Associated Assessment Id
* **associatedWaveIds**: string[]: associated Wave Id
* **executionStartDate**: string (ReadOnly): Execution Start Date
* **executionStatus**: string (ReadOnly): Migration Entity Group Status
* **migrationPath**: string: Migration path
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.

## MigrationEntityProperties
### Properties
* **assessedEntityArmId**: string: Assessed Entity Azure resource Id
* **associatedAssessmentId**: string: Associated Assessment Id
* **associatedInventoryResourceId**: string (Required): inventory resource id
* **associatedMigrationEntityGroupIds**: string[]: associated Migration Entity Group Id
* **associatedWaveId**: string: associated Wave Id
* **executionReadiness**: string (ReadOnly): Execution Readiness of Migration Entity.
* **executionStage**: string: Execution Stage of Migration Entity.
* **executionStartDate**: string (ReadOnly): Execution start date for Migration Entity.
* **executionStatus**: string: Execution Status of Migration Entity.
* **inventoryDisplayName**: string (Required): Display Name of the Workload.
* **migrationPath**: string: Migration path
* **migrationSpecificProperties**: [MigrationSpecificPropertiesBase](#migrationspecificpropertiesbase): Migration specific properties for the entity.
* **migrationStrategy**: 'None' | 'Rearchitect' | 'Rebuild' | 'Refactor' | 'Rehost' | 'Replace' | 'Replatform' | 'Retain' | 'Retire' | string (ReadOnly): Strategy of Migration Entity.
* **migrationTool**: string: Migration Tool of the Migration Entity.
* **partnerResourceArmId**: string: ARM Resource Identifier for the partner resource.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.
* **target**: string: Target of the Migration Entity.
* **targetAzureResourceArmId**: string: target Azure Resource ARM Id.
* **toolReportedMigrationStatus**: string: Migration status reported by the migration tool.

## MigrationSpecificPropertiesBase
* **Discriminator**: instanceType

### Base Properties

### ServerMigrationSpecificProperties
#### Properties
* **currentJobId**: string: A type definition that refers the id to an Azure Resource Manager resource.
* **drApplianceInventoryId**: string: A type definition that refers the id to an Azure Resource Manager resource.
* **instanceType**: 'ServerMigration' (Required): Discriminator for migration specific properties.


## RunbookExecutionProperties
### Properties
* **endTime**: string (ReadOnly): End time of runbook execution.
* **executionArtifactId**: string (ReadOnly): Azure resource ID of the execution artifact for this runbook execution. The resource type is intentionally unconstrained to support additional artifact resource types.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.
* **runbookArtifactVersionId**: string (ReadOnly): Runbook artifact version identifier used for this execution.
* **startTime**: string (ReadOnly): Start time of runbook execution.
* **status**: string: Current runbook execution status.

## RunbookProperties
### Properties
* **artifactId**: string (ReadOnly): Azure resource ID of the artifact associated with this runbook. The resource type is intentionally unconstrained to support additional artifact resource types.
* **description**: string {maxLength: 256}: Runbook description.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.
* **scope**: [RunbookScopeProperties](#runbookscopeproperties) (Required): Runbook scope definition.
* **state**: string (ReadOnly): Current runbook state.

## RunbookScopeProperties
* **Discriminator**: scopeType

### Base Properties

### RunbookScopeWaveProperties
#### Properties
* **scopeType**: 'Wave' (Required): Scope type for this runbook.
* **waveId**: string (Required): Wave ARM identifier for wave-scoped runbooks.


## SystemData
### Properties
* **createdAt**: string: The timestamp of resource creation (UTC).
* **createdBy**: string: The identity that created the resource.
* **createdByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that created the resource.
* **lastModifiedAt**: string: The timestamp of resource last modification (UTC)
* **lastModifiedBy**: string: The identity that last modified the resource.
* **lastModifiedByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that last modified the resource.

## TaskProperties
### Properties
* **completionDate**: string (ReadOnly): Task completion Date
* **description**: string: Task Description
* **displayName**: string (Required): Task Dislay Name
* **isEditable**: bool (Required, ReadOnly): Indicates whether the task is editable.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.
* **scope**: 'MigrationEntity' | 'MigrationEntityGroup' | 'Wave' | string (Required): Task Scope
* **scopeId**: string (Required): associated Wave Id
* **stage**: string: Task Stage
* **status**: string (Required): Task Status
* **taskType**: 'SystemDefined' | 'UserDefined' | string (Required, ReadOnly): Task Type

## WaveProperties
### Properties
* **actualStartDate**: string (ReadOnly): Actual start date of the wave.
* **arg**: [Arg](#arg) (Required): ARG query and other details to create workloads within a wave
* **description**: string: Description of the wave.
* **displayName**: string (Required): Display Name of the wave.
* **plannedCompletionDate**: string: Planned completion date of the wave.
* **plannedStartDate**: string (Required): Planned start date of the wave.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Provisioning' | 'Succeeded' | 'Updating' | string (ReadOnly): The status of the last operation.
* **stage**: string (ReadOnly): The current stage of the wave.
* **status**: string (ReadOnly): The status of the wave.

