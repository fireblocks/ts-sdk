# ActiveContractCreatedEvent

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**contractId** | **string** | The Canton contract id. | [default to undefined]|
|**templateId** | **string** | The template of the contract, in package-id form as the ledger reports it. | [default to undefined]|
|**packageName** | **string** | The package name of the template. | [default to undefined]|
|**createArgument** | [**ActiveContractCreateArgument**](ActiveContractCreateArgument.md) |  | [default to undefined]|
|**signatories** | **Array&lt;string&gt;** | The signatory parties of the contract. | [default to undefined]|
|**observers** | **Array&lt;string&gt;** | The observer parties of the contract. | [default to undefined]|
|**witnessParties** | **Array&lt;string&gt;** | The parties that see the contract. | [default to undefined]|
|**createdAt** | **string** | When the contract was created. | [default to undefined]|
|**createdEventBlob** | **string** | Base64 blob for disclosing the contract. Only present when &#x60;includeCreatedEventBlob&#x60; is true on the matching filter. | [optional] [default to undefined]|
|**interfaceViews** | [**Array&lt;ActiveContractInterfaceView&gt;**](ActiveContractInterfaceView.md) | Interface views. Only present for an &#x60;InterfaceFilter&#x60; with &#x60;includeInterfaceView&#x60;. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
