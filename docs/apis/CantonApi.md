# CantonApi

All URIs are relative to https://developers.fireblocks.com/reference/

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCantonCall**](#createCantonCall) | **POST** /operations/canton/calls | Make a Canton call
[**getCantonActiveContracts**](#getCantonActiveContracts) | **POST** /operations/canton/active_contracts | Get active Canton contracts
[**respondToCantonOffer**](#respondToCantonOffer) | **POST** /operations/canton/offers/{offerId}/responses | Answer an offer


# **createCantonCall**
> CallAccepted createCantonCall(cantonCall)

Submits a Canton call from a vault account\'s Canton wallet. `type` selects the call and the shape of `payload`.  **Generic calls (`GENERIC_CANTON_CALL`).** `payload.commands` is a Canton JSON Ledger API `JsCommands` object with exactly one `CreateCommand` or `ExerciseCommand`. Fireblocks does not interpret the template arguments and applies no DTCC or Tradeweb defaults. - Send `Numeric` and `Int64` values as JSON strings. A JSON number is read as a floating-point number, so a decimal can be rounded without any error. A number that is not finite, or an integer above 9007199254740991, is a 400. - `actAs` is optional. When present it must be exactly the Canton party of the vault account that signs. `readAs` may be absent, empty, or only that party. Anything else is a 400, and no transaction is created. - Fireblocks sets `userId`, `synchronizerId`, `submissionId` and the deduplication period; sending any of them is a 400. `minLedgerTimeAbs` and `minLedgerTimeRel` are passed on. - `workflowId` is not supported. A non-empty `workflowId` is a 400 with \"workflowId is not supported for generic Canton calls: they are externally signed, and the Canton Ledger API has no workflow id for externally signed commands\". Absent, `null` or `\"\"` means not set. Other `JsCommands` fields that Fireblocks does not use, such as `transactionFormat`, are accepted and not sent to the ledger. - Fields next to `payload` at the top level of the request body are dropped. - `Idempotency-Key` is not an exactly-once guarantee. If you send no `commandId`, Fireblocks makes a new one for every call, so a retry is a second transaction. If you send the same `commandId` again, the ledger refuses the repeat for its configured maximum deduplication window. That window is set on the ledger and is usually much longer than a few seconds. Use a new `commandId` and a new key for each new call. - `201` means the call was accepted for approval and signing, not that it is on the ledger.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, CantonApiCreateCantonCallRequest, CallAccepted } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: CantonApiCreateCantonCallRequest = {
  // CantonCall
  cantonCall: param_value,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.canton.createCantonCall(body).then((res: FireblocksResponse<CallAccepted>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cantonCall** | **[CantonCall](../models/CantonCall.md)**|  |
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[CallAccepted](../models/CallAccepted.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The outgoing transaction that carries the call. |  * X-Request-ID -  <br>  |
**400** | Unknown or missing type, a missing required payload field, or an invalid party id, blockchainId, or expiry. For &#x60;GENERIC_CANTON_CALL&#x60;: &#x60;payload.commands&#x60; is malformed or does not hold exactly one command; &#x60;actAs&#x60; is not the vault account\&#39;s party; &#x60;readAs&#x60; holds another party; &#x60;disclosedContracts&#x60; is malformed; a field Fireblocks sets was sent; &#x60;workflowId&#x60; is not empty; or a number is not finite or is too large to be sent as a JSON number (send it as a string). No transaction is created. |  * X-Request-ID -  <br>  |
**403** | Canton is not enabled for this workspace. This applies to every Canton call and the response has no body. For &#x60;GENERIC_CANTON_CALL&#x60;, the upstream Canton call service also answers 403 when generic calls are not enabled for the workspace. |  * X-Request-ID -  <br>  |
**404** | No Canton wallet for this vault account and blockchainId, or an unknown end investor for this tenant. For &#x60;GENERIC_CANTON_CALL&#x60;: the vault account does not exist in this workspace. No transaction is created. |  * X-Request-ID -  <br>  |
**409** | The target is not in a state this call can act on, or more than one candidate contract matched the wallet. For &#x60;GENERIC_CANTON_CALL&#x60;: the vault account has no Canton party on this blockchain. |  * X-Request-ID -  <br>  |
**501** | This call type is not yet available: DTCC_END_INVESTOR_INVITE_CANCEL, DTCC_ALLOW_LIST_ADD, DTCC_ALLOW_LIST_REMOVE. For &#x60;GENERIC_CANTON_CALL&#x60;: &#x60;CreateAndExerciseCommand&#x60; and &#x60;ExerciseByKeyCommand&#x60; |  * X-Request-ID -  <br>  |
**503** | For &#x60;GENERIC_CANTON_CALL&#x60;: the Canton service is temporarily unavailable. No transaction was created; retry later. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getCantonActiveContracts**
> ActiveContractsResponse getCantonActiveContracts(activeContractsRequest)

Reads the active contracts of a vault account\'s Canton wallet. The body mirrors Canton\'s `POST /v2/state/active-contracts` `eventFormat`, see https://cantonfoundation.mintlify.app/reference/json-api-reference/post-v2stateactive-contracts  - `filtersByParty` must hold exactly one key, and it must be the vault account\'s own Canton party. Get it from the vault\'s Canton deposit address. `filtersForAnyParty`, `activeAtOffset` and paging are not supported. - `cumulative` holds 1 to 20 filters. - Template and interface ids are in package-name form, `#package-name:Module:Entity`. - The read is at the current ledger end. No ledger offset, `hasMore` or page token is returned. - At most 1000 contracts, about 3 MiB in total, are returned. There is no paging yet. When more than 1000 contracts match, or the matching contracts are larger than about 3 MiB in total, the answer is 400: narrow the filter. - A filter that names a template or interface id the ledger does not know is a 400: check the ids. - `createArgument` is free-form and depends on the template.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, CantonApiGetCantonActiveContractsRequest, ActiveContractsResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: CantonApiGetCantonActiveContractsRequest = {
  // ActiveContractsRequest
  activeContractsRequest: param_value,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.canton.getCantonActiveContracts(body).then((res: FireblocksResponse<ActiveContractsResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **activeContractsRequest** | **[ActiveContractsRequest](../models/ActiveContractsRequest.md)**|  |
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[ActiveContractsResponse](../models/ActiveContractsResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The active contracts at the current ledger end. |  * X-Request-ID -  <br>  |
**400** | The request was rejected. This happens when the body is invalid, the filter names a party other than the vault account\&#39;s own, a filter names a template or interface id the ledger does not know, more than 1000 contracts match, or the matching contracts are larger than about 3 MiB in total. There is no paging yet: narrow the filter, or check the template and interface ids. |  * X-Request-ID -  <br>  |
**403** | Canton is not enabled for this workspace and the response has no body. The upstream Canton call service also answers 403 when generic calls are not enabled for the workspace. |  * X-Request-ID -  <br>  |
**404** | No Canton wallet for this vault account and blockchainId. |  * X-Request-ID -  <br>  |
**503** | The active contracts could not be read right now, because the Canton node or the upstream Canton service is unavailable. Retry later. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **respondToCantonOffer**
> OfferResponseAccepted respondToCantonOffer(offerResponse, )

Responds to an incoming Canton offer. Set `responseType` to one of the values in the offer transaction\'s `cantonDetails.offerResponse.availableResponses`.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, CantonApiRespondToCantonOfferRequest, OfferResponseAccepted } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: CantonApiRespondToCantonOfferRequest = {
  // OfferResponse
  offerResponse: param_value,
  // string | The Fireblocks transaction id of the incoming offer being answered.
  offerId: 5a1d8b0f-2c31-4c7e-9d0a-118e7b6c4a21,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.canton.respondToCantonOffer(body).then((res: FireblocksResponse<OfferResponseAccepted>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offerResponse** | **[OfferResponse](../models/OfferResponse.md)**|  |
 **offerId** | [**string**] | The Fireblocks transaction id of the incoming offer being answered. | defaults to undefined
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[OfferResponseAccepted](../models/OfferResponseAccepted.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The outgoing transaction that carries the response. Its on-chain outcome arrives by webhook as a status update on this transaction. |  * X-Request-ID -  <br>  |
**400** | Unknown or missing responseType, or a missing required payload field, or the response is not available to this workspace\&#39;s side of the offer (a sender sending accept/reject, a receiver sending withdraw) |  * X-Request-ID -  <br>  |
**404** | Unknown offer id for this tenant |  * X-Request-ID -  <br>  |
**409** | The offer cannot take this response now. An accept or reject: the offer is already answered, expired, or a response is in flight. ALLOCATION_WITHDRAW — which is sent AFTER the accept, on the same offer: the allocation is not ALLOCATED, because the accept has not settled yet, or it was already withdrawn or settled by the venue. The message names the state. |  * X-Request-ID -  <br>  |
**501** | This responseType is not yet available |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)


