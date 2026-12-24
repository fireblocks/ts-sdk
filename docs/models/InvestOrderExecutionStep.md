# InvestOrderExecutionStep

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**type** | **string** | The asset the leg moves, never the direction. PAYMENT is the cash leg, DELIVERY the security leg, ATOMIC a swap that moves both, TRANSFER a payment sent as a Fireblocks transfer, and RETURN a leg the provider sent back unprocessed. | [default to undefined]|
|**status** | **string** | Status of the leg. WAITING means the leg was not observed yet. | [default to undefined]|
|**fee** | [**InvestFee**](InvestFee.md) | Fee charged on the leg. | [optional] [default to undefined]|
|**txId** | **string** | Fireblocks transaction id of the leg. | [optional] [default to undefined]|
|**txHash** | **string** | Blockchain transaction hash of the leg. | [optional] [default to undefined]|
|**error** | **string** | Bucketed reason the leg failed. The specific reason is on the order. | [optional] [default to undefined]|
|**signerAddress** | **string** | Address of the account that signed the leg, the investor\&#39;s vault address. | [optional] [default to undefined]|
|**blockNumber** | **number** | Block the leg landed in. | [optional] [default to undefined]|
|**completedAt** | **string** | When the leg reached its final state (ISO 8601). | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
