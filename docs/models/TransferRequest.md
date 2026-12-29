# TransferRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | The ID of the transfer request. | [default to undefined]|
|**bulkTransferId** | **string** | The ID of the bulk transfer that owns the transfer request. | [default to undefined]|
|**sourceRowNumber** | **number** | For a JSON create request, the 1-based index in &#x60;rows&#x60;. | [default to undefined]|
|**sourceType** | **string** | The type of the source the transfer is funded from. | [default to undefined]|
|**sourceId** | **string** | The ID of the source the transfer is funded from. | [default to undefined]|
|**destinationType** | [**DestinationType**](DestinationType.md) |  | [default to undefined]|
|**destination** | **string** | The destination, interpreted according to &#x60;destinationType&#x60;. | [default to undefined]|
|**assetId** | **string** | The Fireblocks asset ID. | [default to undefined]|
|**amount** | **string** | Canonical decimal amount in asset units, as submitted or edited. | [default to undefined]|
|**executedAmount** | **string** | The amount sent to execution. | [default to undefined]|
|**customerReference** | **string** | Free-text reference for the transfer request; empty when none was set. | [default to undefined]|
|**state** | [**TransferRequestState**](TransferRequestState.md) |  | [default to undefined]|
|**transactionStatus** | **string** | Latest status of the carrying transaction; empty until the batch was accepted. | [default to undefined]|
|**transactionSubStatus** | **string** | Latest sub-status of the carrying transaction; empty when none. | [default to undefined]|
|**version** | **number** | The transfer request\&#39;s version. Send it as &#x60;expectedVersion&#x60; on the next update. | [default to undefined]|
|**batchId** | **string** | The ID of the batch the transfer request belongs to; absent until batched. | [optional] [default to undefined]|
|**childTransactionId** | **string** | The Fireblocks transaction ID that carries the transfer request; absent until dispatched. | [optional] [default to undefined]|
|**transactionHash** | **string** | The blockchain transaction hash; absent until known. | [optional] [default to undefined]|
|**reasonCode** | **string** | The reason the transfer request did not settle; absent unless a terminal result set it. | [optional] [default to undefined]|
|**stateChangedAt** | **string** | When the transfer request reached a terminal result; null until then. | [optional] [default to undefined]|
|**amountUsd** | **string** | Amount in USD at the simulation-time rate. Absent when the bulk transfer was not priced or the asset has no rate. | [optional] [default to undefined]|


## Enum: TransferRequestSourceTypeEnum


* `VaultAccount` (value: `'VAULT_ACCOUNT'`)

* `WalletPool` (value: `'WALLET_POOL'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
