# OmnibusAddressBalances

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**address** | **string** | The deposit address | [default to undefined]|
|**index** | **number** | The index of the deposit address within the omnibus account | [default to undefined]|
|**assets** | [**Array&lt;OmnibusAssetBalance&gt;**](OmnibusAssetBalance.md) | The balance of the requested asset at the address | [default to undefined]|
|**description** | **string** | The caller-supplied label of the address. Absent when no label was set. | [optional] [default to undefined]|
|**lastDepositAt** | **number** | The time of the last recorded deposit of the asset at the address, in epoch milliseconds. Returned only when &#x60;sortBy&#x60; or &#x60;excludeZeroBalances&#x60; is set, and absent when no deposit was recorded. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
