# InvestEligibility

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Eligibility verdict identifier. | [default to undefined]|
|**providerId** | **string** | Provider the verdict is for. | [default to undefined]|
|**productId** | **string** | Product the verdict is for. | [default to undefined]|
|**granularity** | [**InvestEligibilityGranularity**](InvestEligibilityGranularity.md) | WORKSPACE: one verdict for the workspace. VAULT: one verdict per vault account and chain. | [default to undefined]|
|**vaultAccountId** | **string** | Vault account the verdict is for. Null for a workspace verdict. | [default to undefined]|
|**vaultAddress** | **string** | On-chain address of the vault that was checked. | [default to undefined]|
|**baseAssetId** | **string** | Fireblocks base asset id of the chain the verdict was checked on. | [default to undefined]|
|**isEligible** | **boolean** | True when the vault or workspace can hold the product. | [default to undefined]|
|**source** | [**InvestEligibilitySource**](InvestEligibilitySource.md) | Where the verdict came from. | [default to undefined]|
|**reason** | **string** | Why the verdict is what it is, when there is a reason to give. | [default to undefined]|
|**lastCheckedAt** | **string** | When the verdict was last checked (ISO 8601). | [default to undefined]|
|**onboardingRequestedAt** | **string** | When onboarding was first requested while not yet eligible (ISO 8601). | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
