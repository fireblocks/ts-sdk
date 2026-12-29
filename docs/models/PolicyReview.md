# PolicyReview

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**state** | **string** | The state of the policy review. | [default to undefined]|
|**reviewedBatches** | **number** | Number of batches reviewed so far. | [default to undefined]|
|**totalBatches** | **number** | Total number of batches to review. | [default to undefined]|
|**setReason** | **string** | The policy engine\&#39;s reason when the bulk transfer was blocked without a rule; absent otherwise. | [optional] [default to undefined]|


## Enum: PolicyReviewStateEnum


* `Pending` (value: `'PENDING'`)

* `Running` (value: `'RUNNING'`)

* `Completed` (value: `'COMPLETED'`)

* `Partial` (value: `'PARTIAL'`)

* `Unavailable` (value: `'UNAVAILABLE'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
