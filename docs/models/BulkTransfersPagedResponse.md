# BulkTransfersPagedResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**data** | [**Array&lt;BulkTransferListItem&gt;**](BulkTransferListItem.md) | The page of bulk transfers. | [default to undefined]|
|**total** | **number** | The number of bulk transfers matching the filters. Computed once on the first page and carried in the cursor so subsequent pages return the same total without recounting. | [default to undefined]|
|**next** | **string** | Cursor to the next page; absent on the last page. Replay it with the same filters and sort it was issued with. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
