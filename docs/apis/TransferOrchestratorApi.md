# TransferOrchestratorApi

All URIs are relative to https://developers.fireblocks.com/reference/

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancelBulkTransfer**](#cancelBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/cancel | Cancel a bulk transfer
[**createBulkTransfer**](#createBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers | Create a bulk transfer
[**deleteBulkTransfer**](#deleteBulkTransfer) | **DELETE** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Delete a draft bulk transfer
[**deleteInvalidTransferRequest**](#deleteInvalidTransferRequest) | **DELETE** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Delete an invalid transfer request
[**deleteTransferRequest**](#deleteTransferRequest) | **DELETE** /transfer_orchestrator/transfer_requests/{transferRequestId} | Delete a transfer request from a draft bulk transfer
[**getBulkTransfer**](#getBulkTransfer) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Get a bulk transfer
[**getBulkTransferAssets**](#getBulkTransferAssets) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/assets | List the assets of a bulk transfer
[**getBulkTransferBatches**](#getBulkTransferBatches) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/batches | List the batches of a bulk transfer
[**getBulkTransferRequests**](#getBulkTransferRequests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/transfer_requests | List the transfer requests of a bulk transfer
[**getBulkTransfers**](#getBulkTransfers) | **GET** /transfer_orchestrator/bulk_transfers | List bulk transfers
[**getInvalidBulkTransferRequests**](#getInvalidBulkTransferRequests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/invalid_transfer_requests | List invalid transfer requests of a bulk transfer
[**submitBulkTransfer**](#submitBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/submit | Submit a bulk transfer
[**updateBulkTransfer**](#updateBulkTransfer) | **PATCH** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Change the source of a draft bulk transfer
[**updateInvalidTransferRequest**](#updateInvalidTransferRequest) | **PATCH** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Fix an invalid transfer request
[**updateTransferRequest**](#updateTransferRequest) | **PATCH** /transfer_orchestrator/transfer_requests/{transferRequestId} | Update a transfer request
[**validateBulkTransfer**](#validateBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/validate | Validate a bulk transfer


# **cancelBulkTransfer**
> BulkTransfer cancelBulkTransfer()

Cancels a bulk transfer. Transfer requests not yet sent are canceled; batches already sent run to their final outcome. Returns 202 with the bulk transfer in phase CANCELING while sent batches are still in flight, otherwise 200 with it TERMINAL. Canceling a bulk transfer that is already canceling or terminal returns its current state. Poll the get endpoint for the final status. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiCancelBulkTransferRequest, BulkTransfer } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiCancelBulkTransferRequest = {
  // string | The ID of the bulk transfer to cancel.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.transferOrchestrator.cancelBulkTransfer(body).then((res: FireblocksResponse<BulkTransfer>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer to cancel. | defaults to undefined
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[BulkTransfer](../models/BulkTransfer.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The bulk transfer, already terminal |  * X-Request-ID -  <br>  |
**202** | The bulk transfer, still canceling |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **createBulkTransfer**
> BulkTransfer createBulkTransfer(createBulkTransferRequest)

Creates a bulk transfer from a declaration and its transfer request rows, sent in one JSON body. The bulk transfer is created as a draft; poll Get a bulk transfer for its validation result. Nonfatal row errors are retained as invalid rows in the draft. If row validation or the source prevents creation, or the request is invalid (including a missing, invalid or unsupported `schemaVersion`), the endpoint returns HTTP 400 and nothing is created. Reusing a `clientRequestId` with the same content returns the existing bulk transfer; reusing it with different content returns HTTP 409. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiCreateBulkTransferRequest, BulkTransfer } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiCreateBulkTransferRequest = {
  // CreateBulkTransferRequest
  createBulkTransferRequest: param_value,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.transferOrchestrator.createBulkTransfer(body).then((res: FireblocksResponse<BulkTransfer>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createBulkTransferRequest** | **[CreateBulkTransferRequest](../models/CreateBulkTransferRequest.md)**|  |
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[BulkTransfer](../models/BulkTransfer.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created bulk transfer |  * X-Request-ID -  <br>  |
**400** | Invalid request, unsupported row format version, or row or source validation failure that prevents creation. No bulk transfer is created. |  * X-Request-ID -  <br>  |
**409** | The &#x60;clientRequestId&#x60; was already used with different content. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **deleteBulkTransfer**
> deleteBulkTransfer()

Permanently deletes a bulk transfer in the DRAFT phase, together with its transfer requests. A bulk transfer past DRAFT cannot be deleted; cancel it instead. Deleting an already deleted bulk transfer returns 404. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiDeleteBulkTransferRequest } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiDeleteBulkTransferRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
};

fireblocks.transferOrchestrator.deleteBulkTransfer(body).then((res: FireblocksResponse<any>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The bulk transfer was deleted |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **deleteInvalidTransferRequest**
> deleteInvalidTransferRequest()

Removes one transfer request that failed validation from a draft bulk transfer. Invalid transfer requests never block validate or submit; deleting them is cleanup. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiDeleteInvalidTransferRequestRequest } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiDeleteInvalidTransferRequestRequest = {
  // string | The ID of the invalid transfer request, as returned by the invalid transfer requests list.
  transferRequestId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // number | The version of the invalid transfer request, as returned by the invalid transfer requests list. When sent and it does not match, the request fails with VERSION_MISMATCH. (optional)
  expectedVersion: 56,
};

fireblocks.transferOrchestrator.deleteInvalidTransferRequest(body).then((res: FireblocksResponse<any>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transferRequestId** | [**string**] | The ID of the invalid transfer request, as returned by the invalid transfer requests list. | defaults to undefined
 **expectedVersion** | [**number**] | The version of the invalid transfer request, as returned by the invalid transfer requests list. When sent and it does not match, the request fails with VERSION_MISMATCH. | (optional) defaults to undefined


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The invalid transfer request was removed |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **deleteTransferRequest**
> deleteTransferRequest()

Removes one valid transfer request from a bulk transfer in the DRAFT phase. The draft\'s validation result is cleared, so validate the bulk transfer again before submitting it. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiDeleteTransferRequestRequest } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiDeleteTransferRequestRequest = {
  // string | The ID of the transfer request to delete.
  transferRequestId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // number | The transfer request\'s current version. When provided, the delete fails with 409 if the transfer request has changed since. (optional)
  expectedVersion: 56,
};

fireblocks.transferOrchestrator.deleteTransferRequest(body).then((res: FireblocksResponse<any>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transferRequestId** | [**string**] | The ID of the transfer request to delete. | defaults to undefined
 **expectedVersion** | [**number**] | The transfer request\&#39;s current version. When provided, the delete fails with 409 if the transfer request has changed since. | (optional) defaults to undefined


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The transfer request was deleted. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getBulkTransfer**
> BulkTransfer getBulkTransfer()

Returns the current state of a bulk transfer: its live phase and status, counts, totals and latest validation run. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetBulkTransferRequest, BulkTransfer } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetBulkTransferRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
};

fireblocks.transferOrchestrator.getBulkTransfer(body).then((res: FireblocksResponse<BulkTransfer>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined


### Return type

**[BulkTransfer](../models/BulkTransfer.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The bulk transfer |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getBulkTransferAssets**
> ListBulkTransferAssetsResponse getBulkTransferAssets()

Returns the per-asset totals of a bulk transfer\'s valid transfer requests, ordered by USD value descending, then by asset ID. Assets without a USD value come last. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetBulkTransferAssetsRequest, ListBulkTransferAssetsResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetBulkTransferAssetsRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // number | Number of results per page. Maximum 100. Defaults to 100. (optional)
  pageSize: 56,
  // string | Cursor returned from the previous response (the `next` field) to fetch the next page. (optional)
  pageCursor: pageCursor_example,
};

fireblocks.transferOrchestrator.getBulkTransferAssets(body).then((res: FireblocksResponse<ListBulkTransferAssetsResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **pageSize** | [**number**] | Number of results per page. Maximum 100. Defaults to 100. | (optional) defaults to 100
 **pageCursor** | [**string**] | Cursor returned from the previous response (the &#x60;next&#x60; field) to fetch the next page. | (optional) defaults to undefined


### Return type

**[ListBulkTransferAssetsResponse](../models/ListBulkTransferAssetsResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of the bulk transfer\&#39;s assets |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getBulkTransferBatches**
> BulkTransferBatchesPagedResponse getBulkTransferBatches()

Returns a page of the bulk transfer\'s on-chain batches, ordered by batch position. Each batch is one transaction. Empty until the bulk transfer is submitted. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetBulkTransferBatchesRequest, BulkTransferBatchesPagedResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetBulkTransferBatchesRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | Case-insensitive prefix match on any member transfer request\'s destination. (optional)
  destinationPrefix: destinationPrefix_example,
  // string | Return only the batch with this ID. (optional)
  batchId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | Return only the batch with this transaction ID. (optional)
  transactionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // Array<TransferRequestStateFilter> | Return only the batches in one of these states. (optional)
  states: param_value,
  // number | Number of results per page. (optional)
  pageSize: 56,
  // string | The `next` value from the previous page. Omit to fetch the first page. Bound to the filters it was issued with. (optional)
  pageCursor: pageCursor_example,
};

fireblocks.transferOrchestrator.getBulkTransferBatches(body).then((res: FireblocksResponse<BulkTransferBatchesPagedResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **destinationPrefix** | [**string**] | Case-insensitive prefix match on any member transfer request\&#39;s destination. | (optional) defaults to undefined
 **batchId** | [**string**] | Return only the batch with this ID. | (optional) defaults to undefined
 **transactionId** | [**string**] | Return only the batch with this transaction ID. | (optional) defaults to undefined
 **states** | **Array&lt;TransferRequestStateFilter&gt;** | Return only the batches in one of these states. | (optional) defaults to undefined
 **pageSize** | [**number**] | Number of results per page. | (optional) defaults to 100
 **pageCursor** | [**string**] | The &#x60;next&#x60; value from the previous page. Omit to fetch the first page. Bound to the filters it was issued with. | (optional) defaults to undefined


### Return type

**[BulkTransferBatchesPagedResponse](../models/BulkTransferBatchesPagedResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of batches |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;bulkTransferId&#x60; is not a UUID, a query parameter is invalid, or &#x60;pageCursor&#x60; was not issued for these filters. |  * X-Request-ID -  <br>  |
**404** | The bulk transfer does not exist in this workspace. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getBulkTransferRequests**
> TransferRequestsPagedResponse getBulkTransferRequests()

Returns a page of the bulk transfer\'s valid transfer requests with their live state. Invalid rows are not included. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetBulkTransferRequestsRequest, TransferRequestsPagedResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetBulkTransferRequestsRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | Return only the transfer requests in this batch. (optional)
  batchId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // Array<TransferRequestStateFilter> | Return only the transfer requests in one of these states. Repeat the parameter for several states. (optional)
  states: param_value,
  // Array<string> | Return only the transfer requests for one of these assets. Exact, case-sensitive match. Repeat the parameter for several assets. (optional)
  assetIds: param_value,
  // string | Case-insensitive prefix match on the destination. (optional)
  destinationPrefix: destinationPrefix_example,
  // 'sourceRowNumber' | 'assetId' | Sort key. Defaults to source row order. (optional)
  sortBy: sortBy_example,
  // 'ASC' | 'DESC' | Sort direction for every sort key. Defaults to ascending. (optional)
  order: order_example,
  // number | Number of results per page. (optional)
  pageSize: 56,
  // string | The `next` value from the previous page. Omit to fetch the first page. Bound to the filters and sort it was issued with. (optional)
  pageCursor: pageCursor_example,
};

fireblocks.transferOrchestrator.getBulkTransferRequests(body).then((res: FireblocksResponse<TransferRequestsPagedResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **batchId** | [**string**] | Return only the transfer requests in this batch. | (optional) defaults to undefined
 **states** | **Array&lt;TransferRequestStateFilter&gt;** | Return only the transfer requests in one of these states. Repeat the parameter for several states. | (optional) defaults to undefined
 **assetIds** | **Array&lt;string&gt;** | Return only the transfer requests for one of these assets. Exact, case-sensitive match. Repeat the parameter for several assets. | (optional) defaults to undefined
 **destinationPrefix** | [**string**] | Case-insensitive prefix match on the destination. | (optional) defaults to undefined
 **sortBy** | [**&#39;sourceRowNumber&#39; | &#39;assetId&#39;**]**Array<&#39;sourceRowNumber&#39; &#124; &#39;assetId&#39;>** | Sort key. Defaults to source row order. | (optional) defaults to undefined
 **order** | [**&#39;ASC&#39; | &#39;DESC&#39;**]**Array<&#39;ASC&#39; &#124; &#39;DESC&#39;>** | Sort direction for every sort key. Defaults to ascending. | (optional) defaults to undefined
 **pageSize** | [**number**] | Number of results per page. | (optional) defaults to 100
 **pageCursor** | [**string**] | The &#x60;next&#x60; value from the previous page. Omit to fetch the first page. Bound to the filters and sort it was issued with. | (optional) defaults to undefined


### Return type

**[TransferRequestsPagedResponse](../models/TransferRequestsPagedResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of transfer requests |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;bulkTransferId&#x60; is not a UUID, a query parameter is invalid, or &#x60;pageCursor&#x60; was not issued for these filters. |  * X-Request-ID -  <br>  |
**404** | The bulk transfer does not exist in this workspace. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getBulkTransfers**
> BulkTransfersPagedResponse getBulkTransfers()

Returns a paginated list of the workspace\'s bulk transfers, newest first unless `sortBy`/`order` say otherwise. A `pageCursor` must be replayed with the same filters and sort it was issued with. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetBulkTransfersRequest, BulkTransfersPagedResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetBulkTransfersRequest = {
  // number | Number of results per page. (optional)
  pageSize: 50,
  // string | The `next` cursor from the previous page. Omit to fetch the first page. (optional)
  pageCursor: pageCursor_example,
  // Set<BulkTransferListStatusFilter> | Return only bulk transfers in any of these list statuses. (optional)
  statuses: param_value,
  // Set<BulkTransferListStatusFilter> | Exclude bulk transfers in any of these list statuses. A status cannot appear in both `statuses` and `excludeStatuses`. (optional)
  excludeStatuses: param_value,
  // string | Case-insensitive prefix match on the display name. (optional)
  displayNamePrefix: payroll,
  // 'createdAt' | 'displayName' | Sort field. Defaults to creation time. (optional)
  sortBy: sortBy_example,
  // 'ASC' | 'DESC' | Sort direction. Defaults to descending for creation time and ascending for display name. (optional)
  order: order_example,
};

fireblocks.transferOrchestrator.getBulkTransfers(body).then((res: FireblocksResponse<BulkTransfersPagedResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageSize** | [**number**] | Number of results per page. | (optional) defaults to 100
 **pageCursor** | [**string**] | The &#x60;next&#x60; cursor from the previous page. Omit to fetch the first page. | (optional) defaults to undefined
 **statuses** | **Set&lt;BulkTransferListStatusFilter&gt;** | Return only bulk transfers in any of these list statuses. | (optional) defaults to undefined
 **excludeStatuses** | **Set&lt;BulkTransferListStatusFilter&gt;** | Exclude bulk transfers in any of these list statuses. A status cannot appear in both &#x60;statuses&#x60; and &#x60;excludeStatuses&#x60;. | (optional) defaults to undefined
 **displayNamePrefix** | [**string**] | Case-insensitive prefix match on the display name. | (optional) defaults to undefined
 **sortBy** | [**&#39;createdAt&#39; | &#39;displayName&#39;**]**Array<&#39;createdAt&#39; &#124; &#39;displayName&#39;>** | Sort field. Defaults to creation time. | (optional) defaults to undefined
 **order** | [**&#39;ASC&#39; | &#39;DESC&#39;**]**Array<&#39;ASC&#39; &#124; &#39;DESC&#39;>** | Sort direction. Defaults to descending for creation time and ascending for display name. | (optional) defaults to undefined


### Return type

**[BulkTransfersPagedResponse](../models/BulkTransfersPagedResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of bulk transfers |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvalidBulkTransferRequests**
> InvalidTransferRequestsPagedResponse getInvalidBulkTransferRequests()

Returns the rows of a bulk transfer that failed validation, so they can be fixed or deleted. Endpoint Permissions: any workspace role.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiGetInvalidBulkTransferRequestsRequest, InvalidTransferRequestsPagedResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiGetInvalidBulkTransferRequestsRequest = {
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // Array<string> | Only return rows with one of these asset IDs. (optional)
  assetIds: param_value,
  // string | Case-insensitive prefix match on the destination. (optional)
  destinationPrefix: destinationPrefix_example,
  // 'sourceRowNumber' | 'assetId' | Field to sort by. (optional)
  sortBy: sortBy_example,
  // 'ASC' | 'DESC' | Sort direction. (optional)
  order: order_example,
  // number | Number of rows per page. (optional)
  pageSize: 56,
  // string | The `next` value of the previous page. (optional)
  pageCursor: pageCursor_example,
};

fireblocks.transferOrchestrator.getInvalidBulkTransferRequests(body).then((res: FireblocksResponse<InvalidTransferRequestsPagedResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **assetIds** | **Array&lt;string&gt;** | Only return rows with one of these asset IDs. | (optional) defaults to undefined
 **destinationPrefix** | [**string**] | Case-insensitive prefix match on the destination. | (optional) defaults to undefined
 **sortBy** | [**&#39;sourceRowNumber&#39; | &#39;assetId&#39;**]**Array<&#39;sourceRowNumber&#39; &#124; &#39;assetId&#39;>** | Field to sort by. | (optional) defaults to 'sourceRowNumber'
 **order** | [**&#39;ASC&#39; | &#39;DESC&#39;**]**Array<&#39;ASC&#39; &#124; &#39;DESC&#39;>** | Sort direction. | (optional) defaults to 'ASC'
 **pageSize** | [**number**] | Number of rows per page. | (optional) defaults to 100
 **pageCursor** | [**string**] | The &#x60;next&#x60; value of the previous page. | (optional) defaults to undefined


### Return type

**[InvalidTransferRequestsPagedResponse](../models/InvalidTransferRequestsPagedResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of invalid transfer requests |  * X-Request-ID -  <br>  |
**404** | The bulk transfer was not found. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **submitBulkTransfer**
> BulkTransfer submitBulkTransfer(submitBulkTransferRequest, )

Submits a draft bulk transfer for execution. `expectedSimulationId` must be the ID of the bulk transfer\'s latest completed validation run, and the bulk transfer must not have changed since that run. Only the user who created the bulk transfer can submit it. Execution continues asynchronously; poll Get a bulk transfer for its progress. Reusing a `clientRequestId` with the same `expectedSimulationId` returns the current bulk transfer; reusing it with a different one returns HTTP 409. An incompatible bulk transfer state or stale validation run also returns HTTP 409. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiSubmitBulkTransferRequest, BulkTransfer } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiSubmitBulkTransferRequest = {
  // SubmitBulkTransferRequest
  submitBulkTransferRequest: param_value,
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.transferOrchestrator.submitBulkTransfer(body).then((res: FireblocksResponse<BulkTransfer>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submitBulkTransferRequest** | **[SubmitBulkTransferRequest](../models/SubmitBulkTransferRequest.md)**|  |
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[BulkTransfer](../models/BulkTransfer.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | The submitted bulk transfer |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **updateBulkTransfer**
> BulkTransfer updateBulkTransfer(updateBulkTransferRequest, )

Replaces the source (vault account or wallet pool) of a bulk transfer in the DRAFT phase and returns the updated bulk transfer. Sending the current source is a no-op. A different source clears the simulation, so the bulk transfer must be validated again before submit, and bumps the version of every valid transfer request. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiUpdateBulkTransferRequest, BulkTransfer } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiUpdateBulkTransferRequest = {
  // UpdateBulkTransferRequest
  updateBulkTransferRequest: param_value,
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
};

fireblocks.transferOrchestrator.updateBulkTransfer(body).then((res: FireblocksResponse<BulkTransfer>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBulkTransferRequest** | **[UpdateBulkTransferRequest](../models/UpdateBulkTransferRequest.md)**|  |
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined


### Return type

**[BulkTransfer](../models/BulkTransfer.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated bulk transfer |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **updateInvalidTransferRequest**
> UpdateTransferRequestResponse updateInvalidTransferRequest(updateTransferRequestRequest, )

Edits one invalid row of a draft bulk transfer and validates it again. Omitted fields keep their current values. If the row now passes, it moves to the valid transfer requests with the same ID and the bulk transfer\'s validation run is cleared; edit it afterwards with the transfer request endpoint, as this one then returns 404 for it. If it still fails, it stays invalid with its new validation issues and the call still succeeds. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiUpdateInvalidTransferRequestRequest, UpdateTransferRequestResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiUpdateInvalidTransferRequestRequest = {
  // UpdateTransferRequestRequest
  updateTransferRequestRequest: param_value,
  // string | The ID of the invalid transfer request.
  transferRequestId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
};

fireblocks.transferOrchestrator.updateInvalidTransferRequest(body).then((res: FireblocksResponse<UpdateTransferRequestResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTransferRequestRequest** | **[UpdateTransferRequestRequest](../models/UpdateTransferRequestRequest.md)**|  |
 **transferRequestId** | [**string**] | The ID of the invalid transfer request. | defaults to undefined


### Return type

**[UpdateTransferRequestResponse](../models/UpdateTransferRequestResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The edited row, now valid or still invalid |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **updateTransferRequest**
> TransferRequest updateTransferRequest(updateTransferRequestRequest, )

Updates a valid transfer request of a draft bulk transfer. Fields that are not sent keep their current values, and the merged transfer request is validated again with the same rules as create. An update that would make the transfer request invalid is rejected and nothing is written. A successful update clears the bulk transfer\'s validation result, so validate the bulk transfer again before submitting it. The customer reference cannot be updated. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiUpdateTransferRequestRequest, TransferRequest } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiUpdateTransferRequestRequest = {
  // UpdateTransferRequestRequest
  updateTransferRequestRequest: param_value,
  // string | The ID of the transfer request.
  transferRequestId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
};

fireblocks.transferOrchestrator.updateTransferRequest(body).then((res: FireblocksResponse<TransferRequest>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateTransferRequestRequest** | **[UpdateTransferRequestRequest](../models/UpdateTransferRequestRequest.md)**|  |
 **transferRequestId** | [**string**] | The ID of the transfer request. | defaults to undefined


### Return type

**[TransferRequest](../models/TransferRequest.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated transfer request |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **validateBulkTransfer**
> BulkTransferSimulation validateBulkTransfer(validateBulkTransferRequest, )

Starts an asynchronous validation run on a DRAFT bulk transfer: a funds and fee check and a USD valuation. Poll the bulk transfer until `simulation.state` leaves `RUNNING`. If it is `COMPLETED`, pass `simulation.simulationId` to submit. If it is `FAILED` or `CANCELED`, resolve the cause and validate again. Endpoint Permissions: Owner, Admin, Signer, Non-Signing Admin, Editor. Only the user who created the bulk transfer can validate it.

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, TransferOrchestratorApiValidateBulkTransferRequest, BulkTransferSimulation } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: TransferOrchestratorApiValidateBulkTransferRequest = {
  // ValidateBulkTransferRequest
  validateBulkTransferRequest: param_value,
  // string | The ID of the bulk transfer.
  bulkTransferId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  // string | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. (optional)
  idempotencyKey: idempotencyKey_example,
};

fireblocks.transferOrchestrator.validateBulkTransfer(body).then((res: FireblocksResponse<BulkTransferSimulation>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validateBulkTransferRequest** | **[ValidateBulkTransferRequest](../models/ValidateBulkTransferRequest.md)**|  |
 **bulkTransferId** | [**string**] | The ID of the bulk transfer. | defaults to undefined
 **idempotencyKey** | [**string**] | A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | (optional) defaults to undefined


### Return type

**[BulkTransferSimulation](../models/BulkTransferSimulation.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Validation run started; the current run is returned on replay |  * Location -  <br>  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)


