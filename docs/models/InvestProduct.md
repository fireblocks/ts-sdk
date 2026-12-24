# InvestProduct

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Product identifier. | [default to undefined]|
|**issuingProviderId** | **string** | Provider that issues the token. | [default to undefined]|
|**name** | **string** | Product name. | [default to undefined]|
|**ticker** | **string** | Product ticker. | [default to undefined]|
|**assetClass** | [**InvestAssetClass**](InvestAssetClass.md) | Asset class of the product. | [default to undefined]|
|**description** | **string** | Product description. | [default to undefined]|
|**issuerName** | **string** | Name of the issuer. | [default to undefined]|
|**tokenStandard** | **string** | Token standard of the security token. | [default to undefined]|
|**eligibilityRequirements** | **string** | Who may invest in the product. | [default to undefined]|
|**eligibleJurisdictions** | **Array&lt;string&gt;** | ISO 3166-1 alpha-2 codes of the countries of incorporation that may see and trade the product. | [default to undefined]|
|**minimumInvestment** | **string** | Minimum investment, in whole USD, as a canonical decimal string. The low end where the minimum varies by chain. | [default to undefined]|
|**minimumInvestmentMax** | **string** | High end of the minimum investment, as a canonical decimal string. Null when the product has a single minimum. | [default to undefined]|
|**minimumInvestmentRange** | [**InvestMinimumAmountRange**](InvestMinimumAmountRange.md) | Minimum investment as a range. Null when the product publishes no minimum. | [default to undefined]|
|**minimumRedemption** | **string** | Minimum redemption, in whole USD, as a canonical decimal string. The low end where the minimum varies by chain. | [default to undefined]|
|**minimumRedemptionMax** | **string** | High end of the minimum redemption, as a canonical decimal string. Null when the product has a single minimum. | [default to undefined]|
|**minimumRedemptionRange** | [**InvestMinimumAmountRange**](InvestMinimumAmountRange.md) | Minimum redemption as a range. Null when the product publishes no minimum. | [default to undefined]|
|**feeStructure** | **string** | Description of the fees. | [default to undefined]|
|**subscriptionSettlement** | **string** | Subscription settlement, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | [default to undefined]|
|**redemptionSettlement** | **string** | Redemption settlement, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | [default to undefined]|
|**redemptionLiquidityNotes** | **string** | Notes on redemption liquidity. | [default to undefined]|
|**offeringDocumentsUrl** | **string** | Link to the offering documents. | [default to undefined]|
|**performancePageUrl** | **string** | Link to the issuer\&#39;s performance page. Null when the issuer publishes none. | [default to undefined]|
|**currentYield** | **number** | Catalogue yield, as an annualised percentage net of fees. Read it with &#x60;yieldBasis&#x60;. &#x60;performance.currentYield&#x60; is live and wins where both are present. | [default to undefined]|
|**yieldBasis** | **string** | How &#x60;currentYield&#x60; was measured. Null when the product publishes no yield. | [default to undefined]|
|**yieldAsOf** | **string** | When &#x60;currentYield&#x60; was observed (ISO 8601). | [default to undefined]|
|**totalAum** | **string** | Total assets under management, in USD, as a canonical decimal string. | [default to undefined]|
|**performance** | [**InvestProductPerformance**](InvestProductPerformance.md) | Latest performance snapshot. Null until the first snapshot, and always null for a product whose provider publishes none. | [default to undefined]|
|**customerEligible** | **boolean** | True when &#x60;eligibilityState&#x60; is ELIGIBLE. | [default to undefined]|
|**tradingPairs** | [**Array&lt;InvestTradingPair&gt;**](InvestTradingPair.md) | Routing combinations for the product, enabled and disabled. | [default to undefined]|
|**disclosures** | [**InvestProductDisclosures**](InvestProductDisclosures.md) | Regulatory disclosures. Null in the list response and for a product whose provider publishes none. | [default to undefined]|
|**eligibilityState** | [**InvestEligibilityState**](InvestEligibilityState.md) | Whether the workspace can hold the product. | [default to undefined]|


## Enum: InvestProductYieldBasisEnum


* `SevenDayApy` (value: `'SEVEN_DAY_APY'`)

* `ThirtyDayApy` (value: `'THIRTY_DAY_APY'`)

* `DistributionYield` (value: `'DISTRIBUTION_YIELD'`)

* `DailyAccrualAnnualised` (value: `'DAILY_ACCRUAL_ANNUALISED'`)

* `Target` (value: `'TARGET'`)

* `Synthetic` (value: `'SYNTHETIC'`)

* `SevenDaySecYield` (value: `'SEVEN_DAY_SEC_YIELD'`)

* `ThirtyDaySecYield` (value: `'THIRTY_DAY_SEC_YIELD'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
