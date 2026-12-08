# OnchainEvent

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Unique identifier for the event | [default to undefined]|
|**transactionHash** | **string** | Hash of the transaction that emitted this event | [default to undefined]|
|**contractAddress** | **string** | Address of the contract that emitted the event | [default to undefined]|
|**chainId** | **number** | Chain ID of the blockchain | [default to undefined]|
|**baseAssetId** | **string** | The blockchain base asset identifier | [default to undefined]|
|**blockNumber** | **number** | Block number containing this event | [default to undefined]|
|**logIndex** | **number** | Index of the log within the transaction | [default to undefined]|
|**data** | **string** | Raw (non-indexed) event data | [default to undefined]|
|**topics0** | **string** | First topic of the event log (typically the event signature hash) | [default to undefined]|
|**topics1** | **string** | Second topic of the event log | [default to undefined]|
|**topics2** | **string** | Third topic of the event log | [default to undefined]|
|**topics3** | **string** | Fourth topic of the event log | [default to undefined]|
|**eventName** | **string** | Decoded name of the event (e.g. \&quot;Transfer\&quot;, \&quot;Approval\&quot;), if recognized | [default to undefined]|
|**decodedLog** | [**DecodedLog**](DecodedLog.md) |  | [default to undefined]|
|**blockTimestamp** | **string** | Timestamp when the block was mined | [default to undefined]|
|**createdAt** | **string** | Timestamp when this record was created | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
