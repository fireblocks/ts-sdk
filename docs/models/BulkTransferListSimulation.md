# BulkTransferListSimulation

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**simulationId** | **string** | The ID of the simulation. | [default to undefined]|
|**state** | **string** | The state of the simulation. | [default to undefined]|
|**startedAt** | **string** | When the simulation started. | [optional] [default to undefined]|
|**deadlineAt** | **string** | Deadline by which the simulation must complete. | [optional] [default to undefined]|
|**completedAt** | **string** | When the simulation completed; null while it is running. | [optional] [default to undefined]|
|**error** | **string** | The error code when the simulation did not complete successfully; absent otherwise. | [optional] [default to undefined]|
|**balance** | [**FundsAssessmentSummary**](FundsAssessmentSummary.md) |  | [optional] [default to undefined]|


## Enum: BulkTransferListSimulationStateEnum


* `Running` (value: `'RUNNING'`)

* `Completed` (value: `'COMPLETED'`)

* `Failed` (value: `'FAILED'`)

* `Canceled` (value: `'CANCELED'`)



## Enum: BulkTransferListSimulationErrorEnum


* `TimedOut` (value: `'TIMED_OUT'`)

* `Canceled` (value: `'CANCELED'`)

* `NotEligible` (value: `'NOT_ELIGIBLE'`)

* `InputChanged` (value: `'INPUT_CHANGED'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
