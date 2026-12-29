# ValidateBulkTransferRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**clientRequestId** | **string** | Idempotency key for this validation start. Reusing it with different content returns 409. | [default to undefined]|
|**expectedSimulationId** | **string** | The current &#x60;simulation.simulationId&#x60; of the bulk transfer. Omit when the bulk transfer was never validated; required to validate again. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
