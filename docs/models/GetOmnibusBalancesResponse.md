# GetOmnibusBalancesResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**data** | [**Array&lt;OmnibusAddressBalances&gt;**](OmnibusAddressBalances.md) | A page of per-address balances | [default to undefined]|
|**total** | **number** | The total number of addresses matching the request (respecting &#x60;search&#x60; and &#x60;excludeZeroBalances&#x60;, ignoring pagination). With &#x60;excludeZeroBalances&#x60;, only addresses whose available balance is above 0 are counted. Returned only on the first page. | [optional] [default to undefined]|
|**next** | **string** | The cursor for the next page. Absent on the last page. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
