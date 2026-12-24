# InvestProductPerformance

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**nav** | **string** | Net asset value per share, as a canonical decimal string. | [default to undefined]|
|**totalNav** | **string** | Total net asset value, shares outstanding multiplied by &#x60;nav&#x60;, as a canonical decimal string. | [default to undefined]|
|**sharesOutstanding** | **string** | Circulating shares outstanding, as a canonical decimal string. | [default to undefined]|
|**currentYield** | **number** | Annualized current yield, as a percentage. Read it with &#x60;yieldBasis&#x60;. | [default to undefined]|
|**yieldBasis** | **string** | How &#x60;currentYield&#x60; was measured. Null when &#x60;currentYield&#x60; is null. | [default to undefined]|
|**yieldAsOf** | **string** | Date &#x60;currentYield&#x60; was measured on (ISO 8601), when the source reports one. | [default to undefined]|
|**expenseRatio** | [**InvestExpenseRatio**](InvestExpenseRatio.md) | Annual expense ratios. Null when neither is known. | [default to undefined]|
|**averageAnnualTotalReturns** | [**InvestAverageAnnualTotalReturns**](InvestAverageAnnualTotalReturns.md) | Standardized returns. Null when the provider publishes none. | [default to undefined]|
|**inceptionDate** | **string** | Date the fund launched, as YYYY-MM-DD. | [default to undefined]|
|**asOf** | **string** | Time the snapshot is as of (ISO 8601). | [default to undefined]|


## Enum: InvestProductPerformanceYieldBasisEnum


* `SevenDayApy` (value: `'SEVEN_DAY_APY'`)

* `ThirtyDayApy` (value: `'THIRTY_DAY_APY'`)

* `DistributionYield` (value: `'DISTRIBUTION_YIELD'`)

* `DailyAccrualAnnualised` (value: `'DAILY_ACCRUAL_ANNUALISED'`)

* `Target` (value: `'TARGET'`)

* `Synthetic` (value: `'SYNTHETIC'`)

* `SevenDaySecYield` (value: `'SEVEN_DAY_SEC_YIELD'`)

* `ThirtyDaySecYield` (value: `'THIRTY_DAY_SEC_YIELD'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
