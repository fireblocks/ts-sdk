# UtxoBoostTransactionRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**feeLevel** | **string** | The fee level to target for the accelerated chain. | [optional] [default to undefined]|
|**feePerByte** | **string** | The target fee rate in satoshi per vbyte, for the whole unconfirmed chain rather than for the child alone. The child\&#39;s own rate is derived from this and will be considerably higher. | [optional] [default to undefined]|
|**maxFee** | **string** | Ceiling on the total boost fee, in satoshi (a positive whole number). A boost pays for the target transaction and every unconfirmed transaction it depends on, which is not visible to the caller, so this bounds the cost. Recommended. A refused boost returns the fee it would have needed in &#x60;requiredFee&#x60;, also in satoshi, so the request can be repeated with that value. | [optional] [default to undefined]|


## Enum: UtxoBoostTransactionRequestFeeLevelEnum


* `Low` (value: `'LOW'`)

* `Medium` (value: `'MEDIUM'`)

* `High` (value: `'HIGH'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
