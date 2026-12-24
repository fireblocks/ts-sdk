# InvestPosition

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**id** | **string** | Position identifier. | [default to undefined]|
|**productId** | **string** | Product the position holds. | [default to undefined]|
|**providerId** | **string** | Provider that issues the product. | [default to undefined]|
|**productName** | **string** | Product name. | [default to undefined]|
|**ticker** | **string** | Product ticker. | [default to undefined]|
|**vaultAccountId** | **string** | Vault account that holds the position. | [default to undefined]|
|**vaultAccountName** | **string** | Name of the vault account when the position was created. | [default to undefined]|
|**blockchain** | **string** | Blockchain the position is held on. | [default to undefined]|
|**tokenBalance** | **string** | Balance attributed to this position from its recorded orders and transfers, as a canonical decimal string. It can be less than the on-chain balance. | [default to undefined]|
|**unreconciledQty** | **string** | Signed units observed on chain and not yet attributed. They are not in &#x60;tokenBalance&#x60;. A canonical decimal string. | [default to undefined]|
|**unreconciledCount** | **number** | Number of observed transfers behind &#x60;unreconciledQty&#x60;. | [default to undefined]|
|**observedBalance** | **string** | On-chain balance read by the last holdings scan, as a canonical decimal string. Null until the first scan. | [default to undefined]|
|**observedAtBlock** | **number** | Block number at which the balance was read. Null until the first scan. | [default to undefined]|
|**observedAt** | **string** | When the balance was read (ISO 8601). Null until the first scan. | [default to undefined]|
|**currentValue** | **string** | &#x60;tokenBalance&#x60; multiplied by the latest net asset value per share, as a canonical decimal string. Null when no snapshot values the product. | [default to undefined]|
|**totalCostBasis** | **string** | Cost basis of the units currently held, as a canonical decimal string. | [default to undefined]|
|**costBasisMethod** | [**InvestCostBasisMethod**](InvestCostBasisMethod.md) | Method that produced the cost basis, realized profit and total return. Indicative, not tax advice. | [default to undefined]|
|**unmatchedDisposalQty** | **string** | Units disposed of that no acquisition could be matched to, as a canonical decimal string. | [default to undefined]|
|**realizedPnl** | **string** | Profit or loss from settled sales, as a canonical decimal string. Excludes yield. | [default to undefined]|
|**yieldEarned** | **string** | Cumulative value of yield distributions received, at the net asset value on arrival, as a canonical decimal string. | [default to undefined]|
|**totalReturn** | **number** | &#x60;realizedPnl&#x60; plus &#x60;yieldEarned&#x60; plus the unrealised gain. Null when &#x60;currentValue&#x60; is null. | [default to undefined]|
|**acquisitionDate** | **string** | Calendar date of the earliest fund-token inflow. If none, the position creation date or, for a historical read, the requested date if earlier. | [default to undefined]|
|**lastYieldDate** | **string** | Calendar date of the last yield distribution. If none, the position creation date or, for a historical read, the requested date if earlier. | [default to undefined]|
|**lastActivityAt** | **string** | Latest order or yield distribution of the position (ISO 8601). | [default to undefined]|
|**status** | [**InvestPositionStatus**](InvestPositionStatus.md) | Status of the position. | [default to undefined]|
|**orders** | [**Array&lt;InvestPositionOrderSummary&gt;**](InvestPositionOrderSummary.md) | Orders of the position, oldest first. Use &#x60;latestOrder&#x60; for the most recent order. | [default to undefined]|
|**latestOrder** | [**InvestPositionLatestOrder**](InvestPositionLatestOrder.md) | The newest order for this position, or null when the position has no orders. | [default to undefined]|
|**pendingSecurityTokenAmount** | **string** | Fund tokens still to arrive from BUY orders in flight, as a canonical decimal string. | [default to undefined]|
|**pendingPaymentTokenAmount** | **string** | Cash still to arrive from SELL orders in flight, as a canonical decimal string. | [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
