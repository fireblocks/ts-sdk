# FundsAssessment

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**status** | [**FundsAssessmentStatus**](FundsAssessmentStatus.md) |  | [default to undefined]|
|**balances** | [**Array&lt;FundsBalance&gt;**](FundsBalance.md) | Per-source, per-asset balance results. | [default to undefined]|
|**feeChecks** | [**Array&lt;FundsFeeCheck&gt;**](FundsFeeCheck.md) | Per-source, per-asset fee check results. | [default to undefined]|
|**issues** | [**Array&lt;FundsIssue&gt;**](FundsIssue.md) | Issues found while assessing funds. | [default to undefined]|
|**checkedAt** | **string** | When the funds were checked. | [optional] [default to undefined]|
|**blockedTransferRequestCount** | **number** | Number of transfer requests blocked by the funds assessment. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
