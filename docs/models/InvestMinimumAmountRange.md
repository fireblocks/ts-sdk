# InvestMinimumAmountRange

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**min** | **string** | Low end, in whole USD, as a canonical decimal string. | [default to undefined]|
|**max** | **string** | High end, as a canonical decimal string. Equal to &#x60;min&#x60; when the minimum is not a range. | [default to undefined]|
|**currency** | **string** | Currency of the amounts. Always USD today. | [default to undefined]|
|**isRange** | **boolean** | True only when &#x60;min&#x60; and &#x60;max&#x60; differ, meaning the minimum varies by chain. | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
