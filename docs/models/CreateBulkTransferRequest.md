# CreateBulkTransferRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**clientRequestId** | **string** | Idempotency key for the bulk transfer, scoped to the workspace. | [default to undefined]|
|**displayName** | **string** | Human-readable name of the bulk transfer. | [default to undefined]|
|**schemaVersion** | **string** | Version of the row format. Only &#x60;1&#x60; is supported. | [default to undefined]|
|**sourceType** | **string** | The type of the source the transfers are sent from. | [default to undefined]|
|**sourceId** | **string** | The ID of the vault account or wallet pool the transfers are sent from. | [default to undefined]|
|**rows** | [**Array&lt;TransferRequestRow&gt;**](TransferRequestRow.md) | The transfer requests, one per row. The row number is the index plus one. | [default to undefined]|
|**recoveryOfBulkTransferId** | **string** | The ID of the bulk transfer this one recovers. | [optional] [default to undefined]|


## Enum: CreateBulkTransferRequestSourceTypeEnum


* `VaultAccount` (value: `'VAULT_ACCOUNT'`)

* `WalletPool` (value: `'WALLET_POOL'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
