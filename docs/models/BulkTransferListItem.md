# BulkTransferListItem

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | The ID of the bulk transfer. | [default to undefined]|
|**clientRequestId** | **string** | Client-supplied idempotency key for the request that created the bulk transfer. | [default to undefined]|
|**displayName** | **string** | Human-readable name of the bulk transfer. | [default to undefined]|
|**phase** | **string** | The lifecycle phase of the bulk transfer. | [default to undefined]|
|**transferRequestCounts** | [**TransferRequestCounts**](TransferRequestCounts.md) |  | [default to undefined]|
|**batchCount** | **number** | Number of batches derived from the bulk transfer. | [default to undefined]|
|**createdAt** | **string** | When the bulk transfer was created. | [default to undefined]|
|**updatedAt** | **string** | When the bulk transfer was last updated. | [default to undefined]|
|**expiresAt** | **string** | When the bulk transfer expires. | [default to undefined]|
|**schemaVersion** | **string** | Version of the input layout declared when the bulk transfer was created. | [default to undefined]|
|**sourceType** | **string** | The type of the source the transfers are funded from. | [default to undefined]|
|**sourceId** | **string** | The ID of the source the transfers are funded from. | [default to undefined]|
|**sourceName** | **string** | The name of the source the transfers are funded from. | [default to undefined]|
|**summaryStatus** | [**BulkTransferListStatus**](BulkTransferListStatus.md) |  | [default to undefined]|
|**recoveryOfBulkTransferId** | **string** | The ID of the bulk transfer this one recovers; absent when it is not a recovery. | [optional] [default to undefined]|
|**status** | **string** | The status of the bulk transfer. | [optional] [default to undefined]|
|**statusSince** | **string** | When the bulk transfer entered its current status. | [optional] [default to undefined]|
|**validationSummary** | [**BulkTransferValidationSummary**](BulkTransferValidationSummary.md) | Returned only when getting a single bulk transfer; null in list responses. | [optional] [default to undefined]|
|**terminatedAt** | **string** | When the bulk transfer reached a terminal state; null until then. | [optional] [default to undefined]|
|**valuation** | [**UsdValuation**](UsdValuation.md) | USD valuation taken at simulation; null until the bulk transfer has been simulated. | [optional] [default to undefined]|
|**totalAmountUsd** | **string** | Total USD value of the valid transfer requests; absent when not priced. | [optional] [default to undefined]|
|**batchStatusSummary** | [**TransferRequestStatusSummary**](TransferRequestStatusSummary.md) | Batch counts by status. Returned only when getting a single bulk transfer; null in list responses. | [optional] [default to undefined]|
|**initiatorName** | **string** | The name of the user who initiated the bulk transfer; absent when it cannot be resolved. | [optional] [default to undefined]|
|**policyReview** | [**PolicyReview**](PolicyReview.md) | Null unless a policy rule blocked the bulk transfer. | [optional] [default to undefined]|
|**fundingFailure** | [**FundsAssessmentSummary**](FundsAssessmentSummary.md) |  | [optional] [default to undefined]|
|**simulation** | [**BulkTransferListSimulation**](BulkTransferListSimulation.md) |  | [optional] [default to undefined]|


## Enum: BulkTransferListItemPhaseEnum


* `Validating` (value: `'VALIDATING'`)

* `AwaitingPolicy` (value: `'AWAITING_POLICY'`)

* `AwaitingBatchAuthorization` (value: `'AWAITING_BATCH_AUTHORIZATION'`)

* `ReadyToDispatch` (value: `'READY_TO_DISPATCH'`)

* `Dispatching` (value: `'DISPATCHING'`)

* `Monitoring` (value: `'MONITORING'`)

* `Canceling` (value: `'CANCELING'`)

* `Terminal` (value: `'TERMINAL'`)

* `Draft` (value: `'DRAFT'`)

* `Uploaded` (value: `'UPLOADED'`)



## Enum: BulkTransferListItemSourceTypeEnum


* `VaultAccount` (value: `'VAULT_ACCOUNT'`)

* `WalletPool` (value: `'WALLET_POOL'`)



## Enum: BulkTransferListItemStatusEnum


* `Completed` (value: `'COMPLETED'`)

* `PartiallyCompleted` (value: `'PARTIALLY_COMPLETED'`)

* `ValidationFailed` (value: `'VALIDATION_FAILED'`)

* `PolicyRejected` (value: `'POLICY_REJECTED'`)

* `AuthorizationFailed` (value: `'AUTHORIZATION_FAILED'`)

* `Canceled` (value: `'CANCELED'`)

* `Failed` (value: `'FAILED'`)

* `ValidationRetrying` (value: `'VALIDATION_RETRYING'`)

* `ValidationRetryPaused` (value: `'VALIDATION_RETRY_PAUSED'`)

* `PolicyRetrying` (value: `'POLICY_RETRYING'`)

* `PolicyRetryPaused` (value: `'POLICY_RETRY_PAUSED'`)

* `AwaitingCustomerApproval` (value: `'AWAITING_CUSTOMER_APPROVAL'`)

* `AuthorizationRetrying` (value: `'AUTHORIZATION_RETRYING'`)

* `AuthorizationRetryPaused` (value: `'AUTHORIZATION_RETRY_PAUSED'`)

* `DispatchDisabled` (value: `'DISPATCH_DISABLED'`)

* `DispatchRetrying` (value: `'DISPATCH_RETRYING'`)

* `CancelRequested` (value: `'CANCEL_REQUESTED'`)

* `ReconciliationRequired` (value: `'RECONCILIATION_REQUIRED'`)

* `DispatchRetryPaused` (value: `'DISPATCH_RETRY_PAUSED'`)

* `BalanceCheckRetrying` (value: `'BALANCE_CHECK_RETRYING'`)

* `Validating` (value: `'VALIDATING'`)

* `Simulating` (value: `'SIMULATING'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
