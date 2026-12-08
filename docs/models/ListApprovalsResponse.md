# ListApprovalsResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**data** | [**Array&lt;ApprovalRequestItem&gt;**](ApprovalRequestItem.md) | The approval requests the authenticated user is eligible to act on. | [default to undefined]|
|**next** | **string** | Cursor for the next page of results. Pass it back as the &#x60;pageCursor&#x60; query param to fetch the next page. Empty or absent when this is the last page. | [optional] [default to undefined]|
|**prev** | **string** | Cursor for the previous page of results. Pass it back as the &#x60;pageCursor&#x60; query param to fetch the previous page. Empty or absent on the first page. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
