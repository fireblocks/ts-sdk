# TransferRequestRow

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**destinationType** | **string** | &#x60;VAULT_ACCOUNT&#x60; (destination is a vault account ID), &#x60;ONE_TIME_ADDRESS&#x60; (destination is a blockchain address) or &#x60;UNMANAGED_WALLET&#x60; (destination is an external wallet ID). | [default to undefined]|
|**destination** | **string** | The destination, interpreted according to &#x60;destinationType&#x60;. | [default to undefined]|
|**assetId** | **string** | The ID of the asset to transfer. | [default to undefined]|
|**amount** | **string** | Positive decimal amount in asset units, with no sign or exponent. | [default to undefined]|
|**customerReference** | **string** | Free-text reference for the transfer request. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
