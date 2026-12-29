# UpdateTransferRequestRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**expectedVersion** | **number** | The transfer request\&#39;s current version. The update fails if it has changed. | [default to undefined]|
|**bulkTransferId** | **string** | The ID of the bulk transfer that owns the transfer request. Optional; when sent, it must match. | [optional] [default to undefined]|
|**destinationType** | **string** | The new destination type. | [optional] [default to undefined]|
|**destination** | **string** | The new destination, interpreted according to &#x60;destinationType&#x60;. | [optional] [default to undefined]|
|**assetId** | **string** | The new asset ID. | [optional] [default to undefined]|
|**amount** | **string** | The new amount, a positive decimal in asset units with no sign or exponent. | [optional] [default to undefined]|


## Enum: UpdateTransferRequestRequestDestinationTypeEnum


* `VaultAccount` (value: `'VAULT_ACCOUNT'`)

* `OneTimeAddress` (value: `'ONE_TIME_ADDRESS'`)

* `UnmanagedWallet` (value: `'UNMANAGED_WALLET'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
