# CantonBetaApi

All URIs are relative to https://developers.fireblocks.com/reference/

Method | HTTP request | Description
------------- | ------------- | -------------
[**getCantonActiveContracts**](#getCantonActiveContracts) | **POST** /operations/canton/active_contracts | Get active Canton contracts


# **getCantonActiveContracts**
> ActiveContractsResponse getCantonActiveContracts(activeContractsRequest)

Reads the active contracts of a vault account\'s Canton wallet. The body mirrors Canton\'s `POST /v2/state/active-contracts` `eventFormat`, see https://cantonfoundation.mintlify.app/reference/json-api-reference/post-v2stateactive-contracts  - `filtersByParty` must hold exactly one key, and it must be the vault account\'s own Canton party. Get it from the vault\'s Canton deposit address. `filtersForAnyParty`, `activeAtOffset` and paging are not supported. - `cumulative` holds 1 to 20 filters. - Template and interface ids are in package-name form, `#package-name:Module:Entity`. - The read is at the current ledger end. No ledger offset, `hasMore` or page token is returned. - At most 1000 contracts, about 3 MiB in total, are returned. There is no paging yet. When more than 1000 contracts match, or the matching contracts are larger than about 3 MiB in total, the answer is 400: narrow the filter. - A filter that names a template or interface id the ledger does not know is a 400: check the ids. - `createArgument` is free-form and depends on the template.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, CantonBetaApiGetCantonActiveContractsRequest, ActiveContractsResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: CantonBetaApiGetCantonActiveContractsRequest = {
  // ActiveContractsRequest
  activeContractsRequest: param_value,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.cantonBeta.getCantonActiveContracts(body).then((res: FireblocksResponse<ActiveContractsResponse>) => {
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


