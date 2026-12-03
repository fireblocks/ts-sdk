# CantonCallGeneric

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**type** | **string** | Which call to make. &#x60;GENERIC_CANTON_CALL&#x60; takes a Canton &#x60;JsCommands&#x60; object in &#x60;payload.commands&#x60;. | [default to undefined]|
|**vaultAccountId** | **string** | The vault account whose Canton wallet makes this call. | [default to undefined]|
|**blockchainId** | **string** | The blockchain the vault account\&#39;s Canton party is connected to — &#x60;CANTON&#x60; or &#x60;CANTON_TEST&#x60;. | [default to undefined]|
|**payload** | [**CantonCallGenericPayload**](CantonCallGenericPayload.md) |  | [default to undefined]|


## Enum: CantonCallGenericTypeEnum


* `GenericCantonCall` (value: `'GENERIC_CANTON_CALL'`)



## Enum: CantonCallGenericBlockchainIdEnum


* `Canton` (value: `'CANTON'`)

* `CantonTest` (value: `'CANTON_TEST'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
