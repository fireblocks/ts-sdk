# InvalidTransferRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | The ID of the invalid transfer request. | [default to undefined]|
|**bulkTransferId** | **string** | The ID of the bulk transfer. | [default to undefined]|
|**sourceRowNumber** | **number** | For a JSON create request, the 1-based index in &#x60;rows&#x60;. | [default to undefined]|
|**destinationType** | **string** | Destination type as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | [default to undefined]|
|**destination** | **string** | Destination as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | [default to undefined]|
|**assetId** | **string** | Asset ID as submitted; empty when the cell was empty, too long, or the row had the wrong column count. | [default to undefined]|
|**amount** | **string** | Amount as submitted, not normalized; empty when the cell was empty, too long, or the row had the wrong column count. | [default to undefined]|
|**customerReference** | **string** | Customer reference as submitted; empty when the cell was empty, too long, contained disallowed characters, or the row had the wrong column count. | [default to undefined]|
|**version** | **number** | Optimistic-lock version of the row, incremented on each edit. Send it as &#x60;expectedVersion&#x60; on the next update or delete. | [default to undefined]|
|**validationError** | **string** | Message of the first validation issue recorded for this row; absent when no issue was kept for the row. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
