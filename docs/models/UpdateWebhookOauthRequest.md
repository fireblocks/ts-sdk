# UpdateWebhookOauthRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**name** | **string** | A label for this credential set. Omit to leave it unchanged. | [optional] [default to undefined]|
|**clientId** | **string** | OAuth client ID. Omit to leave it unchanged. | [optional] [default to undefined]|
|**clientSecret** | **string** | A new OAuth client secret. Limited to 480 bytes when UTF-8 encoded, so a secret using non-ASCII characters fits fewer than 480 of them. Write-only — never returned in any response. Send this on its own to rotate the secret without changing anything else. Omit to leave it unchanged. Must not be sent with a value when the resulting &#x60;authMethod&#x60; is &#x60;private_key_jwt&#x60; (&#x60;400&#x60; otherwise). A secret already stored from before a switch to &#x60;private_key_jwt&#x60; is kept, unused, so switching back needs no new one; send &#x60;null&#x60; to clear it. A secret method must still end up with a secret, so &#x60;null&#x60; is refused unless the resulting method is &#x60;private_key_jwt&#x60;. | [optional] [default to undefined]|
|**url** | **string** | Token endpoint URL. HTTPS on port 443 only, and the host must resolve publicly. Omit to leave it unchanged. | [optional] [default to undefined]|
|**authMethod** | **string** | &#x60;client_secret_basic&#x60;, &#x60;client_secret_post&#x60;, &#x60;client_secret_jwt&#x60; or &#x60;private_key_jwt&#x60;. Omit to leave it unchanged — it does not revert to the default.  Switching to &#x60;private_key_jwt&#x60; gives these credentials a signing key and its successor. The first assertion names a &#x60;kid&#x60; your authorization server may not hold yet; it needs to fetch the JWKS from &#x60;jwksUri&#x60; again to verify it. Switching away from &#x60;private_key_jwt&#x60; empties &#x60;signingAlg&#x60; and needs a &#x60;clientSecret&#x60;, either sent here or still stored. | [optional] [default to undefined]|
|**signingAlg** | [**WebhookOauthSigningAlg**](WebhookOauthSigningAlg.md) | A new algorithm for the key pairs of &#x60;private_key_jwt&#x60; credentials. Omit to leave it unchanged. A value is only valid when the resulting &#x60;authMethod&#x60; is &#x60;private_key_jwt&#x60; (&#x60;400&#x60; otherwise); a switch to &#x60;private_key_jwt&#x60; that omits it uses &#x60;RS256&#x60;. &#x60;null&#x60; means no algorithm, and is accepted only when the resulting method is &#x60;client_secret_basic&#x60;, &#x60;client_secret_post&#x60; or &#x60;client_secret_jwt&#x60;; with &#x60;private_key_jwt&#x60; it is a &#x60;400&#x60;.

A change generates a new signing key and successor in the new algorithm, and signing switches to them at once. The previous keys stay published for 5 minutes. | [optional] [default to undefined]|
|**customJwtClaims** | [**WebhookOauthCustomJwtClaimsUpdate**](WebhookOauthCustomJwtClaimsUpdate.md) |  | [optional] [default to undefined]|
|**customBodyParams** | [**WebhookOauthCustomBodyParamsUpdate**](WebhookOauthCustomBodyParamsUpdate.md) |  | [optional] [default to undefined]|
|**webhookCustomHeadersId** | **string** | The id of the set of custom HTTP headers added to the token request, from &#x60;/v1/webhooks_settings/custom_headers&#x60;. Omit to leave it unchanged, or send &#x60;null&#x60; to stop sending extra headers. The same rules apply as for a webhook delivery, including the reserved header names. Under &#x60;client_secret_basic&#x60; Fireblocks sends its own &#x60;Authorization&#x60; header with the credentials, and a custom &#x60;Authorization&#x60; header is not sent. Replaces the inline &#x60;customHeaders&#x60; field, which is now refused with a &#x60;400&#x60;: use &#x60;webhookCustomHeadersId&#x60;. An unknown id, or one belonging to another workspace, is a &#x60;404&#x60;. | [optional] [default to undefined]|
|**webhookMtlsId** | **string** | The id of the mTLS configuration presented to the token endpoint, from &#x60;/v1/webhooks_settings/mtls&#x60;. Omit to leave it unchanged, or send &#x60;null&#x60; to stop using mTLS for the token request. Requires a configuration of this workspace (&#x60;404&#x60; otherwise) that is linked to a private key (&#x60;400&#x60; otherwise). | [optional] [default to undefined]|




[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
