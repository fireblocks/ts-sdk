# CantonCallJsCommands

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**commands** | [**Array&lt;CantonCallJsCommandsCommandsInner&gt;**](CantonCallJsCommandsCommandsInner.md) | Exactly one command, &#x60;CreateCommand&#x60; or &#x60;ExerciseCommand&#x60;. The array matches Canton\&#39;s &#x60;JsCommands&#x60;, but Fireblocks submits through Canton\&#39;s interactive submission (external signing), which supports a single command per transaction. More than one is a 400. &#x60;CreateAndExerciseCommand&#x60; and &#x60;ExerciseByKeyCommand&#x60; are not available. | [default to undefined]|
|**commandId** | **string** | Your identifier for the command, a Canton &#x60;LedgerString&#x60;. Optional; Fireblocks generates one when it is absent. | [optional] [default to undefined]|
|**actAs** | **Array&lt;string&gt;** | Optional. When present it must be exactly the Canton party of the vault account that signs the call. When absent the vault account\&#39;s party is used. | [optional] [default to undefined]|
|**readAs** | **Array&lt;string&gt;** | Optional. Absent, empty, or only the vault account\&#39;s Canton party. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
