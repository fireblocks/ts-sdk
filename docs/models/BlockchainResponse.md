# BlockchainResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | The ID of the blockchain | [default to undefined]|
|**legacyId** | **string** | The old blockchain ID representation of the blockchain | [default to undefined]|
|**displayName** | **string** | The name of the blockchain | [default to undefined]|
|**nativeAssetId** | **string** | Native asset ID of this blockchain | [default to undefined]|
|**onchain** | [**BlockchainOnchain**](BlockchainOnchain.md) |  | [default to undefined]|
|**metadata** | [**BlockchainMetadata**](BlockchainMetadata.md) |  | [default to undefined]|
|**slaLevel** | **string** | The blockchain\&#39;s SLA level (Standard SLA / Basic SLA). Returned only for workspaces where the Blockchain SLA feature is enabled; otherwise the field is omitted. Testnet blockchains are always BASIC. See [Blockchain SLA](https://support.fireblocks.io/hc/en-us/articles/15948217169436-Blockchains-SLA). | [optional] [default to undefined]|


## Enum: BlockchainResponseSlaLevelEnum


* `Basic` (value: `'BASIC'`)

* `Standard` (value: `'STANDARD'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
