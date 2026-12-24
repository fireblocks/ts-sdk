# InvestPositionOrderSummary

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Order identifier. | [default to undefined]|
|**side** | [**InvestOrderSide**](InvestOrderSide.md) | BUY subscribes, SELL redeems. | [default to undefined]|
|**status** | **string** | Order status as reported by the provider. The values differ by provider, so they are not a fixed set. Use &#x60;securitiesStatus&#x60; for the normalized lifecycle status. | [default to undefined]|
|**securitiesStatus** | [**InvestSecuritiesStatus**](InvestSecuritiesStatus.md) | Order lifecycle status across providers. | [default to undefined]|
|**paymentTokenAmount** | **string** | Payment asset amount, as a decimal string. | [default to undefined]|
|**securityTokenAmount** | **string** | Security token amount, as a decimal string. | [default to undefined]|
|**createdAt** | **string** | When the order was created (ISO 8601). | [default to undefined]|
|**failureReason** | **string** | Why the order failed. Set only while the order is failed. | [default to undefined]|
|**failureMessage** | **string** | Human-readable detail behind &#x60;failureReason&#x60;. | [default to undefined]|
|**executionSteps** | [**Array&lt;InvestOrderExecutionStep&gt;**](InvestOrderExecutionStep.md) | The payment and delivery legs of the order, in chronological order. | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
