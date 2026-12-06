# PureStorage.Block @ 2026-11-01-preview

## Resource PureStorage.Block/reservations@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **location**: string (Required): The geo-location where the resource lives
* **name**: string {minLength: 1, maxLength: 127, pattern: "^[a-zA-Z0-9\-_]{1,127}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [ReservationProperties](#reservationproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **tags**: [TrackedResourceTags](#trackedresourcetags): Resource tags.
* **type**: 'PureStorage.Block/reservations' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **identity**: [ManagedServiceIdentity](#managedserviceidentity): The managed service identities assigned to this resource.
* **location**: string (Required): The geo-location where the resource lives
* **name**: string {minLength: 1, maxLength: 127, pattern: "^[a-zA-Z0-9\-_]{1,127}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [StoragePoolProperties](#storagepoolproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **tags**: [TrackedResourceTags](#trackedresourcetags): Resource tags.
* **type**: 'PureStorage.Block/storagePools' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/avsStorageContainers@2026-11-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-zA-Z][a-zA-Z0-9\-]{0,62}[a-zA-Z0-9]$"} (Required, DeployTimeConstant): The resource name
* **properties**: [AvsStorageContainerProperties](#avsstoragecontainerproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/avsStorageContainers' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/avsStorageContainers/volumes@2026-11-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-fA-F0-9\-]{1,64}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [VolumeProperties](#volumeproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/avsStorageContainers/volumes' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/avsVms@2026-11-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-fA-F0-9\-]{1,64}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [AvsVmProperties](#avsvmproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/avsVms' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/avsVms/avsVmVolumes@2026-11-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {pattern: "^[a-fA-F0-9\-]{1,64}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [VolumeProperties](#volumeproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/avsVms/avsVmVolumes' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/recoverableVolumeGroups@2026-11-01-preview (ReadOnly)
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {minLength: 2, maxLength: 64, pattern: "^[A-Za-z][A-Za-z0-9-]{0,62}[A-Za-z0-9]$"} (Required, DeployTimeConstant): The resource name
* **properties**: [RecoverableVolumeGroupProperties](#recoverablevolumegroupproperties) (ReadOnly): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/recoverableVolumeGroups' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/telemetryTargets@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {minLength: 1, maxLength: 127, pattern: "^[a-zA-Z0-9\-_]{1,127}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [TelemetryTargetProperties](#telemetrytargetproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/telemetryTargets' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/volumeGroups@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **location**: string (Required): The geo-location where the resource lives
* **name**: string {minLength: 2, maxLength: 40, pattern: "^[A-Za-z][A-Za-z0-9-]{0,38}[A-Za-z0-9]$"} (Required, DeployTimeConstant): The resource name
* **properties**: [VolumeGroupProperties](#volumegroupproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **tags**: [TrackedResourceTags](#trackedresourcetags): Resource tags.
* **type**: 'PureStorage.Block/storagePools/volumeGroups' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/volumeGroups/snapshots@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {minLength: 1, maxLength: 64, pattern: "^[A-Za-z0-9]([A-Za-z0-9-]{0,62}[A-Za-z0-9])?$"} (Required, DeployTimeConstant): The resource name
* **properties**: [VolumeGroupSnapshotProperties](#volumegroupsnapshotproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/volumeGroups/snapshots' (ReadOnly, DeployTimeConstant): The resource type

## Resource PureStorage.Block/storagePools/volumeGroups/volumes@2026-11-01-preview
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-11-01-preview' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **name**: string {minLength: 2, pattern: "^[A-Za-z][A-Za-z0-9-]*[A-Za-z0-9]$"} (Required, DeployTimeConstant): The resource name
* **properties**: [AzureVolumeProperties](#azurevolumeproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: 'PureStorage.Block/storagePools/volumeGroups/volumes' (ReadOnly, DeployTimeConstant): The resource type

## Function listConnectionParameters (PureStorage.Block/storagePools/volumeGroups@2026-11-01-preview)
* **Resource**: PureStorage.Block/storagePools/volumeGroups
* **ApiVersion**: 2026-11-01-preview
* **Output**: [ConnectionParametersResponse](#connectionparametersresponse)

## Function listPlatformConsoleActivationCode (PureStorage.Block/storagePools@2026-11-01-preview)
* **Resource**: PureStorage.Block/storagePools
* **ApiVersion**: 2026-11-01-preview
* **Output**: [PlatformConsoleActivationCode](#platformconsoleactivationcode)

## Function listSnapshots (PureStorage.Block/storagePools/volumeGroups@2026-11-01-preview)
* **Resource**: PureStorage.Block/storagePools/volumeGroups
* **ApiVersion**: 2026-11-01-preview
* **Input**: [VolumeGroupSnapshotListRequest](#volumegroupsnapshotlistrequest)
* **Output**: [VolumeGroupSnapshotPostListResult](#volumegroupsnapshotpostlistresult)

## AvsDiskDetails
### Properties
* **avsStorageContainerResourceId**: string (Required): Azure resource ID of the AVS storage container containing this disk/volume
* **avsVmInternalId**: string (Required): VMware ID assigned to the disk/volume
* **avsVmName**: string (Required): Name of the AVS VM connected to this disk/volume
* **avsVmResourceId**: string (Required): Azure resource ID of the AVS VM connected to this disk/volume
* **diskId**: string (Required): VMware ID of the disk/volume
* **diskName**: string (Required): VMware name of the disk/volume
* **folder**: string (Required): Name of the top-level folder in the datastore that contains the disk/volume

## AvsStorageContainerProperties
### Properties
* **datastore**: string {pattern: "(^[a-zA-Z][a-zA-Z0-9\-]{0,62}[a-zA-Z0-9])?$"} (ReadOnly): VMware datastore associated with this storage container (if any)
* **mounted**: bool (ReadOnly): Whether the datastore is mounted in VMware or not
* **provisionedLimit**: int: Maximum amount of bytes that can be provisioned in this storage container; it must be a multiple of 512; each time a volume is provisioned in this container, its provisionedSize will be counted against the provisionLimit and the provisioning will fail if it goes over (minimum: 1048576 (1MiB), maximum: 4503599627370496 (4PiB)); by default it is unrestricted
* **resourceName**: string {pattern: "^[a-zA-Z][a-zA-Z0-9\-]{0,62}[a-zA-Z0-9]$"} (Required, ReadOnly): Name of the storage container
* **space**: [Space](#space) (ReadOnly): Storage space usage

## AvsVmDetails
### Properties
* **avsVmInternalId**: string (Required): Pure Storage's internal ID for this AVS VM
* **vmId**: string (Required): ID of the AVS VM using this set of volumes
* **vmName**: string (Required): Name of the VMware VM using this set of volumes
* **vmType**: 'vvol' | string (Required): Type of the VMware VM using this set of volumes

## AvsVmProperties
### Properties
* **avs**: [AvsVmDetails](#avsvmdetails) (ReadOnly): AVS VM details
* **createdTimestamp**: string (ReadOnly): Date at which the AVS VM was created, as an RFC 3339 timestamp
* **displayName**: string (ReadOnly): Human-readable name of the AVS VM
* **provisioningState**: 'Canceled' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource.
* **softDeletion**: [SoftDeletion](#softdeletion): AVS VM's soft-deletion state
* **space**: [Space](#space) (ReadOnly): Contains properties related to used Flash space
* **storagePoolInternalId**: string (ReadOnly): Pure Storage's internal ID for the storage pool
* **storagePoolResourceId**: string (ReadOnly): Azure resource ID of the storage pool
* **volumeContainerType**: 'avs' | string (ReadOnly): Specify which control plane handles the lifecycle of the volume container

## AzureVmwareService
### Properties
* **avsEnabled**: bool (Required): If true, an AVS SDDC is successfully connected to the storage pool
* **sddcResourceId**: string: Azure resource ID of the AVS SDDC the storage pool is connected to

## AzureVolumeProperties
### Properties
* **createdAt**: string (ReadOnly): Volume creation date, as an RFC 3339 timestamp
* **provisionedSize**: int {minValue: 1048576}: Currently provisioned size of the volume, in bytes
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **serialNumber**: string (ReadOnly): Serial number of the volume
* **softDeletion**: [DestroyedStateProperties](#destroyedstateproperties) (ReadOnly): Soft-deletion state of the volume
* **sourceRecoverableVolumeResourceId**: string (WriteOnly): Azure resource ID of the soft-deleted volume to recover within the same volume group
* **sourceSerialNumber**: string (WriteOnly): Serial number of the source volume to import
* **sourceType**: 'none' | 'recoverableVolume' | 'serialNumber' | 'snapshot' | 'volume' | string (WriteOnly): Indicates the source type for volume creation
* **sourceVolumeGroupResourceId**: string (WriteOnly): Azure Resource ID of the source volume group to clone from.
* **sourceVolumeResourceId**: string (WriteOnly): Azure resource ID of the source volume for cloning
* **sourceVolumeSnapshot**: [VolumeSnapshotSource](#volumesnapshotsource) (WriteOnly): Source volume group snapshot and volume snapshot name to restore from
* **space**: [Space](#space) (ReadOnly): Storage space usage for the volume

## ConnectionParametersResponse
### Properties
* **iscsi**: [IscsiConnectionParameters](#iscsiconnectionparameters) (Required): ISCSI connection parameters

## DestroyedStateProperties
### Properties
* **destroyed**: bool (Required, ReadOnly): If false, the resource is active; if true, the resource has been destroyed
* **destroyedAt**: string (ReadOnly): Date and time at which the resource was destroyed, as an RFC 3339 timestamp
* **eradicationTimestamp**: string (ReadOnly): Date at which the resource will be eradicated and impossible to recover, as an RFC 3339 timestamp
* **previousName**: string (ReadOnly): Name of the resource before it was destroyed

## IscsiConnectionParameters
### Properties
* **endpoints**: [IscsiEndpoint](#iscsiendpoint)[] (Required): List of ISCSI endpoints for connection

## IscsiEndpoint
### Properties
* **ip**: string (Required): IP address of the endpoint
* **iqn**: string (Required): IQN (iSCSI Qualified Name) of the endpoint
* **port**: int (Required): Port number of the endpoint

## LiftrBaseAddress
### Properties
* **addressLine1**: string (Required): Address line 1
* **addressLine2**: string: Address line 2
* **city**: string (Required): Name of the city
* **country**: string (Required): Name of the country
* **postalCode**: string (Required): Postal code
* **state**: string (Required): State (if any)

## LiftrBaseCompanyDetails
### Properties
* **address**: [LiftrBaseAddress](#liftrbaseaddress): Company address
* **companyName**: string (Required): Company name

## LiftrBaseMarketplaceDetails
### Properties
* **offerDetails**: [LiftrBaseOfferDetails](#liftrbaseofferdetails): Offer details of the marketplace subscription
* **saaSResourceId**: string (WriteOnly): ARM ID of the Marketplace SaaS resource. Only used in Create operations.
* **subscriptionId**: string (ReadOnly): Marketplace subscription ID
* **subscriptionStatus**: 'PendingFulfillmentStart' | 'Subscribed' | 'Suspended' | 'Unsubscribed' | string: Marketplace subscription status

## LiftrBaseOfferDetails
### Properties
* **offerId**: string (Required): Offer ID for the marketplace offer
* **planId**: string (Required): Plan ID for the marketplace offer
* **planName**: string: Plan Name for the marketplace offer
* **publisherId**: string (Required): Publisher ID for the marketplace offer
* **termId**: string: Term ID for the marketplace offer
* **termUnit**: string: Term Unit for the marketplace offer

## ManagedServiceIdentity
### Properties
* **principalId**: string {minLength: 36, maxLength: 36, pattern: "^[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}$"} (ReadOnly): The service principal ID of the system assigned identity. This property will only be provided for a system assigned identity.
* **tenantId**: string {minLength: 36, maxLength: 36, pattern: "^[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}$"} (ReadOnly): The tenant ID of the system assigned identity. This property will only be provided for a system assigned identity.
* **type**: 'None' | 'SystemAssigned' | 'SystemAssigned,UserAssigned' | 'UserAssigned' | string (Required): Type of managed service identity (where both SystemAssigned and UserAssigned types are allowed).
* **userAssignedIdentities**: [UserAssignedIdentities](#userassignedidentities): The set of user assigned identities associated with the resource. The userAssignedIdentities dictionary keys will be ARM resource ids in the form: '/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{identityName}. The dictionary values can be empty objects ({}) in requests.

## PerformanceParameters
### Properties
* **bandwidthLimitMbPerSec**: int: Bandwidth limit in MB per second
* **iopsLimit**: int: IOPS limit

## PlatformConsoleAccessSettings
### Properties
* **enabled**: bool (Required): Whether this console interface access is enabled

## PlatformConsoleActivationCode
### Properties
* **activationCode**: string {sensitive} (Required): One-time activation code for platform console access
* **expiresAt**: string (Required): Expiry time of the activation code in RFC3339 format
* **username**: string (Required): Username to use when activating the console session

## PlatformConsoleSettings
### Properties
* **api**: [PlatformConsoleAccessSettings](#platformconsoleaccesssettings): API access settings
* **cli**: [PlatformConsoleAccessSettings](#platformconsoleaccesssettings): CLI access settings
* **defaultUsername**: string (ReadOnly): Default username for console access (system-populated)
* **enabled**: bool: Whether platform console access is enabled for the storage pool or not.When enabled is false, all console access is disabled regardless of individual interface settings.
* **gui**: [PlatformConsoleAccessSettings](#platformconsoleaccesssettings): GUI access settings
* **subnets**: [PlatformConsoleSubnet](#platformconsolesubnet)[]: Subnets configured for platform console access

## PlatformConsoleSubnet
### Properties
* **id**: string (Required): Azure resource ID of the subnet
* **managementIpAddress**: string (ReadOnly): Management IP address assigned to the subnet (system-populated)
* **serviceBackendIps**: string[] (ReadOnly): Service backend IP addresses assigned to the subnet (system-populated)

## ProtectionParameters
### Properties
* **frequency**: string: Snapshot frequency in ISO 8601 duration format
* **retention**: string: Retention period for snapshots in ISO 8601 duration format

## RecoverableVolumeGroupProperties
### Properties
* **createdAt**: string (ReadOnly): Date and time at which the volume group was created, as an RFC 3339 timestamp
* **performanceParameters**: [PerformanceParameters](#performanceparameters) (ReadOnly): Performance parameters of the volume group
* **protectionParameters**: [ProtectionParameters](#protectionparameters) (ReadOnly): Protection parameters of the volume group
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **softDeletion**: [DestroyedStateProperties](#destroyedstateproperties) (ReadOnly): Soft-deletion state of the recoverable volume group
* **space**: [Space](#space) (ReadOnly): Storage space usage of the volume group

## ReservationProperties
### Properties
* **marketplace**: [LiftrBaseMarketplaceDetails](#liftrbasemarketplacedetails) (Required): Marketplace details
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **reservationInternalId**: string (ReadOnly): Pure Storage's internal ID for the reservation
* **user**: [UserDetails](#userdetails): User details

## SoftDeletion
### Properties
* **destroyed**: bool (Required): If false, the resource is active; if true, the resource has been destroyed; resources can be soft-deleted by setting destroyed to true, and recovered by setting it to false
* **eradicationTimestamp**: string (ReadOnly): Date at which the resource will be eradicated and impossible to recover, as an RFC 3339 timestamp; invalid if destroyed is false;

## Space
### Properties
* **shared**: int (Required): Space occupied by duplicated data, meaning data shared with other volumes and snapshots as a result of data deduplication, in bytes
* **snapshots**: int (Required): Space occupied by data unique to one or more snapshots, in bytes
* **totalUsed**: int (Required): Total space occupied by customer data (i.e., being billed for), in bytes
* **unique**: int (Required): Unique space occupied by customer data, in bytes; for a volume, this is the amount of storage that would be freed by deleting the volume, since snapshot and shared data would be kept

## StoragePoolEncryption
### Properties
* **encryptionType**: 'CustomerManaged' | 'MicrosoftManaged' | string (Required): The type of key management used to encrypt the storage pool. In PATCH requests for a pool already using CustomerManaged encryption, omit this property to retain the existing encryption type when updating keyUrl. Changing CustomerManaged to MicrosoftManaged is not supported.
* **keyUrl**: string: Versioned Azure Key Vault key URL. Required when creating a storage pool with CustomerManaged encryption. In PATCH requests for a pool already using CustomerManaged encryption, omit this property to retain the existing key. A keyUrl-only PATCH updates the key without changing the encryption type or managed identity.

## StoragePoolProperties
### Properties
* **availabilityZone**: string (Required): Azure Availability Zone the Pool is located in
* **avs**: [AzureVmwareService](#azurevmwareservice) (ReadOnly): AVS connection state summary
* **dataRetentionPeriod**: int (ReadOnly): How long a destroyed object is kept before being eradicated, in seconds
* **encryption**: [StoragePoolEncryption](#storagepoolencryption): Encryption settings for the storage pool. On creation (PUT), omit this property to use MicrosoftManaged keys. Creating a pool with CustomerManaged encryption requires keyUrl and exactly one user-assigned managed identity on the storage pool with permission to access the key. PUT requests targeting an existing storage pool are rejected; use PATCH to update it. In PATCH requests, omitting encryption or identity preserves its existing configuration. For a pool already using CustomerManaged encryption, keyUrl and the managed identity can be updated separately or together. Requests to change CustomerManaged encryption to MicrosoftManaged or remove the managed identity while CustomerManaged encryption is configured are rejected.
* **platformConsoleSettings**: [PlatformConsoleSettings](#platformconsolesettings): Platform console access settings for the storage pool
* **provisionedBandwidthMbPerSec**: int (Required): Total bandwidth provisioned for the pool, in MB/s
* **provisionedIops**: int (ReadOnly): Total I/O operations per second (IOPS) provisioned for the pool
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **reservationResourceId**: string (Required): Azure resource ID of the Pure Storage Cloud service (reservation resource) this storage pool belongs to
* **storagePoolInternalId**: string (ReadOnly): Pure Storage's internal ID of the storage pool
* **vnetInjection**: [VnetInjection](#vnetinjection) (Required): Network properties of the storage pool

## SystemData
### Properties
* **createdAt**: string: The timestamp of resource creation (UTC).
* **createdBy**: string: The identity that created the resource.
* **createdByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that created the resource.
* **lastModifiedAt**: string: The timestamp of resource last modification (UTC)
* **lastModifiedBy**: string: The identity that last modified the resource.
* **lastModifiedByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that last modified the resource.

## TelemetryTargetProperties
### Properties
* **logIngestionUrl**: string {pattern: "^https://"} (Required): The client-provided HTTPS endpoint to which the storage pool exports logs.
* **metricIngestionUrl**: string {pattern: "^https://"} (Required): The client-provided HTTPS endpoint to which the storage pool exports metrics.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): The state of the latest provisioning operation on the telemetry target.
* **status**: 'Healthy' | 'Inactive' | 'Unhealthy' | string (ReadOnly): The service-reported health of telemetry export, when available. This is separate from provisioning state.
* **targetType**: 'ApplicationInsights' | string (Required): The destination technology used to receive telemetry from the storage pool.
* **telemetryTargetResourceId**: string (Required): The Azure resource ID of the destination. For ApplicationInsights, this must identify a Microsoft.Insights/components resource.

## TrackedResourceTags
### Properties
### Additional Properties
* **Additional Properties Type**: string

## TrackedResourceTags
### Properties
### Additional Properties
* **Additional Properties Type**: string

## TrackedResourceTags
### Properties
### Additional Properties
* **Additional Properties Type**: string

## UserAssignedIdentities
### Properties
### Additional Properties
* **Additional Properties Type**: [UserAssignedIdentity](#userassignedidentity)

## UserAssignedIdentity
### Properties
* **clientId**: string {minLength: 36, maxLength: 36, pattern: "^[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}$"} (ReadOnly): The client ID of the assigned identity.
* **principalId**: string {minLength: 36, maxLength: 36, pattern: "^[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}$"} (ReadOnly): The principal ID of the assigned identity.

## UserDetails
### Properties
* **companyDetails**: [LiftrBaseCompanyDetails](#liftrbasecompanydetails): Company details
* **emailAddress**: string {pattern: "^[A-Za-z0-9._%+-]+@(?:[A-Za-z0-9-]+\.)+[A-Za-z]{2,}$"} (Required): Email address
* **firstName**: string (Required): First name
* **lastName**: string (Required): Last name
* **phoneNumber**: string: Phone number
* **upn**: string: Principal name

## VnetInjection
### Properties
* **subnetId**: string (Required): Azure resource ID of the Virtual Network subnet where the storage pool will be connected
* **vnetId**: string (Required): Azure resource ID of the Virtual Network in which the subnet is located

## VolumeGroupProperties
### Properties
* **performanceParameters**: [PerformanceParameters](#performanceparameters): Performance parameters for the volume group
* **protectionParameters**: [ProtectionParameters](#protectionparameters): Protection parameters for the volume group
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **sourceRecoverableVolumeGroupResourceId**: string (WriteOnly): Azure resource ID of the soft-deleted volume group to recover
* **sourceSnapshotResourceId**: string (WriteOnly): Azure resource ID of the volume group snapshot to restore from
* **sourceType**: 'none' | 'recoverableVolumeGroup' | 'snapshot' | 'volumeGroup' | string (WriteOnly): Indicates the source type for volume group creation
* **sourceVolumeGroupResourceId**: string (WriteOnly): Azure resource ID of the source volume group for cloning
* **storagePoolInternalId**: string (ReadOnly): Pure Storage's internal ID of the storage pool
* **volumeGroupInternalId**: string (ReadOnly): Pure Storage's internal ID of the volume group

## VolumeGroupSnapshot
### Properties
* **id**: string (ReadOnly): Fully qualified resource ID for the resource. E.g. "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/{resourceProviderNamespace}/{resourceType}/{resourceName}"
* **name**: string (ReadOnly): The name of the resource
* **properties**: [VolumeGroupSnapshotProperties](#volumegroupsnapshotproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **type**: string (ReadOnly): The type of the resource. E.g. "Microsoft.Compute/virtualMachines" or "Microsoft.Storage/storageAccounts"

## VolumeGroupSnapshotListRequest
### Properties
* **filter**: string: OData filter expression (e.g. filter=substringof('sna', name) and space/unique gt 1000)
* **orderby**: string: OData order-by expression (e.g. orderby=name asc)
* **skip**: int: Number of results to skip (page offset)
* **top**: int: Maximum number of results to return per page

## VolumeGroupSnapshotPostListResult
### Properties
* **count**: int: Number of snapshots in this response page
* **totalCount**: int: Total number of snapshots
* **value**: [VolumeGroupSnapshot](#volumegroupsnapshot)[] (Required): Array of volume group snapshots

## VolumeGroupSnapshotProperties
### Properties
* **createdAt**: string (ReadOnly): Date and time at which the snapshot was created, as an RFC 3339 timestamp
* **createdByPolicy**: bool (ReadOnly): Whether the snapshot was created by a protection policy
* **provisioningState**: 'Accepted' | 'Canceled' | 'Deleting' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **softDeletion**: [DestroyedStateProperties](#destroyedstateproperties) (ReadOnly): Soft-deletion state of the snapshot
* **sourceSnapshotResourceId**: string (WriteOnly): Azure resource ID of the source snapshot to recover from; omit for a new manual snapshot
* **space**: [Space](#space) (ReadOnly): Storage space usage of the snapshot
* **volumeSnapshots**: [VolumeSnapshotInfo](#volumesnapshotinfo)[] (ReadOnly): List of individual volume snapshots included in this volume group snapshot; populated on single-get, empty or omitted on list for performance

## VolumeProperties
### Properties
* **avs**: [AvsDiskDetails](#avsdiskdetails) (ReadOnly): AVS-specific volume information
* **createdTimestamp**: string (ReadOnly): Volume creation date, as an RFC 3339 timestamp
* **displayName**: string (ReadOnly): Human-readable name of the volume
* **provisionedSize**: int (ReadOnly): Currently provisioned size of the volume, in bytes
* **provisioningState**: 'Canceled' | 'Failed' | 'Succeeded' | string (ReadOnly): Provisioning state of the resource
* **softDeletion**: [SoftDeletion](#softdeletion) (Required): Volume's soft-deletion state
* **space**: [Space](#space) (ReadOnly): Storage space usage
* **storagePoolInternalId**: string (ReadOnly): Pure Storage's internal ID for the storage pool containing the volume
* **storagePoolResourceId**: string (ReadOnly): Azure Resource ID of the storage pool containing this volume
* **volumeInternalId**: string (ReadOnly): Pure Storage's internal ID for the volume
* **volumeType**: 'avs' | string (ReadOnly): Specify which control plane handles the lifecycle of the volume

## VolumeSnapshotInfo
### Properties
* **name**: string (Required, ReadOnly): Name of the volume snapshot
* **provisionedSize**: int (ReadOnly): Provisioned size of the volume, in bytes
* **serialNumber**: string (ReadOnly): Serial number of the volume
* **space**: [Space](#space) (ReadOnly): Storage space usage of the volume snapshot

## VolumeSnapshotSource
### Properties
* **volumeGroupSnapshotResourceId**: string (Required, WriteOnly): Azure resource ID of the volume group snapshot containing the desired volume snapshot
* **volumeSnapshotName**: string (Required, WriteOnly): Name of the volume snapshot within the volume group snapshot

