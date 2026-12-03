# RevokeWebhookOauthKeyRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**kid** | **string** | The &#x60;kid&#x60; of the key to revoke, as the JWKS at &#x60;jwksUri&#x60; lists it: the signing key, its successor, or a key rotated out and still published. Omit to revoke the signing key; &#x60;null&#x60; is refused rather than read as omitted. | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
