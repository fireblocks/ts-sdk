# CantonCall

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
|**type** | **string** | Which call to make. Selects the shape of &#x60;payload&#x60;. | [default to undefined]|
|**vaultAccountId** | **string** | The vault account whose Canton wallet makes this call. | [default to undefined]|
|**blockchainId** | **string** | The blockchain the vault account\&#39;s Canton party is connected to — &#x60;CANTON&#x60; or &#x60;CANTON_TEST&#x60;. | [default to undefined]|
|**payload** | [**CantonCallGenericPayload**](CantonCallGenericPayload.md) |  | [default to undefined]|


## Enum: CantonCallTypeEnum


* `DtccParticipantOnboarding` (value: `'DTCC_PARTICIPANT_ONBOARDING'`)

* `DtccEndInvestorInvite` (value: `'DTCC_END_INVESTOR_INVITE'`)

* `DtccEndInvestorInviteCancel` (value: `'DTCC_END_INVESTOR_INVITE_CANCEL'`)

* `DtccEndInvestorOffboard` (value: `'DTCC_END_INVESTOR_OFFBOARD'`)

* `DtccAllowListAdd` (value: `'DTCC_ALLOW_LIST_ADD'`)

* `DtccAllowListRemove` (value: `'DTCC_ALLOW_LIST_REMOVE'`)

* `GenericCantonCall` (value: `'GENERIC_CANTON_CALL'`)



## Enum: CantonCallBlockchainIdEnum


* `Canton` (value: `'CANTON'`)

* `CantonTest` (value: `'CANTON_TEST'`)





[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)
