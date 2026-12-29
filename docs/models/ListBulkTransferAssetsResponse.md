# ListBulkTransferAssetsResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**data** | [**Array&lt;BulkTransferAsset&gt;**](BulkTransferAsset.md) | The bulk transfer\&#39;s assets, ordered by USD value descending, then by asset ID. Assets without a USD value come last. | [default to undefined]|
|**total** | **number** | Number of assets in the bulk transfer, across all pages. | [default to undefined]|
|**next** | **string** | Cursor of the next page. Absent on the last page. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
