# CosignerVersion

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**cosignerId** | **string** | The unique identifier of the cosigner | [default to undefined]|
|**cosignerType** | **string** | The type of the cosigner, or &#x60;null&#x60; if it is not known | [default to undefined]|
|**current** | [**CurrentCosignerVersion**](CurrentCosignerVersion.md) |  | [default to undefined]|
|**upgradeAvailable** | **boolean** | Whether a newer version exists: &#x60;true&#x60;, &#x60;false&#x60; (the cosigner is up to date), or &#x60;null&#x60; when it cannot be told. It is &#x60;null&#x60;, never &#x60;false&#x60;, when the version the cosigner runs is not known, when no newest version is known for its type (or its type is not known), or when the two version names cannot be compared. | [default to undefined]|
|**latest** | [**LatestCosignerVersion**](LatestCosignerVersion.md) |  | [default to undefined]|


## Enum: CosignerVersionCosignerTypeEnum


* `Sandbox` (value: `'SANDBOX'`)

* `Sgx` (value: `'SGX'`)

* `GcpConfspace` (value: `'GCP-CONFSPACE'`)

* `AwsNitro` (value: `'AWS-NITRO'`)

* `Plain` (value: `'PLAIN'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
