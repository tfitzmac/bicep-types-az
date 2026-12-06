# Microsoft.ProfessionalService @ 2026-05-01

## Resource Microsoft.ProfessionalService/resources@2026-05-01
* **Valid Scope(s)**: ResourceGroup
### Properties
* **apiVersion**: '2026-05-01' (ReadOnly, DeployTimeConstant): The resource api version
* **id**: string (ReadOnly, DeployTimeConstant): The resource id
* **location**: string (Required): The geo-location where the resource lives
* **name**: string {pattern: "^[a-zA-Z0-9-]{3,24}$"} (Required, DeployTimeConstant): The resource name
* **properties**: [ProfessionalServiceResourceProperties](#professionalserviceresourceproperties): The resource-specific properties for this resource.
* **systemData**: [SystemData](#systemdata) (ReadOnly): Azure Resource Manager metadata containing createdBy and modifiedBy information.
* **tags**: [TrackedResourceTags](#trackedresourcetags): Resource tags.
* **type**: 'Microsoft.ProfessionalService/resources' (ReadOnly, DeployTimeConstant): The resource type

## ProfessionalServiceResourceProperties
### Properties
* **assetId**: string (ReadOnly): The Professional Service asset identifier. Server-assigned unique identifier for the marketplace subscription.
* **autoRenew**: bool: Whether the Professional Service subscription will auto-renew upon term end.
* **billingPeriod**: string (ReadOnly): The billing period (ISO 8601 duration). Server-resolved from ProductCode.
* **description**: string: Optional description. Used as subscription display name by Teams, Admin Center, and other consumers.
* **futureStartDate**: string (ReadOnly): The future start date of the subscription commitment, when available. Server-calculated.
* **isFreeTrial**: bool (ReadOnly): Whether the current term is a free trial term. Server-determined.
* **offerName**: string (ReadOnly): The offer name. Server-resolved from ProductCode.
* **planName**: string (ReadOnly): The plan name. Server-resolved from ProductCode.
* **privateOfferId**: string: The private offer identifier.
* **productCode**: string (Required): The product code. Primary purchase identifier for GA — used to resolve term details server-side.
* **provisioningState**: 'Accepted' | 'Canceled' | 'Failed' | 'InProgress' | 'NotStarted' | 'Succeeded' | string (ReadOnly): The status of the last provisioning operation performed on the resource.
* **publisherName**: string (ReadOnly): The publisher name. Server-resolved from ProductCode.
* **purchaserEmail**: string {sensitive} (ReadOnly): The purchaser email. Server-derived from authenticated identity. Read-only.

Customer data (PII): NEVER returned in `List` (`listByResourceGroup`,
`listByAzureSubscription`), `PUT`, `PATCH`, or default point `GET` responses, so
Azure Resource Graph and control-plane caches never receive or store PII. Returned
exclusively on single-resource point `GET` when the caller explicitly passes
`$expandCustomerData=true` (per `ARG002`). Present as an optional property on the
shared resource model because `RPC-Get-V1-10` requires collection `GET` `value[]`
to use the same resource schema as point `GET`. Callers requesting customer data
must have appropriate authorization and handle the value per GDPR requirements.

`@secret` is applied so SDK generators emit `format: password`, ensuring the value
is redacted in logs, CLI output, and diagnostic traces.
* **quantity**: int: The seat count.
* **quoteId**: string: The quote identifier associated with the purchase.
* **riskPropertyBagHeader**: string {sensitive} (WriteOnly): The risk property bag header (JSON format). Write-only — not returned in GET responses.
* **status**: 'NotStarted' | 'PendingFulfillmentStart' | 'Subscribed' | 'Suspended' | 'Unsubscribed' | string (ReadOnly): The Professional Service subscription status. Server-assigned.
* **statusReason**: 'AzureSubscriptionDeletion' | 'None' | 'SuspendedInternal' | string (ReadOnly): The reason for the current status. Server-assigned.
* **storefront**: string: The storefront.
* **termEndDate**: string (ReadOnly): The end date of the current term. Server-calculated.
* **termStartDate**: string (ReadOnly): The start date of the current term. Server-calculated.
* **termUnit**: string (ReadOnly): The term unit (ISO 8601 duration, for example P1M or P1Y). Server-resolved from ProductCode.

## SystemData
### Properties
* **createdAt**: string: The timestamp of resource creation (UTC).
* **createdBy**: string: The identity that created the resource.
* **createdByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that created the resource.
* **lastModifiedAt**: string: The timestamp of resource last modification (UTC)
* **lastModifiedBy**: string: The identity that last modified the resource.
* **lastModifiedByType**: 'Application' | 'Key' | 'ManagedIdentity' | 'User' | string: The type of identity that last modified the resource.

## TrackedResourceTags
### Properties
### Additional Properties
* **Additional Properties Type**: string

