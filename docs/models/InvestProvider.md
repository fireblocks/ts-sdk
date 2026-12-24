# InvestProvider

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Provider identifier. | [default to undefined]|
|**name** | **string** | Provider name. | [default to undefined]|
|**description** | **string** | Provider description. | [default to undefined]|
|**type** | [**InvestProviderType**](InvestProviderType.md) | Whether the provider is a primary or secondary market. | [default to undefined]|
|**logoUrl** | **string** | Link to the provider logo. | [default to undefined]|
|**iconUrl** | **string** | Link to the square icon for the provider. | [default to undefined]|
|**websiteUrl** | **string** | Provider website. | [default to undefined]|
|**onboardingUrl** | **string** | Where the investor starts onboarding with the provider. | [default to undefined]|
|**onboardingInstructions** | **string** | How to onboard with the provider. | [default to undefined]|
|**supportContact** | **string** | Provider support contact. | [default to undefined]|
|**legalName** | **string** | Registered name of the broker-dealer that executes the trade. | [default to undefined]|
|**legalAddress** | **string** | Registered address of that firm. | [default to undefined]|
|**legalCrdNumber** | **string** | Central Registration Depository number of that firm. | [default to undefined]|
|**legalSecNumber** | **string** | SEC file number of that firm. | [default to undefined]|
|**legalBrokerCheckUrl** | **string** | FINRA BrokerCheck page of that firm. | [default to undefined]|
|**requiredDocumentation** | **Array&lt;string&gt;** | Documents the investor must supply. | [default to undefined]|
|**eligibleInvestorTypes** | **Array&lt;string&gt;** | Investor types the provider accepts. | [default to undefined]|
|**eligibleJurisdictions** | **Array&lt;string&gt;** | Jurisdictions the provider serves, as descriptive text. | [default to undefined]|
|**restrictedJurisdictions** | **Array&lt;string&gt;** | Jurisdictions the provider does not serve, as descriptive text. | [default to undefined]|
|**customerStatus** | **string** | Provider onboarding state of the workspace. Currently returns &#x60;NOT_STARTED&#x60;. | [default to undefined]|
|**productCount** | **number** | Number of products the provider issues. | [default to undefined]|
|**disclosures** | [**InvestProviderDisclosures**](InvestProviderDisclosures.md) | Regulatory disclosures for the provider. | [default to undefined]|


## Enum: InvestProviderCustomerStatusEnum


* `NotStarted` (value: `'NOT_STARTED'`)

* `InProgress` (value: `'IN_PROGRESS'`)

* `Onboarded` (value: `'ONBOARDED'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
