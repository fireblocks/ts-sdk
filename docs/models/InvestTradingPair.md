# InvestTradingPair

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Trading pair identifier. | [default to undefined]|
|**providerId** | **string** | Provider that routes the pair. It can differ from the issuing provider. | [default to undefined]|
|**baseAssetId** | **string** | Fireblocks base asset id of the chain the pair settles on. | [default to undefined]|
|**purchaseType** | [**InvestPurchaseType**](InvestPurchaseType.md) | Primary issuance or a secondary venue. | [default to undefined]|
|**direction** | [**InvestOrderSide**](InvestOrderSide.md) | BUY subscribes, SELL redeems. | [default to undefined]|
|**paymentAssetId** | **string** | Fireblocks asset id of the payment asset. | [default to undefined]|
|**tokenContractAddress** | **string** | On-chain address of the security token on &#x60;baseAssetId&#x60;. | [default to undefined]|
|**tokenAssetId** | **string** | Fireblocks asset id of the token in this environment. Null when it cannot be resolved. | [default to undefined]|
|**settlement** | **string** | Settlement time and detail, in the form &#x60;&lt;time&gt;: &lt;detail&gt;&#x60;. | [default to undefined]|
|**feeTransaction** | **number** | Transaction fee, in basis points. | [default to undefined]|
|**feeAnnual** | **number** | Annual fee, in basis points. | [default to undefined]|
|**enabled** | **boolean** | False when the pair is shown but cannot take new orders. | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
