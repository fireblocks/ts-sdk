# UtxoBoostErrorResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**boostStatus** | **string** | UTXO_BOOST_STATUS_SUCCESS when the child transaction was created; any other value is a refusal. UTXO_BOOST_STATUS_FEE_EXCEEDS_MAX_FEE: the fee would be above the maxFee you sent. UTXO_BOOST_STATUS_FEE_RATE_EXCEEDS_CAP: the child\&#39;s own fee rate would be above the limit the network node accepts. UTXO_BOOST_STATUS_FEE_EXCEEDS_SYSTEM_CAP: the total fee would be above the maximum Fireblocks allows for one boost, whatever maxFee says. UTXO_BOOST_STATUS_FAILED: any other refusal, including the child transfer itself being refused (balance, policy, address, with the reason in transferStatus) and internal problems that give you nothing to act on. UTXO_BOOST_STATUS_CHAIN_TOO_LONG can be retried, with a new Idempotency-Key, once some of the chain confirms. | [default to undefined]|
|**txId** | **string** | The ID of the new child transaction that carries the fee when one was created; otherwise the transaction that was asked about. | [default to undefined]|
|**message** | **string** | What is wrong with the request. | [default to undefined]|
|**transferStatus** | **string** | The transfer status of the child transaction, with the same values POST /transactions uses, e.g. SUCCESS. | [optional] [default to undefined]|
|**txStatus** | **string** | The status of the child transaction when one was created. | [optional] [default to undefined]|
|**actualBoostedTxId** | **string** | The transaction the child was actually attached to. A child can only attach at the end of a chain, so if the target already had unconfirmed descendants this is the last of them, and the boost pays for all of them. | [optional] [default to undefined]|
|**errorDescription** | **string** | Why the boost was refused. | [optional] [default to undefined]|
|**requiredFee** | **string** | The fee the boost would have needed, in satoshi. Set when maxFee was too low, so the request can be repeated with that value. Also set when the maximum we allow, or the vault\&#39;s funds, were the limit; raising maxFee does not help then. | [optional] [default to undefined]|
|**currentFeeRate** | **string** | What the unconfirmed chain already pays, in satoshi per vbyte. Set when the requested rate did not exceed it. | [optional] [default to undefined]|
|**statusCode** | **number** | The HTTP status, 400. | [optional] [default to undefined]|


## Enum: UtxoBoostErrorResponseBoostStatusEnum


* `Success` (value: `'UTXO_BOOST_STATUS_SUCCESS'`)

* `NoChangeOutput` (value: `'UTXO_BOOST_STATUS_NO_CHANGE_OUTPUT'`)

* `InsufficientFunds` (value: `'UTXO_BOOST_STATUS_INSUFFICIENT_FUNDS'`)

* `TargetNotAboveCurrentRate` (value: `'UTXO_BOOST_STATUS_TARGET_NOT_ABOVE_CURRENT_RATE'`)

* `FeeExceedsMaxFee` (value: `'UTXO_BOOST_STATUS_FEE_EXCEEDS_MAX_FEE'`)

* `FeeRateExceedsCap` (value: `'UTXO_BOOST_STATUS_FEE_RATE_EXCEEDS_CAP'`)

* `FeeExceedsSystemCap` (value: `'UTXO_BOOST_STATUS_FEE_EXCEEDS_SYSTEM_CAP'`)

* `ChainNotInMempool` (value: `'UTXO_BOOST_STATUS_CHAIN_NOT_IN_MEMPOOL'`)

* `UnsupportedAsset` (value: `'UTXO_BOOST_STATUS_UNSUPPORTED_ASSET'`)

* `TransactionNotBroadcast` (value: `'UTXO_BOOST_STATUS_TRANSACTION_NOT_BROADCAST'`)

* `ChangeAlreadySpent` (value: `'UTXO_BOOST_STATUS_CHANGE_ALREADY_SPENT'`)

* `ChainTooLong` (value: `'UTXO_BOOST_STATUS_CHAIN_TOO_LONG'`)

* `Failed` (value: `'UTXO_BOOST_STATUS_FAILED'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
