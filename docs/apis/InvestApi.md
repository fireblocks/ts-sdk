# InvestApi

All URIs are relative to https://developers.fireblocks.com/reference/

Method | HTTP request | Description
------------- | ------------- | -------------
[**getInvestEligibility**](#getInvestEligibility) | **GET** /invest/eligibility | Get list of invest eligibility verdicts
[**getInvestPosition**](#getInvestPosition) | **GET** /invest/positions/{positionId} | Get an invest position
[**getInvestPositions**](#getInvestPositions) | **GET** /invest/positions | Get list of invest positions
[**getInvestProduct**](#getInvestProduct) | **GET** /invest/products/{productId} | Get an invest product
[**getInvestProductNav**](#getInvestProductNav) | **GET** /invest/products/{productId}/nav | Get the latest net asset value of an invest product
[**getInvestProducts**](#getInvestProducts) | **GET** /invest/products | Get list of invest products
[**getInvestProviders**](#getInvestProviders) | **GET** /invest/providers | Get list of invest providers


# **getInvestEligibility**
> InvestGetEligibilityResponse getInvestEligibility()

Returns the cached verdicts on whether the workspace, or a vault account, can hold a product. The verdicts are not refreshed by this call.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestEligibilityRequest, InvestGetEligibilityResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestEligibilityRequest = {
  // string | Opaque cursor from `next` or `prev` in a previous response. Keep the same filters when paging. (optional)
  pageCursor: pageCursor_example,
  // number | Maximum number of verdicts to return per page. (optional)
  pageSize: 56,
  // string | Only verdicts for this product. (optional)
  productId: productId_example,
  // string | Only verdicts for this vault address. (optional)
  vaultAddress: vaultAddress_example,
  // string | Only verdicts checked on this chain. (optional)
  baseAssetId: baseAssetId_example,
  // InvestEligibilityGranularity | Only verdicts of this granularity. (optional)
  granularity: param_value,
};

fireblocks.invest.getInvestEligibility(body).then((res: FireblocksResponse<InvestGetEligibilityResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | [**string**] | Opaque cursor from &#x60;next&#x60; or &#x60;prev&#x60; in a previous response. Keep the same filters when paging. | (optional) defaults to undefined
 **pageSize** | [**number**] | Maximum number of verdicts to return per page. | (optional) defaults to 100
 **productId** | [**string**] | Only verdicts for this product. | (optional) defaults to undefined
 **vaultAddress** | [**string**] | Only verdicts for this vault address. | (optional) defaults to undefined
 **baseAssetId** | [**string**] | Only verdicts checked on this chain. | (optional) defaults to undefined
 **granularity** | **InvestEligibilityGranularity** | Only verdicts of this granularity. | (optional) defaults to undefined


### Return type

**[InvestGetEligibilityResponse](../models/InvestGetEligibilityResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestPosition**
> InvestPosition getInvestPosition()

Returns one position.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestPositionRequest, InvestPosition } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestPositionRequest = {
  // string | Identifier of the position.
  positionId: positionId_example,
  // string | ISO 8601 time. Describes the position as it stood at that time instead of now. (optional)
  asOf: 2013-10-20T19:20:30+01:00,
};

fireblocks.invest.getInvestPosition(body).then((res: FireblocksResponse<InvestPosition>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **positionId** | [**string**] | Identifier of the position. | defaults to undefined
 **asOf** | [**string**] | ISO 8601 time. Describes the position as it stood at that time instead of now. | (optional) defaults to undefined


### Return type

**[InvestPosition](../models/InvestPosition.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: &#x60;asOf&#x60; is not a valid ISO 8601 time. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the position does not exist. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestPositions**
> InvestGetPositionsResponse getInvestPositions()

Returns the positions the workspace holds in invest products, with balance, value, cost basis and the orders behind each position.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestPositionsRequest, InvestGetPositionsResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestPositionsRequest = {
  // string | Cursor for the next or previous page of results. Send the `next` or `prev` value of the previous response, with the same filters and sort. (optional)
  pageCursor: pageCursor_example,
  // number | Number of items per page. (optional)
  pageSize: 56,
  // string | Only positions in this product. (optional)
  productId: productId_example,
  // string | ISO 8601 time. The balance, cost basis, realized profit and yield are rebuilt as they stood at that time, and `currentValue` uses the net asset value published at or before it. (optional)
  asOf: 2013-10-20T19:20:30+01:00,
  // string | Case-insensitive text matched against the product name and the vault account name. (optional)
  search: search_example,
  // boolean | When true, only positions with an order, a non-zero balance, or a non-zero unreconciled quantity. (optional)
  hasActivity: true,
  // 'lastActivityAt' | 'productName' | 'currentValue' | 'tokenBalance' | 'totalReturn' | 'providerName' | 'vaultAccountName' | 'nav' | 'status' | 'heldSettled' | Field to sort by. Positions with no value for the field sort last in both directions. `heldSettled` ranks positions that hold a non-zero balance and are SETTLED or FAILED above all others when `order` is DESC (below them when ASC). (optional)
  sortBy: sortBy_example,
  // 'ASC' | 'DESC' | Sort order. (optional)
  order: order_example,
};

fireblocks.invest.getInvestPositions(body).then((res: FireblocksResponse<InvestGetPositionsResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | [**string**] | Cursor for the next or previous page of results. Send the &#x60;next&#x60; or &#x60;prev&#x60; value of the previous response, with the same filters and sort. | (optional) defaults to undefined
 **pageSize** | [**number**] | Number of items per page. | (optional) defaults to 25
 **productId** | [**string**] | Only positions in this product. | (optional) defaults to undefined
 **asOf** | [**string**] | ISO 8601 time. The balance, cost basis, realized profit and yield are rebuilt as they stood at that time, and &#x60;currentValue&#x60; uses the net asset value published at or before it. | (optional) defaults to undefined
 **search** | [**string**] | Case-insensitive text matched against the product name and the vault account name. | (optional) defaults to undefined
 **hasActivity** | [**boolean**] | When true, only positions with an order, a non-zero balance, or a non-zero unreconciled quantity. | (optional) defaults to undefined
 **sortBy** | [**&#39;lastActivityAt&#39; | &#39;productName&#39; | &#39;currentValue&#39; | &#39;tokenBalance&#39; | &#39;totalReturn&#39; | &#39;providerName&#39; | &#39;vaultAccountName&#39; | &#39;nav&#39; | &#39;status&#39; | &#39;heldSettled&#39;**]**Array<&#39;lastActivityAt&#39; &#124; &#39;productName&#39; &#124; &#39;currentValue&#39; &#124; &#39;tokenBalance&#39; &#124; &#39;totalReturn&#39; &#124; &#39;providerName&#39; &#124; &#39;vaultAccountName&#39; &#124; &#39;nav&#39; &#124; &#39;status&#39; &#124; &#39;heldSettled&#39;>** | Field to sort by. Positions with no value for the field sort last in both directions. &#x60;heldSettled&#x60; ranks positions that hold a non-zero balance and are SETTLED or FAILED above all others when &#x60;order&#x60; is DESC (below them when ASC). | (optional) defaults to 'lastActivityAt'
 **order** | [**&#39;ASC&#39; | &#39;DESC&#39;**]**Array<&#39;ASC&#39; &#124; &#39;DESC&#39;>** | Sort order. | (optional) defaults to 'DESC'


### Return type

**[InvestGetPositionsResponse](../models/InvestGetPositionsResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestProduct**
> InvestProduct getInvestProduct()

Returns one product, including its regulatory disclosures.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestProductRequest, InvestProduct } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestProductRequest = {
  // string | Identifier of the product.
  productId: productId_example,
  // InvestPurchaseType | Selects the order ticket disclosures for this purchase type. Send SECONDARY for the instant trade order tickets. (optional)
  purchaseType: param_value,
};

fireblocks.invest.getInvestProduct(body).then((res: FireblocksResponse<InvestProduct>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | [**string**] | Identifier of the product. | defaults to undefined
 **purchaseType** | **InvestPurchaseType** | Selects the order ticket disclosures for this purchase type. Send SECONDARY for the instant trade order tickets. | (optional) defaults to undefined


### Return type

**[InvestProduct](../models/InvestProduct.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: the &#x60;purchaseType&#x60; query parameter is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the product does not exist, or is not offered to the workspace. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestProductNav**
> InvestProductPerformance getInvestProductNav()

Returns the latest net asset value and performance snapshot of a product.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestProductNavRequest, InvestProductPerformance } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestProductNavRequest = {
  // string | Identifier of the product.
  productId: productId_example,
};

fireblocks.invest.getInvestProductNav(body).then((res: FireblocksResponse<InvestProductPerformance>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | [**string**] | Identifier of the product. | defaults to undefined


### Return type

**[InvestProductPerformance](../models/InvestProductPerformance.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: no query parameters are accepted. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**404** | Not found: the product does not exist, is not offered to the workspace, or has no snapshot yet. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestProducts**
> InvestGetProductsResponse getInvestProducts()

Returns the tokenized product catalogue, including yield, performance, trading pairs and the workspace\'s eligibility. Products not offered in the workspace\'s country of incorporation are excluded. Products with trading pairs only on networks the workspace cannot use are also excluded, except that a testnet-only workspace can still see mainnet products and their trading pairs. These products cannot be traded by the workspace and return `eligibilityState: MAINNET_ONLY` and `customerEligible: false`.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestProductsRequest, InvestGetProductsResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestProductsRequest = {
  // string | Cursor for the next or previous page of results. Send the `next` or `prev` value of the previous response, with the same filters and sort. (optional)
  pageCursor: pageCursor_example,
  // number | Number of items per page. (optional)
  pageSize: 56,
  // Array<string> | Only products issued by these providers. Repeat the parameter to match several values. (optional)
  providerId: param_value,
  // Array<InvestAssetClass> | Only products of these asset classes. Repeat the parameter to match several values. (optional)
  assetClass: param_value,
  // Array<string> | Only products with an enabled BUY trading pair on these chains. Repeat the parameter to match several values. (optional)
  baseAssetId: param_value,
  // Array<string> | Only products with an enabled BUY trading pair that is paid in these assets. Repeat the parameter to match several values. (optional)
  paymentAssetId: param_value,
  // Array<InvestEligibilityState> | Only products in these eligibility states. Repeat the parameter to match several values. (optional)
  eligibilityState: param_value,
  // Array<'UNDER_10K' | 'FROM_10K' | 'FROM_100K' | 'FROM_1M'> | Only products whose minimum investment falls in these buckets. UNDER_10K is below 10,000 USD, FROM_10K up to 100,000, FROM_100K up to 1,000,000, and FROM_1M is 1,000,000 or more. Repeat the parameter to match several values. (optional)
  minimumInvestmentRange: param_value,
  // boolean | When true, only products the workspace is eligible for. (optional)
  eligibleOnly: true,
  // 'name' | 'eligibilityState' | 'minimumInvestment' | 'currentYield' | 'providerName' | 'subscriptionSettlement' | 'redemptionSettlement' | Field to sort by. Products with no value for the field sort last in both directions. (optional)
  sortBy: sortBy_example,
  // 'ASC' | 'DESC' | Sort order. If omitted, products are sorted in ascending order. (optional)
  order: order_example,
};

fireblocks.invest.getInvestProducts(body).then((res: FireblocksResponse<InvestGetProductsResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | [**string**] | Cursor for the next or previous page of results. Send the &#x60;next&#x60; or &#x60;prev&#x60; value of the previous response, with the same filters and sort. | (optional) defaults to undefined
 **pageSize** | [**number**] | Number of items per page. | (optional) defaults to 25
 **providerId** | **Array&lt;string&gt;** | Only products issued by these providers. Repeat the parameter to match several values. | (optional) defaults to undefined
 **assetClass** | **Array&lt;InvestAssetClass&gt;** | Only products of these asset classes. Repeat the parameter to match several values. | (optional) defaults to undefined
 **baseAssetId** | **Array&lt;string&gt;** | Only products with an enabled BUY trading pair on these chains. Repeat the parameter to match several values. | (optional) defaults to undefined
 **paymentAssetId** | **Array&lt;string&gt;** | Only products with an enabled BUY trading pair that is paid in these assets. Repeat the parameter to match several values. | (optional) defaults to undefined
 **eligibilityState** | **Array&lt;InvestEligibilityState&gt;** | Only products in these eligibility states. Repeat the parameter to match several values. | (optional) defaults to undefined
 **minimumInvestmentRange** | **Array<&#39;UNDER_10K&#39; &#124; &#39;FROM_10K&#39; &#124; &#39;FROM_100K&#39; &#124; &#39;FROM_1M&#39;>** | Only products whose minimum investment falls in these buckets. UNDER_10K is below 10,000 USD, FROM_10K up to 100,000, FROM_100K up to 1,000,000, and FROM_1M is 1,000,000 or more. Repeat the parameter to match several values. | (optional) defaults to undefined
 **eligibleOnly** | [**boolean**] | When true, only products the workspace is eligible for. | (optional) defaults to undefined
 **sortBy** | [**&#39;name&#39; | &#39;eligibilityState&#39; | &#39;minimumInvestment&#39; | &#39;currentYield&#39; | &#39;providerName&#39; | &#39;subscriptionSettlement&#39; | &#39;redemptionSettlement&#39;**]**Array<&#39;name&#39; &#124; &#39;eligibilityState&#39; &#124; &#39;minimumInvestment&#39; &#124; &#39;currentYield&#39; &#124; &#39;providerName&#39; &#124; &#39;subscriptionSettlement&#39; &#124; &#39;redemptionSettlement&#39;>** | Field to sort by. Products with no value for the field sort last in both directions. | (optional) defaults to 'name'
 **order** | [**&#39;ASC&#39; | &#39;DESC&#39;**]**Array<&#39;ASC&#39; &#124; &#39;DESC&#39;>** | Sort order. If omitted, products are sorted in ascending order. | (optional) defaults to 'ASC'


### Return type

**[InvestGetProductsResponse](../models/InvestGetProductsResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

# **getInvestProviders**
> InvestGetProvidersResponse getInvestProviders()

Returns the providers whose tokenized products are offered through Invest, with their onboarding and legal details.  The workspace must have accepted the Fireblocks Invest terms and conditions in the Fireblocks Console. Until it does, the request is refused with a 403 and error code 3149. 

### Example


```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from '@fireblocks/ts-sdk';
import type { FireblocksResponse, InvestApiGetInvestProvidersRequest, InvestGetProvidersResponse } from '@fireblocks/ts-sdk';

// Set the environment variables for authentication
process.env.FIREBLOCKS_BASE_PATH = BasePath.Sandbox; // or assign directly to "https://sandbox-api.fireblocks.io/v1"
process.env.FIREBLOCKS_API_KEY = "my-api-key";
process.env.FIREBLOCKS_SECRET_KEY = readFileSync("./fireblocks_secret.key", "utf8");

const fireblocks = new Fireblocks();

let body: InvestApiGetInvestProvidersRequest = {
  // string | Cursor for the next page of results. Send the `next` value from the previous response. (optional)
  pageCursor: pageCursor_example,
  // number | Number of items per page. (optional)
  pageSize: 56,
};

fireblocks.invest.getInvestProviders(body).then((res: FireblocksResponse<InvestGetProvidersResponse>) => {
  console.log('API called successfully. Returned data: ' + JSON.stringify(res, null, 2));
}).catch((error:any) => console.error(error));
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | [**string**] | Cursor for the next page of results. Send the &#x60;next&#x60; value from the previous response. | (optional) defaults to undefined
 **pageSize** | [**number**] | Number of items per page. | (optional) defaults to 25


### Return type

**[InvestGetProvidersResponse](../models/InvestGetProvidersResponse.md)**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * X-Request-ID -  <br>  |
**400** | Bad request: a query parameter or cursor is invalid. |  * X-Request-ID -  <br>  |
**403** | Forbidden: the feature is not enabled for the workspace, or the workspace has not accepted the Invest terms. |  * X-Request-ID -  <br>  |
**429** | Rate limit exceeded: slow down and retry later. |  * X-Request-ID -  <br>  |
**500** | Internal error while processing the request. |  * X-Request-ID -  <br>  |
**0** | Error Response |  * X-Request-ID -  <br>  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)


