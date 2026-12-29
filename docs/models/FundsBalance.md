# FundsBalance

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**sourceId** | **string** | The ID of the source the balance belongs to. | [default to undefined]|
|**assetId** | **string** | The ID of the asset. | [default to undefined]|
|**available** | **string** | Available balance. All monetary strings use decimal asset units. Absent fee/total means unknown, not zero. | [default to undefined]|
|**requiredAmount** | **string** | Amount required by the transfer requests, excluding fees. | [default to undefined]|
|**missingAmount** | **string** | Shortfall of the transfer amount relative to the available balance. | [default to undefined]|
|**requiredFee** | **string** | Fee required by the transfer requests; absent when unknown. | [optional] [default to undefined]|
|**missingTotal** | **string** | Total shortfall including fees; absent when unknown. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
