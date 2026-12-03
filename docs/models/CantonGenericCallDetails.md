# CantonGenericCallDetails

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**version** | **number** | The shape of this block, stamped at creation. | [default to undefined]|
|**commandType** | **string** | The kind of the single command in the call, &#x60;CreateCommand&#x60; or &#x60;ExerciseCommand&#x60;. | [default to undefined]|
|**templateId** | **string** | The template the command targets. | [default to undefined]|
|**callData** | [**CantonGenericCallData**](CantonGenericCallData.md) |  | [default to undefined]|
|**contractId** | **string** | The contract exercised. Set for &#x60;ExerciseCommand&#x60;. | [optional] [default to undefined]|
|**choice** | **string** | The choice exercised. Set for &#x60;ExerciseCommand&#x60;. | [optional] [default to undefined]|
|**commandId** | **string** | The Canton command id of the submission. Present when you sent a &#x60;commandId&#x60; in &#x60;payload.commands&#x60;. Optional. | [optional] [default to undefined]|
|**updateId** | **string** | The Canton update id of the ledger transaction that carried the call, for matching the call to ledger events. Optional: present once the call has completed and Fireblocks has recorded it. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
