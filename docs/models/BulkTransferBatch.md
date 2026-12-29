# BulkTransferBatch

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**batchId** | **string** | The ID of the batch. | [default to undefined]|
|**assetId** | **string** | The Fireblocks asset ID. | [default to undefined]|
|**amount** | **string** | Sum of the batch\&#39;s transfer request amounts, in asset units. | [default to undefined]|
|**transferRequestCount** | **number** | Number of transfer requests in the batch. | [default to undefined]|
|**state** | [**TransferRequestState**](TransferRequestState.md) |  | [default to undefined]|
|**childTransactionId** | **string** | The Fireblocks transaction ID of the batch; absent until the transaction is created. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
