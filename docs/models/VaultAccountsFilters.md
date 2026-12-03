# VaultAccountsFilters

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**vaultAccountIds** | **Array&lt;string&gt;** | Restrict to the listed vault account IDs. Max 1000 items. Pass a single ID as a one-element array. | [optional] [default to undefined]|
|**assets** | **Array&lt;string&gt;** | Restrict to the listed asset IDs (exact match). Max 1000 items. Pass a single ID as a one-element array. | [optional] [default to undefined]|
|**accountNamePrefix** | **string** | Restrict to vault accounts whose name starts with this value (case-insensitive). Leading whitespace is ignored. | [optional] [default to undefined]|
|**accountNameSuffix** | **string** | Restrict to vault accounts whose name ends with this value (case-insensitive). Trailing whitespace is ignored. | [optional] [default to undefined]|
|**totalBalanceGte** | **string** | Minimum total balance, inclusive. A non-negative decimal string with up to 20 integer and 18 fractional digits. Rows with no balance are excluded when either balance bound is set. | [optional] [default to undefined]|
|**totalBalanceLte** | **string** | Maximum total balance, inclusive. A non-negative decimal string with up to 20 integer and 18 fractional digits. Rows with no balance are excluded when either balance bound is set. | [optional] [default to undefined]|
|**lastUpdatedAfter** | **string** | Include rows whose balance was last updated at or after this instant (inclusive). ISO-8601 &#x60;YYYY-MM-DDTHH:mm:ss[.SSS]&#x60; with &#x60;Z&#x60; or a &#x60;±hh:mm&#x60; offset. Up to 9 fractional digits are accepted and truncated to milliseconds. Rows with no balance are excluded when either date bound is set. | [optional] [default to undefined]|
|**lastUpdatedBefore** | **string** | Include rows whose balance was last updated strictly before this instant (exclusive). ISO-8601 &#x60;YYYY-MM-DDTHH:mm:ss[.SSS]&#x60; with &#x60;Z&#x60; or a &#x60;±hh:mm&#x60; offset. Up to 9 fractional digits are accepted and truncated to milliseconds. Rows with no balance are excluded when either date bound is set. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
