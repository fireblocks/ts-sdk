# Official Fireblocks TypeScript SDK
[![npm version](https://badge.fury.io/js/@fireblocks%2Fts-sdk.svg)](https://badge.fury.io/js/@fireblocks%2Fts-sdk)

The Fireblocks SDK allows developers to seamlessly integrate with the Fireblocks platform and perform a variety of operations, including managing vault accounts and executing transactions securely.

For detailed API documentation please refer to the [Fireblocks API Reference](https://developers.fireblocks.com/reference/).

## Installation

To use the Fireblocks SDK, follow these steps:

Install the SDK using npm:

```shell
npm install @fireblocks/ts-sdk
```

## Versioning

This SDK follows [semantic versioning](https://semver.org), with one exception: operations in the `ea` (Early Availability, EA) lifecycle state. EA operations are not generally available and may not be accessible to all customers. They can change or break before they reach GA.

## Usage
### Initializing the SDK
You can initialize the Fireblocks SDK in two ways, either by setting environment variables or providing the parameters directly:

<p><strong>Using Environment Variables</strong><br>
You can initialize the SDK using environment variables from your .env file or by setting them programmatically:</p>

use bash commands to set environment variables:
```bash
export FIREBLOCKS_BASE_PATH="https://sandbox-api.fireblocks.io/v1"
export FIREBLOCKS_API_KEY="my-api-key"
export FIREBLOCKS_SECRET_KEY="my-secret-key"
```

execute the following code to initialize the Fireblocks SDK:
```typescript
import { Fireblocks } from "@fireblocks/ts-sdk";

// Create a Fireblocks API instance
const fireblocks = new Fireblocks();

```

<p><strong>Providing Local Variables</strong><br>
Alternatively, you can directly pass the required parameters when initializing the Fireblocks API instance:</p>

```typescript
import { readFileSync } from 'fs';
import { Fireblocks, BasePath } from "@fireblocks/ts-sdk";

const FIREBLOCKS_API_SECRET_PATH = "./fireblocks_secret.key";

// Initialize a Fireblocks API instance with local variables
const fireblocks = new Fireblocks({
    apiKey: "my-api-key",
    basePath: BasePath.Sandbox, // or assign directly to "https://sandbox-api.fireblocks.io/v1";
    secretKey: readFileSync(FIREBLOCKS_API_SECRET_PATH, "utf8"),
});
```


### Signing with an external key (AWS KMS)
If your RSA key is held in AWS KMS (or another service that never exports the private key), pass an `apiAuthJwtSigner` instead of `secretKey`. The two options are mutually exclusive, and when `apiAuthJwtSigner` is set the SDK does not read `FIREBLOCKS_SECRET_KEY`.

The SDK builds the JWT signing input and hands it to your signer as a `Uint8Array`. The signer must return the **raw** RSASSA-PKCS1-v1_5 SHA-256 signature (512 bytes for an RSA-4096 key). Never return an empty signature: the SDK rejects anything that is not 512 bytes, and signer errors are propagated to the caller.

KMS setup:
- Key spec `RSA_4096`, key usage `SIGN_VERIFY`.
- The application role needs only `kms:Sign` on the key.
- Call `Sign` with `MessageType: DIGEST` over a local SHA-256 of the message, and `SigningAlgorithm: RSASSA_PKCS1_V1_5_SHA_256`.

Creating the API user from an external key: the Console creates an API user from a CSR, and the CSR must be signed with the API user's private key. When that key is held in a KMS or HSM (AWS KMS, Google Cloud KMS, Azure Key Vault, and so on), the CSR has to be built from the key's public key and signed by that service. Upload it in the Console as usual, and use the API key you get back with the signer below.

```typescript
import { createHash } from "crypto";
import { KMSClient, SignCommand } from "@aws-sdk/client-kms";
import { Fireblocks, BasePath } from "@fireblocks/ts-sdk";

const kms = new KMSClient({});

const fireblocks = new Fireblocks({
    apiKey: "my-api-key",
    basePath: BasePath.Sandbox,
    apiAuthJwtSigner: async (message) => {
        const { Signature } = await kms.send(new SignCommand({
            KeyId: "arn:aws:kms:us-east-1:111122223333:key/my-key-id",
            Message: createHash("sha256").update(message).digest(),
            MessageType: "DIGEST",
            SigningAlgorithm: "RSASSA_PKCS1_V1_5_SHA_256",
        }));
        return Signature!;
    },
});
```

The signer is called once per request, so each request adds one KMS round trip. It may be called concurrently from parallel requests.



## Basic Api Examples
<p><strong>Creating a Vault Account</strong><br>
To create a new vault account, you can use the following function:</p>

```typescript
async function createVault() {
    try {
        const vault = await fireblocks.vaults.createVaultAccount({
            createVaultAccountRequest: {
                name: 'My First Vault Account',
                hiddenOnUI: false,
                autoFuel: false
            }
        });
        return vault;
    } catch (e) {
        console.log(e);
    }
}
```

<p><strong>Retrieving Vault Accounts</strong><br>
To get a list of vault accounts, you can use the following function:</p>

```typescript
async function getVaultPagedAccounts(limit) {
    try {
        const vaults = await fireblocks.vaults.getPagedVaultAccounts({
            limit
        });
        return vaults;
    } catch (e) {
        console.log(e);
    }
}

```

<p><strong>Creating a Transaction</strong><br>
To make a transaction between vault accounts, you can use the following function:</p>

```typescript
import { TransferPeerPathType } from "@fireblocks/ts-sdk";

async function createTransaction(assetId, amount, srcId, destId) {
    let payload = {
        assetId,
        amount,
        source: {
            type: TransferPeerPathType.VaultAccount,
            id: String(srcId)
        },
        destination: {
            type: TransferPeerPathType.VaultAccount,
            id: String(destId)
        },
        note: "Your first transaction!"
    };
    const result = await fireblocks.transactions.createTransaction({ transactionRequest: payload });
    console.log(JSON.stringify(result, null, 2));
}
```


## API Lifecycle Warnings

When you call an operation that is not generally available, the SDK logs a warning
naming the operation and its lifecycle state. The state is read from a response
header, so it is always current - it does not depend on the SDK version you have
installed.

```
Operation 'createTransaction' is in EA (Early Availability) and is not generally available. It may change or break before it reaches GA.
```

Deprecated operations report their sunset date, and the replacement and migration
guide when the API provides them.

An operation that has been closed answers `410 Gone` to most callers and logs nothing.
If your account still has temporary access to it, calls that are served log a warning
saying so.

Warnings are written with `console.warn`. To suppress them, set:

```shell
export FIREBLOCKS_SDK_SUPPRESS_LIFECYCLE_WARNING=1
```

> **If your production build strips `console` calls** - terser `drop_console`,
> Next.js `compiler.removeConsole`, esbuild `drop: ['console']` - these warnings are
> removed from the bundle along with them, and you will not see them.

## Documentation for API Endpoints

All URIs are relative to https://developers.fireblocks.com/reference/

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ApiUserApi* | [**createApiUser**](docs/apis/ApiUserApi.md#createApiUser) | **POST** /management/api_users | Create API Key
*ApiUserApi* | [**getApiUsers**](docs/apis/ApiUserApi.md#getApiUsers) | **GET** /management/api_users | Get API Keys
*ApiUserApi* | [**issueApiUserPairingToken**](docs/apis/ApiUserApi.md#issueApiUserPairingToken) | **POST** /management/api_users/{userId}/pairing_token | Issue API user pairing token
*ApprovalsApi* | [**approveApproval**](docs/apis/ApprovalsApi.md#approveApproval) | **POST** /approvals/{requestId}/approve | Approve an approval request
*ApprovalsApi* | [**createApprovalKey**](docs/apis/ApprovalsApi.md#createApprovalKey) | **POST** /management/api_users/{userId}/approval_keys | Register an approval key
*ApprovalsApi* | [**deleteApprovalKey**](docs/apis/ApprovalsApi.md#deleteApprovalKey) | **DELETE** /management/api_users/{userId}/approval_keys/{keyId} | Delete an approval key
*ApprovalsApi* | [**getApprovalById**](docs/apis/ApprovalsApi.md#getApprovalById) | **GET** /approvals/{requestId} | Get a single approval request
*ApprovalsApi* | [**getApprovalKeys**](docs/apis/ApprovalsApi.md#getApprovalKeys) | **GET** /management/api_users/{userId}/approval_keys | List approval keys
*ApprovalsApi* | [**getApprovals**](docs/apis/ApprovalsApi.md#getApprovals) | **GET** /approvals | List approval requests
*ApprovalsApi* | [**rejectApproval**](docs/apis/ApprovalsApi.md#rejectApproval) | **POST** /approvals/{requestId}/reject | Reject an approval request
*AuditLogsApi* | [**getAuditLogs**](docs/apis/AuditLogsApi.md#getAuditLogs) | **GET** /management/audit_logs | Get audit logs
*BlockchainLinkApi* | [**activateBlockchainLinkChain**](docs/apis/BlockchainLinkApi.md#activateBlockchainLinkChain) | **POST** /blockchain_link/blockchains/{blockchainId}/activate | Activate a blockchain (triggers activation workflow)
*BlockchainLinkApi* | [**createBlockchainLinkChain**](docs/apis/BlockchainLinkApi.md#createBlockchainLinkChain) | **POST** /blockchain_link/blockchains | Create a new blockchain
*BlockchainLinkApi* | [**deleteBlockchainLinkChain**](docs/apis/BlockchainLinkApi.md#deleteBlockchainLinkChain) | **DELETE** /blockchain_link/blockchains/{blockchainId} | Delete a blockchain
*BlockchainLinkApi* | [**getBlockchainLinkBillingInfo**](docs/apis/BlockchainLinkApi.md#getBlockchainLinkBillingInfo) | **GET** /blockchain_link/blockchains/billing_info | Get tenant billing info
*BlockchainLinkApi* | [**getBlockchainLinkChain**](docs/apis/BlockchainLinkApi.md#getBlockchainLinkChain) | **GET** /blockchain_link/blockchains/{blockchainId} | Get a blockchain by ID
*BlockchainLinkApi* | [**getBlockchainLinkTestWalletAddress**](docs/apis/BlockchainLinkApi.md#getBlockchainLinkTestWalletAddress) | **GET** /blockchain_link/blockchains/test_wallet_address | Get the test wallet address
*BlockchainLinkApi* | [**listBlockchainLinkChains**](docs/apis/BlockchainLinkApi.md#listBlockchainLinkChains) | **GET** /blockchain_link/blockchains | List blockchains with pagination and filtering
*BlockchainLinkApi* | [**triggerBlockchainLinkValidation**](docs/apis/BlockchainLinkApi.md#triggerBlockchainLinkValidation) | **POST** /blockchain_link/blockchains/{blockchainId}/validate | Trigger validation workflow
*BlockchainLinkApi* | [**updateBlockchainLinkChain**](docs/apis/BlockchainLinkApi.md#updateBlockchainLinkChain) | **PUT** /blockchain_link/blockchains/{blockchainId} | Update a blockchain
*BlockchainsAssetsApi* | [**getAsset**](docs/apis/BlockchainsAssetsApi.md#getAsset) | **GET** /assets/{id} | Get an asset
*BlockchainsAssetsApi* | [**getBlockchain**](docs/apis/BlockchainsAssetsApi.md#getBlockchain) | **GET** /blockchains/{id} | Get a Blockchain by ID
*BlockchainsAssetsApi* | [**getSupportedAssets**](docs/apis/BlockchainsAssetsApi.md#getSupportedAssets) | **GET** /supported_assets | List assets (Legacy)
*BlockchainsAssetsApi* | [**listAssets**](docs/apis/BlockchainsAssetsApi.md#listAssets) | **GET** /assets | List assets
*BlockchainsAssetsApi* | [**listBlockchains**](docs/apis/BlockchainsAssetsApi.md#listBlockchains) | **GET** /blockchains | List blockchains
*BlockchainsAssetsApi* | [**registerNewAsset**](docs/apis/BlockchainsAssetsApi.md#registerNewAsset) | **POST** /assets | Register an asset
*BlockchainsAssetsApi* | [**setAssetPrice**](docs/apis/BlockchainsAssetsApi.md#setAssetPrice) | **POST** /assets/prices/{id} | Set asset price
*BlockchainsAssetsApi* | [**updateAssetUserMetadata**](docs/apis/BlockchainsAssetsApi.md#updateAssetUserMetadata) | **PATCH** /assets/{id} | Update the user’s metadata for an asset
*CantonApi* | [**createCantonCall**](docs/apis/CantonApi.md#createCantonCall) | **POST** /operations/canton/calls | Make a Canton call
*CantonApi* | [**getCantonActiveContracts**](docs/apis/CantonApi.md#getCantonActiveContracts) | **POST** /operations/canton/active_contracts | Get active Canton contracts
*CantonApi* | [**respondToCantonOffer**](docs/apis/CantonApi.md#respondToCantonOffer) | **POST** /operations/canton/offers/{offerId}/responses | Answer an offer
*ComplianceApi* | [**activateArsConfig**](docs/apis/ComplianceApi.md#activateArsConfig) | **POST** /screening/ars/config/activate | Activate ARS (Address Registry Screening)
*ComplianceApi* | [**activateByorkConfig**](docs/apis/ComplianceApi.md#activateByorkConfig) | **POST** /screening/byork/config/activate | Activate BYORK Light
*ComplianceApi* | [**addAddressRegistryVaultOptOuts**](docs/apis/ComplianceApi.md#addAddressRegistryVaultOptOuts) | **POST** /address_registry/vaults | Add vault accounts to the address registry opt-out list
*ComplianceApi* | [**assignVaultsToLegalEntity**](docs/apis/ComplianceApi.md#assignVaultsToLegalEntity) | **POST** /legal_entities/{legalEntityId}/vaults | Assign vault accounts to a legal entity
*ComplianceApi* | [**createAddressRegistryProofOfOwnership**](docs/apis/ComplianceApi.md#createAddressRegistryProofOfOwnership) | **POST** /address_registry/proof_of_ownership_exports | Create a Proof of Ownership PDF for an address
*ComplianceApi* | [**createCounterpartyGroup**](docs/apis/ComplianceApi.md#createCounterpartyGroup) | **POST** /counterparty_groups | Create a counterparty group
*ComplianceApi* | [**deactivateArsConfig**](docs/apis/ComplianceApi.md#deactivateArsConfig) | **POST** /screening/ars/config/deactivate | Deactivate ARS (Address Registry Screening)
*ComplianceApi* | [**deactivateByorkConfig**](docs/apis/ComplianceApi.md#deactivateByorkConfig) | **POST** /screening/byork/config/deactivate | Deactivate BYORK Light
*ComplianceApi* | [**deleteCounterpartyGroup**](docs/apis/ComplianceApi.md#deleteCounterpartyGroup) | **DELETE** /counterparty_groups/{groupId} | Delete a counterparty group
*ComplianceApi* | [**deleteLegalEntity**](docs/apis/ComplianceApi.md#deleteLegalEntity) | **DELETE** /legal_entities/{legalEntityId} | Delete a legal entity
*ComplianceApi* | [**getAddressRegistryCustomerParticipationStatus**](docs/apis/ComplianceApi.md#getAddressRegistryCustomerParticipationStatus) | **GET** /address_registry/customer | Get your customer\&#39;s address registry default
*ComplianceApi* | [**getAddressRegistryTenantParticipationStatus**](docs/apis/ComplianceApi.md#getAddressRegistryTenantParticipationStatus) | **GET** /address_registry/tenant | Get address registry status for this workspace
*ComplianceApi* | [**getAddressRegistryVaultOptOut**](docs/apis/ComplianceApi.md#getAddressRegistryVaultOptOut) | **GET** /address_registry/vaults/{vaultAccountId} | Get whether a vault account is opted out of the address registry
*ComplianceApi* | [**getAmlPostScreeningPolicy**](docs/apis/ComplianceApi.md#getAmlPostScreeningPolicy) | **GET** /screening/aml/post_screening_policy | AML - View Post-Screening Policy
*ComplianceApi* | [**getAmlScreeningPolicy**](docs/apis/ComplianceApi.md#getAmlScreeningPolicy) | **GET** /screening/aml/screening_policy | AML - View Screening Policy
*ComplianceApi* | [**getByorkConfig**](docs/apis/ComplianceApi.md#getByorkConfig) | **GET** /screening/byork/config | Get BYORK Light configuration
*ComplianceApi* | [**getByorkVerdict**](docs/apis/ComplianceApi.md#getByorkVerdict) | **GET** /screening/byork/verdict | Get BYORK Light verdict
*ComplianceApi* | [**getCounterpartyGroup**](docs/apis/ComplianceApi.md#getCounterpartyGroup) | **GET** /counterparty_groups/{groupId} | Get a counterparty group
*ComplianceApi* | [**getLegalEntity**](docs/apis/ComplianceApi.md#getLegalEntity) | **GET** /legal_entities/{legalEntityId} | Get a legal entity
*ComplianceApi* | [**getLegalEntityForAddress**](docs/apis/ComplianceApi.md#getLegalEntityForAddress) | **GET** /address_registry/legal_entities/{address} | Look up legal entity by blockchain address
*ComplianceApi* | [**getPostScreeningPolicy**](docs/apis/ComplianceApi.md#getPostScreeningPolicy) | **GET** /screening/travel_rule/post_screening_policy | Travel Rule - View Post-Screening Policy
*ComplianceApi* | [**getScreeningFullDetails**](docs/apis/ComplianceApi.md#getScreeningFullDetails) | **GET** /screening/transaction/{txId} | Provides all the compliance details for the given screened transaction.
*ComplianceApi* | [**getScreeningPolicy**](docs/apis/ComplianceApi.md#getScreeningPolicy) | **GET** /screening/travel_rule/screening_policy | Travel Rule - View Screening Policy
*ComplianceApi* | [**listAddressRegistryVaultOptOuts**](docs/apis/ComplianceApi.md#listAddressRegistryVaultOptOuts) | **GET** /address_registry/vaults | List vault-level address registry opt-outs (paginated)
*ComplianceApi* | [**listCounterpartyGroups**](docs/apis/ComplianceApi.md#listCounterpartyGroups) | **GET** /counterparty_groups | List counterparty groups
*ComplianceApi* | [**listLegalEntities**](docs/apis/ComplianceApi.md#listLegalEntities) | **GET** /legal_entities | List legal entities (Paginated)
*ComplianceApi* | [**listVaultsForLegalEntity**](docs/apis/ComplianceApi.md#listVaultsForLegalEntity) | **GET** /legal_entities/{legalEntityId}/vaults | List vault accounts for a legal entity (Paginated)
*ComplianceApi* | [**optInAddressRegistryCustomer**](docs/apis/ComplianceApi.md#optInAddressRegistryCustomer) | **POST** /address_registry/customer | Opt your customer in to the address registry
*ComplianceApi* | [**optInAddressRegistryTenant**](docs/apis/ComplianceApi.md#optInAddressRegistryTenant) | **POST** /address_registry/tenant | Opt this workspace in to the address registry
*ComplianceApi* | [**optOutAddressRegistryCustomer**](docs/apis/ComplianceApi.md#optOutAddressRegistryCustomer) | **DELETE** /address_registry/customer | Opt your customer out of the address registry
*ComplianceApi* | [**optOutAddressRegistryTenant**](docs/apis/ComplianceApi.md#optOutAddressRegistryTenant) | **DELETE** /address_registry/tenant | Opt this workspace out of the address registry
*ComplianceApi* | [**registerLegalEntity**](docs/apis/ComplianceApi.md#registerLegalEntity) | **POST** /legal_entities | Register a new legal entity
*ComplianceApi* | [**removeAddressRegistryVaultOptOut**](docs/apis/ComplianceApi.md#removeAddressRegistryVaultOptOut) | **DELETE** /address_registry/vaults/{vaultAccountId} | Remove a single vault account from the address registry opt-out list
*ComplianceApi* | [**removeAllAddressRegistryVaultOptOuts**](docs/apis/ComplianceApi.md#removeAllAddressRegistryVaultOptOuts) | **DELETE** /address_registry/vaults | Remove all vault-level address registry opt-outs for the workspace
*ComplianceApi* | [**rescreenRejectedTransaction**](docs/apis/ComplianceApi.md#rescreenRejectedTransaction) | **POST** /screening/transaction/{txId}/rescreen | Rescreen a rejected transaction
*ComplianceApi* | [**retryRejectedTransactionBypassScreeningChecks**](docs/apis/ComplianceApi.md#retryRejectedTransactionBypassScreeningChecks) | **POST** /screening/transaction/{txId}/bypass_screening_policy | Bypass Screening Policy
*ComplianceApi* | [**setAmlVerdict**](docs/apis/ComplianceApi.md#setAmlVerdict) | **POST** /screening/aml/verdict/manual | Set AML Verdict (BYORK Super Light)
*ComplianceApi* | [**setByorkTimeouts**](docs/apis/ComplianceApi.md#setByorkTimeouts) | **PUT** /screening/byork/config/timeouts | Set BYORK Light timeouts
*ComplianceApi* | [**setByorkVerdict**](docs/apis/ComplianceApi.md#setByorkVerdict) | **POST** /screening/byork/verdict | Set BYORK Light verdict
*ComplianceApi* | [**updateAmlScreeningConfiguration**](docs/apis/ComplianceApi.md#updateAmlScreeningConfiguration) | **PUT** /screening/aml/policy_configuration | Update AML Configuration
*ComplianceApi* | [**updateCounterpartyGroup**](docs/apis/ComplianceApi.md#updateCounterpartyGroup) | **PATCH** /counterparty_groups/{groupId} | Update a counterparty group
*ComplianceApi* | [**updateLegalEntity**](docs/apis/ComplianceApi.md#updateLegalEntity) | **PUT** /legal_entities/{legalEntityId} | Update legal entity
*ComplianceApi* | [**updateScreeningConfiguration**](docs/apis/ComplianceApi.md#updateScreeningConfiguration) | **PUT** /screening/configurations | Tenant - Screening Configuration
*ComplianceApi* | [**updateTravelRuleConfig**](docs/apis/ComplianceApi.md#updateTravelRuleConfig) | **PUT** /screening/travel_rule/policy_configuration | Update Travel Rule Configuration
*ComplianceApi* | [**verifyAddressRegistryProofOfOwnership**](docs/apis/ComplianceApi.md#verifyAddressRegistryProofOfOwnership) | **POST** /address_registry/proof_of_ownership_exports/verify | Verify a Proof of Ownership export
*ComplianceOrchestratorApi* | [**getScreeningResult**](docs/apis/ComplianceOrchestratorApi.md#getScreeningResult) | **GET** /compliance/orchestrator/screenings/{screeningId} | Get a Compliance Orchestrator screening\&#39;s result
*ComplianceOrchestratorApi* | [**getWorkflow**](docs/apis/ComplianceOrchestratorApi.md#getWorkflow) | **GET** /compliance/orchestrator/workflows/{workflowId} | Get a Compliance Orchestrator workflow
*ComplianceOrchestratorApi* | [**triggerScreening**](docs/apis/ComplianceOrchestratorApi.md#triggerScreening) | **POST** /compliance/orchestrator/screenings | Trigger a Compliance Orchestrator screening
*ComplianceOrchestratorApi* | [**updateWorkflowStatus**](docs/apis/ComplianceOrchestratorApi.md#updateWorkflowStatus) | **PATCH** /compliance/orchestrator/workflows/{workflowId}/status | Update a Compliance Orchestrator workflow\&#39;s status
*ComplianceScreeningConfigurationApi* | [**getAmlScreeningConfiguration**](docs/apis/ComplianceScreeningConfigurationApi.md#getAmlScreeningConfiguration) | **GET** /screening/aml/policy_configuration | Get AML Screening Policy Configuration
*ComplianceScreeningConfigurationApi* | [**getScreeningConfiguration**](docs/apis/ComplianceScreeningConfigurationApi.md#getScreeningConfiguration) | **GET** /screening/travel_rule/policy_configuration | Get Travel Rule Screening Policy Configuration
*ConnectedAccountsApi* | [**addConnectedAccount**](docs/apis/ConnectedAccountsApi.md#addConnectedAccount) | **POST** /connected_accounts | Add a connected account
*ConnectedAccountsApi* | [**disconnectConnectedAccount**](docs/apis/ConnectedAccountsApi.md#disconnectConnectedAccount) | **DELETE** /connected_accounts/{accountId} | Disconnect connected account
*ConnectedAccountsApi* | [**getConnectedAccount**](docs/apis/ConnectedAccountsApi.md#getConnectedAccount) | **GET** /connected_accounts/{accountId} | Get connected account
*ConnectedAccountsApi* | [**getConnectedAccountAllowlist**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountAllowlist) | **GET** /connected_accounts/{accountId}/allowlist | Get allowlist for connected account
*ConnectedAccountsApi* | [**getConnectedAccountAllowlistEntry**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountAllowlistEntry) | **GET** /connected_accounts/{accountId}/allowlist/{allowlistId} | Get a single allowlist entry for a connected account
*ConnectedAccountsApi* | [**getConnectedAccountBalances**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountBalances) | **GET** /connected_accounts/{accountId}/balances | Get balances for an account
*ConnectedAccountsApi* | [**getConnectedAccountRates**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountRates) | **GET** /connected_accounts/{accountId}/rates | Get exchange rates for an account
*ConnectedAccountsApi* | [**getConnectedAccountTradingPairs**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountTradingPairs) | **GET** /connected_accounts/{accountId}/manifest/capabilities/trading/pairs | Get supported trading pairs for an account
*ConnectedAccountsApi* | [**getConnectedAccounts**](docs/apis/ConnectedAccountsApi.md#getConnectedAccounts) | **GET** /connected_accounts | Get connected accounts
*ConnectedAccountsApi* | [**getConnectedAccountsCredentialsPublicKey**](docs/apis/ConnectedAccountsApi.md#getConnectedAccountsCredentialsPublicKey) | **GET** /connected_accounts/credentials/public_key | Get public key to encrypt connected account credentials
*ConnectedAccountsApi* | [**renameConnectedAccount**](docs/apis/ConnectedAccountsApi.md#renameConnectedAccount) | **POST** /connected_accounts/{accountId}/rename | Rename Connected Account
*ConnectedAccountsApi* | [**syncConnectedAccountAllowlist**](docs/apis/ConnectedAccountsApi.md#syncConnectedAccountAllowlist) | **POST** /connected_accounts/{accountId}/allowlist/sync | Sync allowlist for connected account
*ConnectedAccountsApi* | [**updateConnectedAccountCredentials**](docs/apis/ConnectedAccountsApi.md#updateConnectedAccountCredentials) | **POST** /connected_accounts/{accountId}/credentials | Update connected account credentials
*ConsoleUserApi* | [**createConsoleUser**](docs/apis/ConsoleUserApi.md#createConsoleUser) | **POST** /management/users | Create console user
*ConsoleUserApi* | [**deleteConsoleUser**](docs/apis/ConsoleUserApi.md#deleteConsoleUser) | **DELETE** /management/users/{id} | Request deletion of a console user
*ConsoleUserApi* | [**getConsoleUsers**](docs/apis/ConsoleUserApi.md#getConsoleUsers) | **GET** /management/users | Get console users
*ContactsApi* | [**getContacts**](docs/apis/ContactsApi.md#getContacts) | **GET** /contacts | List contacts
*ContractInteractionsApi* | [**decodeContractData**](docs/apis/ContractInteractionsApi.md#decodeContractData) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log
*ContractInteractionsApi* | [**getContractAddress**](docs/apis/ContractInteractionsApi.md#getContractAddress) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash} | Get contract address by transaction hash
*ContractInteractionsApi* | [**getDeployedContractAbi**](docs/apis/ContractInteractionsApi.md#getDeployedContractAbi) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions | Return deployed contract\&#39;s ABI
*ContractInteractionsApi* | [**getTransactionReceipt**](docs/apis/ContractInteractionsApi.md#getTransactionReceipt) | **GET** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash}/receipt | Get transaction receipt
*ContractInteractionsApi* | [**readCallFunction**](docs/apis/ContractInteractionsApi.md#readCallFunction) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/read | Call a read function on a deployed contract
*ContractInteractionsApi* | [**writeCallFunction**](docs/apis/ContractInteractionsApi.md#writeCallFunction) | **POST** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/write | Call a write function on a deployed contract
*ContractTemplatesApi* | [**deleteContractTemplateById**](docs/apis/ContractTemplatesApi.md#deleteContractTemplateById) | **DELETE** /tokenization/templates/{contractTemplateId} | Delete a contract template by id
*ContractTemplatesApi* | [**deployContract**](docs/apis/ContractTemplatesApi.md#deployContract) | **POST** /tokenization/templates/{contractTemplateId}/deploy | Deploy contract
*ContractTemplatesApi* | [**getConstructorByContractTemplateId**](docs/apis/ContractTemplatesApi.md#getConstructorByContractTemplateId) | **GET** /tokenization/templates/{contractTemplateId}/constructor | Return contract template\&#39;s constructor
*ContractTemplatesApi* | [**getContractTemplateById**](docs/apis/ContractTemplatesApi.md#getContractTemplateById) | **GET** /tokenization/templates/{contractTemplateId} | Return contract template by id
*ContractTemplatesApi* | [**getContractTemplates**](docs/apis/ContractTemplatesApi.md#getContractTemplates) | **GET** /tokenization/templates | List all contract templates
*ContractTemplatesApi* | [**getFunctionAbiByContractTemplateId**](docs/apis/ContractTemplatesApi.md#getFunctionAbiByContractTemplateId) | **GET** /tokenization/templates/{contractTemplateId}/function | Return contract template\&#39;s function
*ContractTemplatesApi* | [**getSupportedBlockchainsByTemplateId**](docs/apis/ContractTemplatesApi.md#getSupportedBlockchainsByTemplateId) | **GET** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template
*ContractTemplatesApi* | [**uploadContractTemplate**](docs/apis/ContractTemplatesApi.md#uploadContractTemplate) | **POST** /tokenization/templates | Upload contract template
*ContractsApi* | [**addContractAsset**](docs/apis/ContractsApi.md#addContractAsset) | **POST** /contracts/{contractId}/{assetId} | Add an asset to a whitelisted contract
*ContractsApi* | [**createContract**](docs/apis/ContractsApi.md#createContract) | **POST** /contracts | Add a contract
*ContractsApi* | [**deleteContract**](docs/apis/ContractsApi.md#deleteContract) | **DELETE** /contracts/{contractId} | Delete a contract
*ContractsApi* | [**deleteContractAsset**](docs/apis/ContractsApi.md#deleteContractAsset) | **DELETE** /contracts/{contractId}/{assetId} | Delete an asset from a whitelisted contract
*ContractsApi* | [**getContract**](docs/apis/ContractsApi.md#getContract) | **GET** /contracts/{contractId} | Find a Specific Whitelisted Contract
*ContractsApi* | [**getContractAsset**](docs/apis/ContractsApi.md#getContractAsset) | **GET** /contracts/{contractId}/{assetId} | Find a whitelisted contract\&#39;s asset
*ContractsApi* | [**getContracts**](docs/apis/ContractsApi.md#getContracts) | **GET** /contracts | List Whitelisted Contracts
*CosignersApi* | [**addCosigner**](docs/apis/CosignersApi.md#addCosigner) | **POST** /cosigners | Add cosigner
*CosignersApi* | [**getCosigner**](docs/apis/CosignersApi.md#getCosigner) | **GET** /cosigners/{cosignerId} | Get cosigner
*CosignersApi* | [**getCosignerApiUser**](docs/apis/CosignersApi.md#getCosignerApiUser) | **GET** /cosigners/{cosignerId}/api_users/{apiUserId} | Get API user
*CosignersApi* | [**getCosignerApiUserRequestStatus**](docs/apis/CosignersApi.md#getCosignerApiUserRequestStatus) | **GET** /cosigners/{cosignerId}/api_users/{apiUserId}/{requestId} | Get API user request status
*CosignersApi* | [**getCosignerApiUsers**](docs/apis/CosignersApi.md#getCosignerApiUsers) | **GET** /cosigners/{cosignerId}/api_users | Get all API users
*CosignersApi* | [**getCosignerVersion**](docs/apis/CosignersApi.md#getCosignerVersion) | **GET** /cosigners/{cosignerId}/version | Get cosigner version
*CosignersApi* | [**getCosigners**](docs/apis/CosignersApi.md#getCosigners) | **GET** /cosigners | Get all cosigners
*CosignersApi* | [**pairCosignerApiUser**](docs/apis/CosignersApi.md#pairCosignerApiUser) | **PUT** /cosigners/{cosignerId}/api_users/{apiUserId} | Pair API user
*CosignersApi* | [**renameCosigner**](docs/apis/CosignersApi.md#renameCosigner) | **PATCH** /cosigners/{cosignerId} | Rename cosigner
*CosignersApi* | [**unpairCosignerApiUser**](docs/apis/CosignersApi.md#unpairCosignerApiUser) | **DELETE** /cosigners/{cosignerId}/api_users/{apiUserId} | Unpair API user
*CosignersApi* | [**updateCosignerApiUserCallbackHandler**](docs/apis/CosignersApi.md#updateCosignerApiUserCallbackHandler) | **PATCH** /cosigners/{cosignerId}/api_users/{apiUserId} | Update API user callback handler
*DeployedContractsApi* | [**addContractABI**](docs/apis/DeployedContractsApi.md#addContractABI) | **POST** /tokenization/contracts/abi | Save contract ABI
*DeployedContractsApi* | [**fetchContractAbi**](docs/apis/DeployedContractsApi.md#fetchContractAbi) | **POST** /tokenization/contracts/fetch_abi | Fetch the contract ABI
*DeployedContractsApi* | [**getDeployedContractByAddress**](docs/apis/DeployedContractsApi.md#getDeployedContractByAddress) | **GET** /tokenization/contracts/{assetId}/{contractAddress} | Return deployed contract data
*DeployedContractsApi* | [**getDeployedContractById**](docs/apis/DeployedContractsApi.md#getDeployedContractById) | **GET** /tokenization/contracts/{id} | Return deployed contract data by id
*DeployedContractsApi* | [**getDeployedContracts**](docs/apis/DeployedContractsApi.md#getDeployedContracts) | **GET** /tokenization/contracts | List deployed contracts data
*EarnApi* | [**approveTermsOfService**](docs/apis/EarnApi.md#approveTermsOfService) | **POST** /earn/providers/approve_terms_of_service | Approve earn provider terms of service
*EarnApi* | [**createEarnAction**](docs/apis/EarnApi.md#createEarnAction) | **POST** /earn/actions | Create and execute a lending action (deposit or withdraw)
*EarnApi* | [**getEarnAction**](docs/apis/EarnApi.md#getEarnAction) | **GET** /earn/actions/{id} | Get a single earn lending action
*EarnApi* | [**getEarnActions**](docs/apis/EarnApi.md#getEarnActions) | **GET** /earn/actions | List earn lending actions
*EarnApi* | [**getEarnOpportunities**](docs/apis/EarnApi.md#getEarnOpportunities) | **GET** /earn/opportunities | Get list of earn opportunities
*EarnApi* | [**getEarnPositions**](docs/apis/EarnApi.md#getEarnPositions) | **GET** /earn/positions | Get list of earn positions
*EarnApi* | [**getEarnProviders**](docs/apis/EarnApi.md#getEarnProviders) | **GET** /earn/providers | Get list of earn providers
*EmbeddedWalletsApi* | [**addEmbeddedWalletAsset**](docs/apis/EmbeddedWalletsApi.md#addEmbeddedWalletAsset) | **POST** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Add asset to account
*EmbeddedWalletsApi* | [**assignEmbeddedWallet**](docs/apis/EmbeddedWalletsApi.md#assignEmbeddedWallet) | **POST** /ncw/wallets/{walletId}/assign | Assign a wallet
*EmbeddedWalletsApi* | [**createEmbeddedWallet**](docs/apis/EmbeddedWalletsApi.md#createEmbeddedWallet) | **POST** /ncw/wallets | Create a new wallet
*EmbeddedWalletsApi* | [**createEmbeddedWalletAccount**](docs/apis/EmbeddedWalletsApi.md#createEmbeddedWalletAccount) | **POST** /ncw/wallets/{walletId}/accounts | Create a new account
*EmbeddedWalletsApi* | [**getEmbeddedWallet**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWallet) | **GET** /ncw/wallets/{walletId} | Get a wallet
*EmbeddedWalletsApi* | [**getEmbeddedWalletAccount**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletAccount) | **GET** /ncw/wallets/{walletId}/accounts/{accountId} | Get a account
*EmbeddedWalletsApi* | [**getEmbeddedWalletAddresses**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletAddresses) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/addresses | Retrieve asset addresses
*EmbeddedWalletsApi* | [**getEmbeddedWalletAsset**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletAsset) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Retrieve asset
*EmbeddedWalletsApi* | [**getEmbeddedWalletAssetBalance**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletAssetBalance) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Retrieve asset balance
*EmbeddedWalletsApi* | [**getEmbeddedWalletAssets**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletAssets) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets | Retrieve assets
*EmbeddedWalletsApi* | [**getEmbeddedWalletDevice**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletDevice) | **GET** /ncw/wallets/{walletId}/devices/{deviceId} | Get Embedded Wallet Device
*EmbeddedWalletsApi* | [**getEmbeddedWalletDeviceSetupState**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletDeviceSetupState) | **GET** /ncw/wallets/{walletId}/devices/{deviceId}/setup_status | Get device key setup state
*EmbeddedWalletsApi* | [**getEmbeddedWalletDevicesPaginated**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletDevicesPaginated) | **GET** /ncw/wallets/{walletId}/devices_paginated | Get registered devices - paginated
*EmbeddedWalletsApi* | [**getEmbeddedWalletLatestBackup**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletLatestBackup) | **GET** /ncw/wallets/{walletId}/backup/latest | Get wallet Latest Backup details
*EmbeddedWalletsApi* | [**getEmbeddedWalletPublicKeyInfoForAddress**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletPublicKeyInfoForAddress) | **GET** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
*EmbeddedWalletsApi* | [**getEmbeddedWalletSetupStatus**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletSetupStatus) | **GET** /ncw/wallets/{walletId}/setup_status | Get wallet key setup state
*EmbeddedWalletsApi* | [**getEmbeddedWalletSupportedAssets**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWalletSupportedAssets) | **GET** /ncw/wallets/supported_assets | Retrieve supported assets
*EmbeddedWalletsApi* | [**getEmbeddedWallets**](docs/apis/EmbeddedWalletsApi.md#getEmbeddedWallets) | **GET** /ncw/wallets | List wallets
*EmbeddedWalletsApi* | [**getPublicKeyInfoForAddressNcw**](docs/apis/EmbeddedWalletsApi.md#getPublicKeyInfoForAddressNcw) | **GET** /ncw/{walletId}/accounts/{accountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
*EmbeddedWalletsApi* | [**getPublicKeyInfoNcw**](docs/apis/EmbeddedWalletsApi.md#getPublicKeyInfoNcw) | **GET** /ncw/wallets/{walletId}/public_key_info | Get the public key for a derivation path
*EmbeddedWalletsApi* | [**refreshEmbeddedWalletAssetBalance**](docs/apis/EmbeddedWalletsApi.md#refreshEmbeddedWalletAssetBalance) | **PUT** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Refresh asset balance
*EmbeddedWalletsApi* | [**updateEmbeddedWalletDeviceStatus**](docs/apis/EmbeddedWalletsApi.md#updateEmbeddedWalletDeviceStatus) | **PATCH** /ncw/wallets/{walletId}/devices/{deviceId}/status | Update device status
*EmbeddedWalletsApi* | [**updateEmbeddedWalletStatus**](docs/apis/EmbeddedWalletsApi.md#updateEmbeddedWalletStatus) | **PATCH** /ncw/wallets/{walletId}/status | Update wallet status
*ExchangeAccountsApi* | [**addExchangeAccount**](docs/apis/ExchangeAccountsApi.md#addExchangeAccount) | **POST** /exchange_accounts | Add an exchange account
*ExchangeAccountsApi* | [**convertAssets**](docs/apis/ExchangeAccountsApi.md#convertAssets) | **POST** /exchange_accounts/{exchangeAccountId}/convert | Convert exchange account funds
*ExchangeAccountsApi* | [**getExchangeAccount**](docs/apis/ExchangeAccountsApi.md#getExchangeAccount) | **GET** /exchange_accounts/{exchangeAccountId} | Get a specific exchange account
*ExchangeAccountsApi* | [**getExchangeAccountAsset**](docs/apis/ExchangeAccountsApi.md#getExchangeAccountAsset) | **GET** /exchange_accounts/{exchangeAccountId}/{assetId} | Get an asset for an exchange account
*ExchangeAccountsApi* | [**getExchangeAccountsCredentialsPublicKey**](docs/apis/ExchangeAccountsApi.md#getExchangeAccountsCredentialsPublicKey) | **GET** /exchange_accounts/credentials_public_key | Get public key to encrypt exchange credentials
*ExchangeAccountsApi* | [**getPagedExchangeAccounts**](docs/apis/ExchangeAccountsApi.md#getPagedExchangeAccounts) | **GET** /exchange_accounts/paged | List connected exchange accounts
*ExchangeAccountsApi* | [**internalTransfer**](docs/apis/ExchangeAccountsApi.md#internalTransfer) | **POST** /exchange_accounts/{exchangeAccountId}/internal_transfer | Internal transfer for exchange accounts
*ExternalWalletsApi* | [**addAssetToExternalWallet**](docs/apis/ExternalWalletsApi.md#addAssetToExternalWallet) | **POST** /external_wallets/{walletId}/{assetId} | Add an asset to an external wallet.
*ExternalWalletsApi* | [**createExternalWallet**](docs/apis/ExternalWalletsApi.md#createExternalWallet) | **POST** /external_wallets | Create an external wallet
*ExternalWalletsApi* | [**deleteExternalWallet**](docs/apis/ExternalWalletsApi.md#deleteExternalWallet) | **DELETE** /external_wallets/{walletId} | Delete an external wallet
*ExternalWalletsApi* | [**getExternalWallet**](docs/apis/ExternalWalletsApi.md#getExternalWallet) | **GET** /external_wallets/{walletId} | Find an external wallet
*ExternalWalletsApi* | [**getExternalWalletAsset**](docs/apis/ExternalWalletsApi.md#getExternalWalletAsset) | **GET** /external_wallets/{walletId}/{assetId} | Get an asset from an external wallet
*ExternalWalletsApi* | [**getExternalWallets**](docs/apis/ExternalWalletsApi.md#getExternalWallets) | **GET** /external_wallets | List external wallets
*ExternalWalletsApi* | [**removeAssetFromExternalWallet**](docs/apis/ExternalWalletsApi.md#removeAssetFromExternalWallet) | **DELETE** /external_wallets/{walletId}/{assetId} | Delete an asset from an external wallet
*ExternalWalletsApi* | [**setExternalWalletCustomerRefId**](docs/apis/ExternalWalletsApi.md#setExternalWalletCustomerRefId) | **POST** /external_wallets/{walletId}/set_customer_ref_id | Set an AML customer reference ID for an external wallet
*FiatAccountsApi* | [**depositFundsFromLinkedDDA**](docs/apis/FiatAccountsApi.md#depositFundsFromLinkedDDA) | **POST** /fiat_accounts/{accountId}/deposit_from_linked_dda | Deposit funds from DDA
*FiatAccountsApi* | [**getFiatAccount**](docs/apis/FiatAccountsApi.md#getFiatAccount) | **GET** /fiat_accounts/{accountId} | Find a specific fiat account
*FiatAccountsApi* | [**getFiatAccounts**](docs/apis/FiatAccountsApi.md#getFiatAccounts) | **GET** /fiat_accounts | List fiat accounts
*FiatAccountsApi* | [**redeemFundsToLinkedDDA**](docs/apis/FiatAccountsApi.md#redeemFundsToLinkedDDA) | **POST** /fiat_accounts/{accountId}/redeem_to_linked_dda | Redeem funds to DDA
*GasStationsApi* | [**getGasStationByAssetId**](docs/apis/GasStationsApi.md#getGasStationByAssetId) | **GET** /gas_station/{assetId} | Get gas station settings by asset
*GasStationsApi* | [**getGasStationInfo**](docs/apis/GasStationsApi.md#getGasStationInfo) | **GET** /gas_station | Get gas station settings
*GasStationsApi* | [**updateGasStationConfiguration**](docs/apis/GasStationsApi.md#updateGasStationConfiguration) | **PUT** /gas_station/configuration | Edit gas station settings
*GasStationsApi* | [**updateGasStationConfigurationByAssetId**](docs/apis/GasStationsApi.md#updateGasStationConfigurationByAssetId) | **PUT** /gas_station/configuration/{assetId} | Edit gas station settings for an asset
*GenieApi* | [**createGenieSession**](docs/apis/GenieApi.md#createGenieSession) | **POST** /genie/sessions | Create a Genie session
*GenieApi* | [**sendGenieMessage**](docs/apis/GenieApi.md#sendGenieMessage) | **POST** /genie/sessions/{sessionId}/messages | Send a message to a Genie session
*InternalWalletsApi* | [**createInternalWallet**](docs/apis/InternalWalletsApi.md#createInternalWallet) | **POST** /internal_wallets | Create an internal wallet
*InternalWalletsApi* | [**createInternalWalletAsset**](docs/apis/InternalWalletsApi.md#createInternalWalletAsset) | **POST** /internal_wallets/{walletId}/{assetId} | Add an asset to an internal wallet
*InternalWalletsApi* | [**deleteInternalWallet**](docs/apis/InternalWalletsApi.md#deleteInternalWallet) | **DELETE** /internal_wallets/{walletId} | Delete an internal wallet
*InternalWalletsApi* | [**deleteInternalWalletAsset**](docs/apis/InternalWalletsApi.md#deleteInternalWalletAsset) | **DELETE** /internal_wallets/{walletId}/{assetId} | Delete a whitelisted address
*InternalWalletsApi* | [**getInternalWallet**](docs/apis/InternalWalletsApi.md#getInternalWallet) | **GET** /internal_wallets/{walletId} | Get assets for internal wallet
*InternalWalletsApi* | [**getInternalWalletAsset**](docs/apis/InternalWalletsApi.md#getInternalWalletAsset) | **GET** /internal_wallets/{walletId}/{assetId} | Get an asset from an internal wallet
*InternalWalletsApi* | [**getInternalWalletAssetsPaginated**](docs/apis/InternalWalletsApi.md#getInternalWalletAssetsPaginated) | **GET** /internal_wallets/{walletId}/assets | List assets in an internal wallet (Paginated)
*InternalWalletsApi* | [**getInternalWallets**](docs/apis/InternalWalletsApi.md#getInternalWallets) | **GET** /internal_wallets | List internal wallets
*InternalWalletsApi* | [**setCustomerRefIdForInternalWallet**](docs/apis/InternalWalletsApi.md#setCustomerRefIdForInternalWallet) | **POST** /internal_wallets/{walletId}/set_customer_ref_id | Set an AML/KYT customer reference ID for internal wallet
*InvestApi* | [**getInvestEligibility**](docs/apis/InvestApi.md#getInvestEligibility) | **GET** /invest/eligibility | Get list of invest eligibility verdicts
*InvestApi* | [**getInvestPosition**](docs/apis/InvestApi.md#getInvestPosition) | **GET** /invest/positions/{positionId} | Get an invest position
*InvestApi* | [**getInvestPositions**](docs/apis/InvestApi.md#getInvestPositions) | **GET** /invest/positions | Get list of invest positions
*InvestApi* | [**getInvestProduct**](docs/apis/InvestApi.md#getInvestProduct) | **GET** /invest/products/{productId} | Get an invest product
*InvestApi* | [**getInvestProductNav**](docs/apis/InvestApi.md#getInvestProductNav) | **GET** /invest/products/{productId}/nav | Get the latest net asset value of an invest product
*InvestApi* | [**getInvestProducts**](docs/apis/InvestApi.md#getInvestProducts) | **GET** /invest/products | Get list of invest products
*InvestApi* | [**getInvestProviders**](docs/apis/InvestApi.md#getInvestProviders) | **GET** /invest/providers | Get list of invest providers
*KeyLinkApi* | [**createBulkSigningKeys**](docs/apis/KeyLinkApi.md#createBulkSigningKeys) | **POST** /key_link/signing_keys/bulk | Register signing keys in bulk
*KeyLinkApi* | [**createSigningKey**](docs/apis/KeyLinkApi.md#createSigningKey) | **POST** /key_link/signing_keys | Add a new signing key
*KeyLinkApi* | [**createValidationKey**](docs/apis/KeyLinkApi.md#createValidationKey) | **POST** /key_link/validation_keys | Add a new validation key
*KeyLinkApi* | [**disableValidationKey**](docs/apis/KeyLinkApi.md#disableValidationKey) | **PATCH** /key_link/validation_keys/{keyId} | Disables a validation key
*KeyLinkApi* | [**getBulkSigningKeysJob**](docs/apis/KeyLinkApi.md#getBulkSigningKeysJob) | **GET** /key_link/signing_keys/bulk/jobs/{jobId} | Get a bulk registration job
*KeyLinkApi* | [**getBulkSigningKeysJobs**](docs/apis/KeyLinkApi.md#getBulkSigningKeysJobs) | **GET** /key_link/signing_keys/bulk/jobs | Get bulk registration jobs
*KeyLinkApi* | [**getSigningKey**](docs/apis/KeyLinkApi.md#getSigningKey) | **GET** /key_link/signing_keys/{keyId} | Get a signing key by &#x60;keyId&#x60;
*KeyLinkApi* | [**getSigningKeysList**](docs/apis/KeyLinkApi.md#getSigningKeysList) | **GET** /key_link/signing_keys | Get list of signing keys
*KeyLinkApi* | [**getValidationKey**](docs/apis/KeyLinkApi.md#getValidationKey) | **GET** /key_link/validation_keys/{keyId} | Get a validation key by &#x60;keyId&#x60;
*KeyLinkApi* | [**getValidationKeysList**](docs/apis/KeyLinkApi.md#getValidationKeysList) | **GET** /key_link/validation_keys | Get list of registered validation keys
*KeyLinkApi* | [**revokeValidationKey**](docs/apis/KeyLinkApi.md#revokeValidationKey) | **POST** /key_link/validation_keys/{keyId}/revoke | Revokes a validation key
*KeyLinkApi* | [**setAgentId**](docs/apis/KeyLinkApi.md#setAgentId) | **PATCH** /key_link/signing_keys/{keyId}/agent_user_id | Set agent user id
*KeyLinkApi* | [**updateSigningKey**](docs/apis/KeyLinkApi.md#updateSigningKey) | **PATCH** /key_link/signing_keys/{keyId} | Modify the signing keyId
*KeysApi* | [**getMpcKeysList**](docs/apis/KeysApi.md#getMpcKeysList) | **GET** /keys/mpc/list | Get list of mpc keys
*KeysApi* | [**getMpcKeysListByUser**](docs/apis/KeysApi.md#getMpcKeysListByUser) | **GET** /keys/mpc/list/{userId} | Get list of mpc keys by &#x60;userId&#x60;
*NFTsApi* | [**getNFT**](docs/apis/NFTsApi.md#getNFT) | **GET** /nfts/tokens/{id} | List token data by ID
*NFTsApi* | [**getNFTs**](docs/apis/NFTsApi.md#getNFTs) | **GET** /nfts/tokens | List tokens by IDs
*NFTsApi* | [**getOwnershipTokens**](docs/apis/NFTsApi.md#getOwnershipTokens) | **GET** /nfts/ownership/tokens | List all owned tokens (paginated)
*NFTsApi* | [**listOwnedCollections**](docs/apis/NFTsApi.md#listOwnedCollections) | **GET** /nfts/ownership/collections | List owned collections (paginated)
*NFTsApi* | [**listOwnedTokens**](docs/apis/NFTsApi.md#listOwnedTokens) | **GET** /nfts/ownership/assets | List all distinct owned tokens (paginated)
*NFTsApi* | [**refreshNFTMetadata**](docs/apis/NFTsApi.md#refreshNFTMetadata) | **PUT** /nfts/tokens/{id} | Refresh token metadata
*NFTsApi* | [**updateOwnershipTokens**](docs/apis/NFTsApi.md#updateOwnershipTokens) | **PUT** /nfts/ownership/tokens | Refresh vault account tokens
*NFTsApi* | [**updateTokenOwnershipStatus**](docs/apis/NFTsApi.md#updateTokenOwnershipStatus) | **PUT** /nfts/ownership/tokens/{id}/status | Update token ownership status
*NFTsApi* | [**updateTokensOwnershipSpam**](docs/apis/NFTsApi.md#updateTokensOwnershipSpam) | **PUT** /nfts/ownership/tokens/spam | Update tokens ownership spam property
*NFTsApi* | [**updateTokensOwnershipStatus**](docs/apis/NFTsApi.md#updateTokensOwnershipStatus) | **PUT** /nfts/ownership/tokens/status | Update tokens ownership status
*NetworkConnectionsApi* | [**checkThirdPartyRouting**](docs/apis/NetworkConnectionsApi.md#checkThirdPartyRouting) | **GET** /network_connections/{connectionId}/is_third_party_routing/{assetType} | Retrieve third-party network routing validation
*NetworkConnectionsApi* | [**createNetworkConnection**](docs/apis/NetworkConnectionsApi.md#createNetworkConnection) | **POST** /network_connections | Create a new network connection
*NetworkConnectionsApi* | [**createNetworkId**](docs/apis/NetworkConnectionsApi.md#createNetworkId) | **POST** /network_ids | Creates a new Network ID
*NetworkConnectionsApi* | [**deleteNetworkConnection**](docs/apis/NetworkConnectionsApi.md#deleteNetworkConnection) | **DELETE** /network_connections/{connectionId} | Delete a network connection by ID
*NetworkConnectionsApi* | [**deleteNetworkId**](docs/apis/NetworkConnectionsApi.md#deleteNetworkId) | **DELETE** /network_ids/{networkId} | Delete specific network ID.
*NetworkConnectionsApi* | [**getNetwork**](docs/apis/NetworkConnectionsApi.md#getNetwork) | **GET** /network_connections/{connectionId} | Get a network connection
*NetworkConnectionsApi* | [**getNetworkConnections**](docs/apis/NetworkConnectionsApi.md#getNetworkConnections) | **GET** /network_connections | List network connections
*NetworkConnectionsApi* | [**getNetworkId**](docs/apis/NetworkConnectionsApi.md#getNetworkId) | **GET** /network_ids/{networkId} | Return specific network ID.
*NetworkConnectionsApi* | [**getNetworkIds**](docs/apis/NetworkConnectionsApi.md#getNetworkIds) | **GET** /network_ids | Get all network IDs
*NetworkConnectionsApi* | [**getRoutingPolicyAssetGroups**](docs/apis/NetworkConnectionsApi.md#getRoutingPolicyAssetGroups) | **GET** /network_ids/routing_policy_asset_groups | Return all enabled routing policy asset groups
*NetworkConnectionsApi* | [**searchNetworkIds**](docs/apis/NetworkConnectionsApi.md#searchNetworkIds) | **GET** /network_ids/search | Get both local IDs and discoverable remote IDs
*NetworkConnectionsApi* | [**setNetworkIdDiscoverability**](docs/apis/NetworkConnectionsApi.md#setNetworkIdDiscoverability) | **PATCH** /network_ids/{networkId}/set_discoverability | Update network ID\&#39;s discoverability.
*NetworkConnectionsApi* | [**setNetworkIdName**](docs/apis/NetworkConnectionsApi.md#setNetworkIdName) | **PATCH** /network_ids/{networkId}/set_name | Update network ID\&#39;s name.
*NetworkConnectionsApi* | [**setNetworkIdRoutingPolicy**](docs/apis/NetworkConnectionsApi.md#setNetworkIdRoutingPolicy) | **PATCH** /network_ids/{networkId}/set_routing_policy | Update network id routing policy.
*NetworkConnectionsApi* | [**setRoutingPolicy**](docs/apis/NetworkConnectionsApi.md#setRoutingPolicy) | **PATCH** /network_connections/{connectionId}/set_routing_policy | Update network connection routing policy.
*OTAApi* | [**getOtaStatus**](docs/apis/OTAApi.md#getOtaStatus) | **GET** /management/ota | Returns current OTA status
*OTAApi* | [**setOtaStatus**](docs/apis/OTAApi.md#setOtaStatus) | **PUT** /management/ota | Enable or disable transactions to OTA
*OffExchangesApi* | [**addOffExchange**](docs/apis/OffExchangesApi.md#addOffExchange) | **POST** /off_exchange/add | Add Collateral
*OffExchangesApi* | [**getOffExchangeCollateralAccounts**](docs/apis/OffExchangesApi.md#getOffExchangeCollateralAccounts) | **GET** /off_exchange/collateral_accounts/{mainExchangeAccountId} | Find a specific collateral exchange account
*OffExchangesApi* | [**getOffExchangeSettlementTransactions**](docs/apis/OffExchangesApi.md#getOffExchangeSettlementTransactions) | **GET** /off_exchange/settlements/transactions | Get Settlements Transactions
*OffExchangesApi* | [**removeOffExchange**](docs/apis/OffExchangesApi.md#removeOffExchange) | **POST** /off_exchange/remove | Remove Collateral
*OffExchangesApi* | [**settleOffExchangeTrades**](docs/apis/OffExchangesApi.md#settleOffExchangeTrades) | **POST** /off_exchange/settlements/trader | Create Settlement for a Trader
*OnchainDataApi* | [**getAccessRegistryCurrentState**](docs/apis/OnchainDataApi.md#getAccessRegistryCurrentState) | **GET** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
*OnchainDataApi* | [**getAccessRegistrySummary**](docs/apis/OnchainDataApi.md#getAccessRegistrySummary) | **GET** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state
*OnchainDataApi* | [**getActiveRolesForContract**](docs/apis/OnchainDataApi.md#getActiveRolesForContract) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/roles | List of active roles for a given contract address and base asset ID
*OnchainDataApi* | [**getContractBalanceHistory**](docs/apis/OnchainDataApi.md#getContractBalanceHistory) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
*OnchainDataApi* | [**getContractBalancesSummary**](docs/apis/OnchainDataApi.md#getContractBalancesSummary) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract
*OnchainDataApi* | [**getContractTotalSupply**](docs/apis/OnchainDataApi.md#getContractTotalSupply) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/total_supply | Get historical total supply data for a contract
*OnchainDataApi* | [**getLatestBalancesForContract**](docs/apis/OnchainDataApi.md#getLatestBalancesForContract) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract
*OnchainDataApi* | [**getOnchainTransactions**](docs/apis/OnchainDataApi.md#getOnchainTransactions) | **GET** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract
*PaymentsPayoutApi* | [**createPayout**](docs/apis/PaymentsPayoutApi.md#createPayout) | **POST** /payments/payout | Create a payout instruction set
*PaymentsPayoutApi* | [**executePayoutAction**](docs/apis/PaymentsPayoutApi.md#executePayoutAction) | **POST** /payments/payout/{payoutId}/actions/execute | Execute a payout instruction set
*PaymentsPayoutApi* | [**getPayout**](docs/apis/PaymentsPayoutApi.md#getPayout) | **GET** /payments/payout/{payoutId} | Get the status of a payout instruction set
*PolicyEditorV2Api* | [**getActivePolicy**](docs/apis/PolicyEditorV2Api.md#getActivePolicy) | **GET** /policy/active_policy | Get the active policy and its validation by policy type
*PolicyEditorV2Api* | [**getDraft**](docs/apis/PolicyEditorV2Api.md#getDraft) | **GET** /policy/draft | Get the active draft by policy type
*PolicyEditorV2Api* | [**getDraftReadOnly**](docs/apis/PolicyEditorV2Api.md#getDraftReadOnly) | **GET** /policy/draft/read_only | Get the current draft without starting an edit session
*PolicyEditorV2Api* | [**getPolicyRuleQuota**](docs/apis/PolicyEditorV2Api.md#getPolicyRuleQuota) | **POST** /policy/rules/quota | Calculate the AOT quota for a policy rule
*PolicyEditorV2Api* | [**publishDraft**](docs/apis/PolicyEditorV2Api.md#publishDraft) | **POST** /policy/draft | Send publish request for a certain draft id
*PolicyEditorV2Api* | [**updateDraft**](docs/apis/PolicyEditorV2Api.md#updateDraft) | **PUT** /policy/draft | Update the draft with a new set of rules by policy types
*ReportsApi* | [**createReport**](docs/apis/ReportsApi.md#createReport) | **POST** /reports | Create a report
*ReportsApi* | [**getReport**](docs/apis/ReportsApi.md#getReport) | **GET** /reports/{reportId} | Get report status
*ReportsApi* | [**listReports**](docs/apis/ReportsApi.md#listReports) | **GET** /reports | List reports
*ResetDeviceApi* | [**resetDevice**](docs/apis/ResetDeviceApi.md#resetDevice) | **POST** /management/users/{id}/reset_device | Resets device
*SecurityPostureManagementApi* | [**getSecurityFindingById**](docs/apis/SecurityPostureManagementApi.md#getSecurityFindingById) | **GET** /security/fspm/findings/{id} | Get a FSPM security finding by ID
*SecurityPostureManagementApi* | [**getSecurityFindings**](docs/apis/SecurityPostureManagementApi.md#getSecurityFindings) | **GET** /security/fspm/findings | Get FSPM security findings
*SecurityPostureManagementApi* | [**updateSecurityFindingById**](docs/apis/SecurityPostureManagementApi.md#updateSecurityFindingById) | **PATCH** /security/fspm/findings/{id} | Update a FSPM security finding by ID
*SmartTransferApi* | [**approveDvPTicketTerm**](docs/apis/SmartTransferApi.md#approveDvPTicketTerm) | **PUT** /smart_transfers/{ticketId}/terms/{termId}/dvp/approve | Set funding source and approval
*SmartTransferApi* | [**cancelTicket**](docs/apis/SmartTransferApi.md#cancelTicket) | **PUT** /smart-transfers/{ticketId}/cancel | Cancel Ticket
*SmartTransferApi* | [**createTicket**](docs/apis/SmartTransferApi.md#createTicket) | **POST** /smart-transfers | Create Ticket
*SmartTransferApi* | [**createTicketTerm**](docs/apis/SmartTransferApi.md#createTicketTerm) | **POST** /smart-transfers/{ticketId}/terms | Create leg (term)
*SmartTransferApi* | [**findTicketById**](docs/apis/SmartTransferApi.md#findTicketById) | **GET** /smart-transfers/{ticketId} | Search Ticket by ID
*SmartTransferApi* | [**findTicketTermById**](docs/apis/SmartTransferApi.md#findTicketTermById) | **GET** /smart-transfers/{ticketId}/terms/{termId} | Get Smart Transfer ticket term
*SmartTransferApi* | [**fulfillTicket**](docs/apis/SmartTransferApi.md#fulfillTicket) | **PUT** /smart-transfers/{ticketId}/fulfill | Fund ticket manually
*SmartTransferApi* | [**fundDvpTicket**](docs/apis/SmartTransferApi.md#fundDvpTicket) | **PUT** /smart_transfers/{ticketId}/dvp/fund | Fund dvp ticket
*SmartTransferApi* | [**fundTicketTerm**](docs/apis/SmartTransferApi.md#fundTicketTerm) | **PUT** /smart-transfers/{ticketId}/terms/{termId}/fund | Define funding source
*SmartTransferApi* | [**getSmartTransferStatistic**](docs/apis/SmartTransferApi.md#getSmartTransferStatistic) | **GET** /smart_transfers/statistic | Get smart transfers statistic
*SmartTransferApi* | [**getSmartTransferUserGroups**](docs/apis/SmartTransferApi.md#getSmartTransferUserGroups) | **GET** /smart-transfers/settings/user-groups | Get user group
*SmartTransferApi* | [**manuallyFundTicketTerm**](docs/apis/SmartTransferApi.md#manuallyFundTicketTerm) | **PUT** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction
*SmartTransferApi* | [**removeTicketTerm**](docs/apis/SmartTransferApi.md#removeTicketTerm) | **DELETE** /smart-transfers/{ticketId}/terms/{termId} | Delete ticket leg (term)
*SmartTransferApi* | [**searchTickets**](docs/apis/SmartTransferApi.md#searchTickets) | **GET** /smart-transfers | Find Ticket
*SmartTransferApi* | [**setExternalRefId**](docs/apis/SmartTransferApi.md#setExternalRefId) | **PUT** /smart-transfers/{ticketId}/external-id | Add external ref. ID
*SmartTransferApi* | [**setTicketExpiration**](docs/apis/SmartTransferApi.md#setTicketExpiration) | **PUT** /smart-transfers/{ticketId}/expires-in | Set expiration
*SmartTransferApi* | [**setUserGroups**](docs/apis/SmartTransferApi.md#setUserGroups) | **POST** /smart-transfers/settings/user-groups | Set user group
*SmartTransferApi* | [**submitTicket**](docs/apis/SmartTransferApi.md#submitTicket) | **PUT** /smart-transfers/{ticketId}/submit | Submit ticket
*SmartTransferApi* | [**updateTicketTerm**](docs/apis/SmartTransferApi.md#updateTicketTerm) | **PUT** /smart-transfers/{ticketId}/terms/{termId} | Update ticket leg (term)
*StakingApi* | [**approveTermsOfServiceByProviderId**](docs/apis/StakingApi.md#approveTermsOfServiceByProviderId) | **POST** /staking/providers/{providerId}/approveTermsOfService | Approve provider terms of service
*StakingApi* | [**claimRewards**](docs/apis/StakingApi.md#claimRewards) | **POST** /staking/chains/{chainDescriptor}/claim_rewards | Claim accrued rewards
*StakingApi* | [**consolidate**](docs/apis/StakingApi.md#consolidate) | **POST** /staking/chains/{chainDescriptor}/consolidate | Consolidate staking positions (ETH validator consolidation)
*StakingApi* | [**getAllDelegations**](docs/apis/StakingApi.md#getAllDelegations) | **GET** /staking/positions | List staking positions
*StakingApi* | [**getChainInfo**](docs/apis/StakingApi.md#getChainInfo) | **GET** /staking/chains/{chainDescriptor}/chainInfo | Get chain-level staking parameters
*StakingApi* | [**getChains**](docs/apis/StakingApi.md#getChains) | **GET** /staking/chains | List supported staking chains
*StakingApi* | [**getDelegationById**](docs/apis/StakingApi.md#getDelegationById) | **GET** /staking/positions/{id} | Get position details
*StakingApi* | [**getPositionRelatedTransactions**](docs/apis/StakingApi.md#getPositionRelatedTransactions) | **GET** /staking/positions/{id}/related_transactions | List related transactions for a position
*StakingApi* | [**getPositions**](docs/apis/StakingApi.md#getPositions) | **GET** /staking/positions_paginated | List staking positions (Paginated)
*StakingApi* | [**getProviders**](docs/apis/StakingApi.md#getProviders) | **GET** /staking/providers | List staking providers
*StakingApi* | [**getSummary**](docs/apis/StakingApi.md#getSummary) | **GET** /staking/positions/summary | Get positions summary
*StakingApi* | [**getSummaryByVault**](docs/apis/StakingApi.md#getSummaryByVault) | **GET** /staking/positions/summary/vaults | Get positions summary by vault
*StakingApi* | [**mergeStakeAccounts**](docs/apis/StakingApi.md#mergeStakeAccounts) | **POST** /staking/chains/{chainDescriptor}/merge | Merge staking positions
*StakingApi* | [**split**](docs/apis/StakingApi.md#split) | **POST** /staking/chains/{chainDescriptor}/split | Split a staking position
*StakingApi* | [**stake**](docs/apis/StakingApi.md#stake) | **POST** /staking/chains/{chainDescriptor}/stake | Initiate or add to existing stake
*StakingApi* | [**unstake**](docs/apis/StakingApi.md#unstake) | **POST** /staking/chains/{chainDescriptor}/unstake | Initiate unstake
*StakingApi* | [**withdraw**](docs/apis/StakingApi.md#withdraw) | **POST** /staking/chains/{chainDescriptor}/withdraw | Withdraw staked funds
*TRLinkApi* | [**assessTRLinkTravelRuleRequirement**](docs/apis/TRLinkApi.md#assessTRLinkTravelRuleRequirement) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/assess | Assess Travel Rule requirement
*TRLinkApi* | [**cancelTRLinkTrm**](docs/apis/TRLinkApi.md#cancelTRLinkTrm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/cancel | Cancel Travel Rule Message
*TRLinkApi* | [**connectTRLinkIntegration**](docs/apis/TRLinkApi.md#connectTRLinkIntegration) | **PUT** /screening/trlink/customers/integration/{customerIntegrationId} | Connect customer integration
*TRLinkApi* | [**createTRLinkCustomer**](docs/apis/TRLinkApi.md#createTRLinkCustomer) | **POST** /screening/trlink/customers | Create customer
*TRLinkApi* | [**createTRLinkIntegration**](docs/apis/TRLinkApi.md#createTRLinkIntegration) | **POST** /screening/trlink/customers/integration | Create customer integration
*TRLinkApi* | [**createTRLinkManualDecision**](docs/apis/TRLinkApi.md#createTRLinkManualDecision) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/transactions/{txId}/manual_decision | Manual decision for missing TRM
*TRLinkApi* | [**createTRLinkTrm**](docs/apis/TRLinkApi.md#createTRLinkTrm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm | Create Travel Rule Message
*TRLinkApi* | [**deleteTRLinkCustomer**](docs/apis/TRLinkApi.md#deleteTRLinkCustomer) | **DELETE** /screening/trlink/customers/{customerId} | Delete customer
*TRLinkApi* | [**disconnectTRLinkIntegration**](docs/apis/TRLinkApi.md#disconnectTRLinkIntegration) | **DELETE** /screening/trlink/customers/integration/{customerIntegrationId} | Disconnect customer integration
*TRLinkApi* | [**getTRLinkCustomerById**](docs/apis/TRLinkApi.md#getTRLinkCustomerById) | **GET** /screening/trlink/customers/{customerId} | Get customer by ID
*TRLinkApi* | [**getTRLinkCustomerIntegrationById**](docs/apis/TRLinkApi.md#getTRLinkCustomerIntegrationById) | **GET** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
*TRLinkApi* | [**getTRLinkCustomerIntegrations**](docs/apis/TRLinkApi.md#getTRLinkCustomerIntegrations) | **GET** /screening/trlink/customers/{customerId}/integrations | Get customer integrations
*TRLinkApi* | [**getTRLinkCustomers**](docs/apis/TRLinkApi.md#getTRLinkCustomers) | **GET** /screening/trlink/customers | Get all customers
*TRLinkApi* | [**getTRLinkIntegrationPublicKey**](docs/apis/TRLinkApi.md#getTRLinkIntegrationPublicKey) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/public_key | Get public key for PII encryption
*TRLinkApi* | [**getTRLinkManualDecision**](docs/apis/TRLinkApi.md#getTRLinkManualDecision) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/transactions/{txId}/manual_decision | Get manual decision for missing TRM
*TRLinkApi* | [**getTRLinkPartners**](docs/apis/TRLinkApi.md#getTRLinkPartners) | **GET** /screening/trlink/partners | List available TRSupport partners
*TRLinkApi* | [**getTRLinkPolicy**](docs/apis/TRLinkApi.md#getTRLinkPolicy) | **GET** /screening/trlink/policy | Get TRLink policy
*TRLinkApi* | [**getTRLinkSupportedAsset**](docs/apis/TRLinkApi.md#getTRLinkSupportedAsset) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/assets/{assetId} | Get supported asset by ID
*TRLinkApi* | [**getTRLinkTrmById**](docs/apis/TRLinkApi.md#getTRLinkTrmById) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId} | Get TRM by ID
*TRLinkApi* | [**getTRLinkTrmRequiredActions**](docs/apis/TRLinkApi.md#getTRLinkTrmRequiredActions) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/required_actions | Get required actions for a TRM
*TRLinkApi* | [**getTRLinkVaspById**](docs/apis/TRLinkApi.md#getTRLinkVaspById) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/vasps/{vaspId} | Get VASP by ID
*TRLinkApi* | [**listTRLinkSupportedAssets**](docs/apis/TRLinkApi.md#listTRLinkSupportedAssets) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/assets | List supported assets
*TRLinkApi* | [**listTRLinkVasps**](docs/apis/TRLinkApi.md#listTRLinkVasps) | **GET** /screening/trlink/customers/integration/{customerIntegrationId}/vasps | List VASPs
*TRLinkApi* | [**redirectTRLinkTrm**](docs/apis/TRLinkApi.md#redirectTRLinkTrm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/redirect | Redirect Travel Rule Message
*TRLinkApi* | [**resolveActionTRLinkTrm**](docs/apis/TRLinkApi.md#resolveActionTRLinkTrm) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/resolve_action | Resolve action for a TRM
*TRLinkApi* | [**setTRLinkDestinationTravelRuleMessageId**](docs/apis/TRLinkApi.md#setTRLinkDestinationTravelRuleMessageId) | **POST** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID
*TRLinkApi* | [**setTRLinkTransactionTravelRuleMessageId**](docs/apis/TRLinkApi.md#setTRLinkTransactionTravelRuleMessageId) | **POST** /screening/trlink/transaction/{txId}/travel_rule_message_id | Set transaction travel rule message ID
*TRLinkApi* | [**testTRLinkIntegrationConnection**](docs/apis/TRLinkApi.md#testTRLinkIntegrationConnection) | **POST** /screening/trlink/customers/integration/{customerIntegrationId}/test_connection | Test connection
*TRLinkApi* | [**updateTRLinkCustomer**](docs/apis/TRLinkApi.md#updateTRLinkCustomer) | **PUT** /screening/trlink/customers/{customerId} | Update customer
*TagsApi* | [**createTag**](docs/apis/TagsApi.md#createTag) | **POST** /tags | Create a new tag
*TagsApi* | [**deleteTag**](docs/apis/TagsApi.md#deleteTag) | **DELETE** /tags/{tagId} | Delete a tag
*TagsApi* | [**getApprovalRequest**](docs/apis/TagsApi.md#getApprovalRequest) | **GET** /tags/approval_requests/{id} | Get an approval request by id
*TagsApi* | [**getTag**](docs/apis/TagsApi.md#getTag) | **GET** /tags/{tagId} | Get a tag
*TagsApi* | [**getTags**](docs/apis/TagsApi.md#getTags) | **GET** /tags | Get list of tags
*TagsApi* | [**getTagsSettings**](docs/apis/TagsApi.md#getTagsSettings) | **GET** /tags_settings | Get workspace tag settings
*TagsApi* | [**updateAutoApproveProtectedTagsOnVaultCreation**](docs/apis/TagsApi.md#updateAutoApproveProtectedTagsOnVaultCreation) | **PUT** /tags_settings/auto_approve_protected_tags_on_vault_creation | Update automatic approval of protected tags
*TagsApi* | [**updateTag**](docs/apis/TagsApi.md#updateTag) | **PATCH** /tags/{tagId} | Update a tag
*TempoApi* | [**createTempoTransfer**](docs/apis/TempoApi.md#createTempoTransfer) | **POST** /operations/tempo/transfer | Create a Tempo transfer transaction
*TokenizationApi* | [**burnCollectionToken**](docs/apis/TokenizationApi.md#burnCollectionToken) | **POST** /tokenization/collections/{id}/tokens/burn | Burn tokens
*TokenizationApi* | [**createNewCollection**](docs/apis/TokenizationApi.md#createNewCollection) | **POST** /tokenization/collections | Create a new collection
*TokenizationApi* | [**deactivateAndUnlinkAdapters**](docs/apis/TokenizationApi.md#deactivateAndUnlinkAdapters) | **DELETE** /tokenization/multichain/bridge/layerzero | Remove LayerZero adapters
*TokenizationApi* | [**deployAndLinkAdapters**](docs/apis/TokenizationApi.md#deployAndLinkAdapters) | **POST** /tokenization/multichain/bridge/layerzero | Deploy LayerZero adapters
*TokenizationApi* | [**fetchCollectionTokenDetails**](docs/apis/TokenizationApi.md#fetchCollectionTokenDetails) | **GET** /tokenization/collections/{id}/tokens/{tokenId} | Get collection token details
*TokenizationApi* | [**getCollectionById**](docs/apis/TokenizationApi.md#getCollectionById) | **GET** /tokenization/collections/{id} | Get a collection by id
*TokenizationApi* | [**getDeployableAddress**](docs/apis/TokenizationApi.md#getDeployableAddress) | **POST** /tokenization/multichain/deterministic_address | Get deterministic address for contract deployment
*TokenizationApi* | [**getLayerZeroDvnConfig**](docs/apis/TokenizationApi.md#getLayerZeroDvnConfig) | **GET** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration
*TokenizationApi* | [**getLayerZeroPeers**](docs/apis/TokenizationApi.md#getLayerZeroPeers) | **GET** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/peers | Get LayerZero peers
*TokenizationApi* | [**getLinkedCollections**](docs/apis/TokenizationApi.md#getLinkedCollections) | **GET** /tokenization/collections | Get collections
*TokenizationApi* | [**getLinkedToken**](docs/apis/TokenizationApi.md#getLinkedToken) | **GET** /tokenization/tokens/{id} | Return a linked token
*TokenizationApi* | [**getLinkedTokens**](docs/apis/TokenizationApi.md#getLinkedTokens) | **GET** /tokenization/tokens | List all linked tokens
*TokenizationApi* | [**getLinkedTokensCount**](docs/apis/TokenizationApi.md#getLinkedTokensCount) | **GET** /tokenization/tokens/count | Get the total count of linked tokens
*TokenizationApi* | [**getTokenAccessRegistryAddresses**](docs/apis/TokenizationApi.md#getTokenAccessRegistryAddresses) | **GET** /tokenization/access_registries/{id}/addresses | Get current state of addresses in an access registry
*TokenizationApi* | [**getTokenAccessRegistrySummary**](docs/apis/TokenizationApi.md#getTokenAccessRegistrySummary) | **GET** /tokenization/access_registries/{id}/summary | Get summary of an access registry
*TokenizationApi* | [**getTokenBalanceForAccount**](docs/apis/TokenizationApi.md#getTokenBalanceForAccount) | **GET** /tokenization/tokens/{id}/balances/{accountAddress} | Get the latest balance for a specific account
*TokenizationApi* | [**getTokenBalanceHistory**](docs/apis/TokenizationApi.md#getTokenBalanceHistory) | **GET** /tokenization/tokens/{id}/balances/{accountAddress}/history | Get balance history for a specific account
*TokenizationApi* | [**getTokenBalances**](docs/apis/TokenizationApi.md#getTokenBalances) | **GET** /tokenization/tokens/{id}/balances | Get latest balances for all holders of a token
*TokenizationApi* | [**getTokenContractSummary**](docs/apis/TokenizationApi.md#getTokenContractSummary) | **GET** /tokenization/tokens/{id}/summary | Get onchain summary for a token
*TokenizationApi* | [**getTokenEvents**](docs/apis/TokenizationApi.md#getTokenEvents) | **GET** /tokenization/tokens/{id}/events | Get onchain events for a token
*TokenizationApi* | [**getTokenRbac**](docs/apis/TokenizationApi.md#getTokenRbac) | **GET** /tokenization/tokens/{id}/rbac | Get active RBAC roles for a token
*TokenizationApi* | [**getTokenTotalSupply**](docs/apis/TokenizationApi.md#getTokenTotalSupply) | **GET** /tokenization/tokens/{id}/total_supply | Get historical total supply for a token
*TokenizationApi* | [**getTokenTransactions**](docs/apis/TokenizationApi.md#getTokenTransactions) | **GET** /tokenization/tokens/{id}/transactions | Get onchain transactions for a token
*TokenizationApi* | [**getTokenTransfers**](docs/apis/TokenizationApi.md#getTokenTransfers) | **GET** /tokenization/tokens/{id}/transfers | Get onchain transfers for a token
*TokenizationApi* | [**issueNewToken**](docs/apis/TokenizationApi.md#issueNewToken) | **POST** /tokenization/tokens | Issue a new token
*TokenizationApi* | [**issueTokenMultiChain**](docs/apis/TokenizationApi.md#issueTokenMultiChain) | **POST** /tokenization/multichain/tokens | Issue a token on one or more blockchains
*TokenizationApi* | [**link**](docs/apis/TokenizationApi.md#link) | **POST** /tokenization/tokens/link | Link a contract
*TokenizationApi* | [**mintCollectionToken**](docs/apis/TokenizationApi.md#mintCollectionToken) | **POST** /tokenization/collections/{id}/tokens/mint | Mint tokens
*TokenizationApi* | [**reIssueTokenMultiChain**](docs/apis/TokenizationApi.md#reIssueTokenMultiChain) | **POST** /tokenization/multichain/reissue/token/{tokenLinkId} | Reissue a multichain token
*TokenizationApi* | [**removeLayerZeroPeers**](docs/apis/TokenizationApi.md#removeLayerZeroPeers) | **DELETE** /tokenization/multichain/bridge/layerzero/config/peers | Remove LayerZero peers
*TokenizationApi* | [**setLayerZeroDvnConfig**](docs/apis/TokenizationApi.md#setLayerZeroDvnConfig) | **POST** /tokenization/multichain/bridge/layerzero/config/dvns | Set LayerZero DVN configuration
*TokenizationApi* | [**setLayerZeroPeers**](docs/apis/TokenizationApi.md#setLayerZeroPeers) | **POST** /tokenization/multichain/bridge/layerzero/config/peers | Set LayerZero peers
*TokenizationApi* | [**unlink**](docs/apis/TokenizationApi.md#unlink) | **DELETE** /tokenization/tokens/{id} | Unlink a token
*TokenizationApi* | [**unlinkCollection**](docs/apis/TokenizationApi.md#unlinkCollection) | **DELETE** /tokenization/collections/{id} | Delete a collection link
*TokenizationApi* | [**validateLayerZeroChannelConfig**](docs/apis/TokenizationApi.md#validateLayerZeroChannelConfig) | **GET** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration
*TradingApi* | [**createOrder**](docs/apis/TradingApi.md#createOrder) | **POST** /trading/orders | Create an order
*TradingApi* | [**createQuote**](docs/apis/TradingApi.md#createQuote) | **POST** /trading/quotes | Create a quote
*TradingApi* | [**fetchAllOffers**](docs/apis/TradingApi.md#fetchAllOffers) | **POST** /trading/offers | Get all offers
*TradingApi* | [**fetchRates**](docs/apis/TradingApi.md#fetchRates) | **POST** /trading/rates | Get rates
*TradingApi* | [**getOrder**](docs/apis/TradingApi.md#getOrder) | **GET** /trading/orders/{orderId} | Get order details
*TradingApi* | [**getOrderRequirements**](docs/apis/TradingApi.md#getOrderRequirements) | **GET** /trading/orders/{orderId}/requirement | Get order requirement details for an order
*TradingApi* | [**getOrders**](docs/apis/TradingApi.md#getOrders) | **GET** /trading/orders | Get orders
*TradingApi* | [**getTradingPairs**](docs/apis/TradingApi.md#getTradingPairs) | **GET** /trading/pairs | Get trading pairs
*TradingApi* | [**getTradingProviderById**](docs/apis/TradingApi.md#getTradingProviderById) | **GET** /trading/providers/{providerId} | Get trading provider by ID
*TradingApi* | [**getTradingProviders**](docs/apis/TradingApi.md#getTradingProviders) | **GET** /trading/providers | Get providers
*TradingApi* | [**submitOrderRequirements**](docs/apis/TradingApi.md#submitOrderRequirements) | **POST** /trading/orders/{orderId}/requirement/data | Submit a response to an order requirement
*TradingApi* | [**uploadOrderRequirementFile**](docs/apis/TradingApi.md#uploadOrderRequirementFile) | **POST** /trading/orders/{orderId}/requirement/file | Upload a file for an order requirement
*TransactionsApi* | [**cancelTransaction**](docs/apis/TransactionsApi.md#cancelTransaction) | **POST** /transactions/{txId}/cancel | Cancel a transaction
*TransactionsApi* | [**createTransaction**](docs/apis/TransactionsApi.md#createTransaction) | **POST** /transactions | Create a new transaction
*TransactionsApi* | [**dropTransaction**](docs/apis/TransactionsApi.md#dropTransaction) | **POST** /transactions/{txId}/drop | Drop ETH (EVM) transaction by ID
*TransactionsApi* | [**estimateNetworkFee**](docs/apis/TransactionsApi.md#estimateNetworkFee) | **GET** /estimate_network_fee | Estimate the required fee for an asset
*TransactionsApi* | [**estimateTransactionFee**](docs/apis/TransactionsApi.md#estimateTransactionFee) | **POST** /transactions/estimate_fee | Estimate transaction fee
*TransactionsApi* | [**freezeTransaction**](docs/apis/TransactionsApi.md#freezeTransaction) | **POST** /transactions/{txId}/freeze | Freeze a transaction
*TransactionsApi* | [**getTransaction**](docs/apis/TransactionsApi.md#getTransaction) | **GET** /transactions/{txId} | Get a specific transaction by Fireblocks transaction ID
*TransactionsApi* | [**getTransactionByExternalId**](docs/apis/TransactionsApi.md#getTransactionByExternalId) | **GET** /transactions/external_tx_id/{externalTxId} | Get a specific transaction by external transaction ID
*TransactionsApi* | [**getTransactions**](docs/apis/TransactionsApi.md#getTransactions) | **GET** /transactions | Get transaction history
*TransactionsApi* | [**setConfirmationThresholdByTransactionHash**](docs/apis/TransactionsApi.md#setConfirmationThresholdByTransactionHash) | **POST** /txHash/{txHash}/set_confirmation_threshold | Set confirmation threshold by transaction hash
*TransactionsApi* | [**setTransactionConfirmationThreshold**](docs/apis/TransactionsApi.md#setTransactionConfirmationThreshold) | **POST** /transactions/{txId}/set_confirmation_threshold | Set confirmation threshold by Fireblocks Transaction ID
*TransactionsApi* | [**unfreezeTransaction**](docs/apis/TransactionsApi.md#unfreezeTransaction) | **POST** /transactions/{txId}/unfreeze | Unfreeze a transaction
*TransactionsApi* | [**utxoBoostTransaction**](docs/apis/TransactionsApi.md#utxoBoostTransaction) | **POST** /transactions/{txId}/utxo/boost | Boost a stuck UTXO transaction
*TransactionsApi* | [**validateAddress**](docs/apis/TransactionsApi.md#validateAddress) | **GET** /transactions/validate_address/{assetId}/{address} | Validate destination address
*TransferOrchestratorApi* | [**cancelBulkTransfer**](docs/apis/TransferOrchestratorApi.md#cancelBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/cancel | Cancel a bulk transfer
*TransferOrchestratorApi* | [**createBulkTransfer**](docs/apis/TransferOrchestratorApi.md#createBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers | Create a bulk transfer
*TransferOrchestratorApi* | [**deleteBulkTransfer**](docs/apis/TransferOrchestratorApi.md#deleteBulkTransfer) | **DELETE** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Delete a draft bulk transfer
*TransferOrchestratorApi* | [**deleteInvalidTransferRequest**](docs/apis/TransferOrchestratorApi.md#deleteInvalidTransferRequest) | **DELETE** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Delete an invalid transfer request
*TransferOrchestratorApi* | [**deleteTransferRequest**](docs/apis/TransferOrchestratorApi.md#deleteTransferRequest) | **DELETE** /transfer_orchestrator/transfer_requests/{transferRequestId} | Delete a transfer request from a draft bulk transfer
*TransferOrchestratorApi* | [**getBulkTransfer**](docs/apis/TransferOrchestratorApi.md#getBulkTransfer) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Get a bulk transfer
*TransferOrchestratorApi* | [**getBulkTransferAssets**](docs/apis/TransferOrchestratorApi.md#getBulkTransferAssets) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/assets | List the assets of a bulk transfer
*TransferOrchestratorApi* | [**getBulkTransferBatches**](docs/apis/TransferOrchestratorApi.md#getBulkTransferBatches) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/batches | List the batches of a bulk transfer
*TransferOrchestratorApi* | [**getBulkTransferRequests**](docs/apis/TransferOrchestratorApi.md#getBulkTransferRequests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/transfer_requests | List the transfer requests of a bulk transfer
*TransferOrchestratorApi* | [**getBulkTransfers**](docs/apis/TransferOrchestratorApi.md#getBulkTransfers) | **GET** /transfer_orchestrator/bulk_transfers | List bulk transfers
*TransferOrchestratorApi* | [**getInvalidBulkTransferRequests**](docs/apis/TransferOrchestratorApi.md#getInvalidBulkTransferRequests) | **GET** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/invalid_transfer_requests | List invalid transfer requests of a bulk transfer
*TransferOrchestratorApi* | [**submitBulkTransfer**](docs/apis/TransferOrchestratorApi.md#submitBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/submit | Submit a bulk transfer
*TransferOrchestratorApi* | [**updateBulkTransfer**](docs/apis/TransferOrchestratorApi.md#updateBulkTransfer) | **PATCH** /transfer_orchestrator/bulk_transfers/{bulkTransferId} | Change the source of a draft bulk transfer
*TransferOrchestratorApi* | [**updateInvalidTransferRequest**](docs/apis/TransferOrchestratorApi.md#updateInvalidTransferRequest) | **PATCH** /transfer_orchestrator/invalid_transfer_requests/{transferRequestId} | Fix an invalid transfer request
*TransferOrchestratorApi* | [**updateTransferRequest**](docs/apis/TransferOrchestratorApi.md#updateTransferRequest) | **PATCH** /transfer_orchestrator/transfer_requests/{transferRequestId} | Update a transfer request
*TransferOrchestratorApi* | [**validateBulkTransfer**](docs/apis/TransferOrchestratorApi.md#validateBulkTransfer) | **POST** /transfer_orchestrator/bulk_transfers/{bulkTransferId}/validate | Validate a bulk transfer
*TravelRuleApi* | [**createTrustProofOfAddress**](docs/apis/TravelRuleApi.md#createTrustProofOfAddress) | **POST** /screening/travel_rule/providers/trust/proof_of_address | Create Trust Network Proof of Address
*TravelRuleApi* | [**getTrustProofOfAddress**](docs/apis/TravelRuleApi.md#getTrustProofOfAddress) | **GET** /screening/travel_rule/providers/trust/proof_of_address/{transactionId} | Retrieve Trust Network Proof of Address Signature
*TravelRuleApi* | [**getVASPByDID**](docs/apis/TravelRuleApi.md#getVASPByDID) | **GET** /screening/travel_rule/vasp/{did} | Get VASP details
*TravelRuleApi* | [**getVASPs**](docs/apis/TravelRuleApi.md#getVASPs) | **GET** /screening/travel_rule/vasp | Get All VASPs
*TravelRuleApi* | [**getVaspForVault**](docs/apis/TravelRuleApi.md#getVaspForVault) | **GET** /screening/travel_rule/vault/{vaultAccountId}/vasp | Get assigned VASP to vault
*TravelRuleApi* | [**setVaspForVault**](docs/apis/TravelRuleApi.md#setVaspForVault) | **POST** /screening/travel_rule/vault/{vaultAccountId}/vasp | Assign VASP to vault
*TravelRuleApi* | [**updateVasp**](docs/apis/TravelRuleApi.md#updateVasp) | **PUT** /screening/travel_rule/vasp/update | Add jsonDidKey to VASP details
*TravelRuleApi* | [**validateFullTravelRuleTransaction**](docs/apis/TravelRuleApi.md#validateFullTravelRuleTransaction) | **POST** /screening/travel_rule/transaction/validate/full | Validate Full Travel Rule Transaction
*TravelRuleApi* | [**validateTravelRuleTransaction**](docs/apis/TravelRuleApi.md#validateTravelRuleTransaction) | **POST** /screening/travel_rule/transaction/validate | Validate Travel Rule Transaction
*UTXOManagementApi* | [**getUtxoSelectionConfig**](docs/apis/UTXOManagementApi.md#getUtxoSelectionConfig) | **GET** /utxo_management/selection_config | Get UTXO selection config
*UTXOManagementApi* | [**getUtxos**](docs/apis/UTXOManagementApi.md#getUtxos) | **GET** /utxo_management/{vaultAccountId}/{assetId}/unspent_outputs | List unspent outputs (UTXOs)
*UTXOManagementApi* | [**getVaultAssetUtxoSelectionConfig**](docs/apis/UTXOManagementApi.md#getVaultAssetUtxoSelectionConfig) | **GET** /utxo_management/{vaultAccountId}/{assetId}/selection_config | Get vault and asset UTXO selection config
*UTXOManagementApi* | [**updateUtxoLabels**](docs/apis/UTXOManagementApi.md#updateUtxoLabels) | **PATCH** /utxo_management/{vaultAccountId}/{assetId}/labels | Attach or detach labels to/from UTXOs
*UTXOManagementApi* | [**upsertUtxoSelectionConfig**](docs/apis/UTXOManagementApi.md#upsertUtxoSelectionConfig) | **PUT** /utxo_management/selection_config | Upsert UTXO selection config
*UTXOManagementApi* | [**upsertVaultAssetUtxoSelectionConfig**](docs/apis/UTXOManagementApi.md#upsertVaultAssetUtxoSelectionConfig) | **PUT** /utxo_management/{vaultAccountId}/{assetId}/selection_config | Upsert vault and asset UTXO selection config
*UserGroupsApi* | [**createUserGroup**](docs/apis/UserGroupsApi.md#createUserGroup) | **POST** /management/user_groups | Create user group
*UserGroupsApi* | [**deleteUserGroup**](docs/apis/UserGroupsApi.md#deleteUserGroup) | **DELETE** /management/user_groups/{groupId} | Delete user group
*UserGroupsApi* | [**getUserGroup**](docs/apis/UserGroupsApi.md#getUserGroup) | **GET** /management/user_groups/{groupId} | Get user group
*UserGroupsApi* | [**getUserGroups**](docs/apis/UserGroupsApi.md#getUserGroups) | **GET** /management/user_groups | List user groups
*UserGroupsApi* | [**updateUserGroup**](docs/apis/UserGroupsApi.md#updateUserGroup) | **PUT** /management/user_groups/{groupId} | Update user group
*UsersApi* | [**getUsers**](docs/apis/UsersApi.md#getUsers) | **GET** /users | List users
*VaultsApi* | [**activateAssetForVaultAccount**](docs/apis/VaultsApi.md#activateAssetForVaultAccount) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/activate | Activate a wallet in a vault account
*VaultsApi* | [**activateUsdcGatewayWallet**](docs/apis/VaultsApi.md#activateUsdcGatewayWallet) | **POST** /vault/accounts/{vaultAccountId}/usdc_gateway/activate | Activate a USDC Gateway wallet
*VaultsApi* | [**attachOrDetachTagsFromVaultAccounts**](docs/apis/VaultsApi.md#attachOrDetachTagsFromVaultAccounts) | **POST** /vault/accounts/attached_tags | Attach or detach tags from vault accounts
*VaultsApi* | [**createLegacyAddress**](docs/apis/VaultsApi.md#createLegacyAddress) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/create_legacy | Convert a segwit address to legacy format
*VaultsApi* | [**createMultipleAccounts**](docs/apis/VaultsApi.md#createMultipleAccounts) | **POST** /vault/accounts/bulk | Bulk creation of new vault accounts
*VaultsApi* | [**createMultipleDepositAddresses**](docs/apis/VaultsApi.md#createMultipleDepositAddresses) | **POST** /vault/accounts/addresses/bulk | Bulk creation of new deposit addresses
*VaultsApi* | [**createOmnibusAddresses**](docs/apis/VaultsApi.md#createOmnibusAddresses) | **POST** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses/bulk | Create omnibus deposit addresses
*VaultsApi* | [**createVaultAccount**](docs/apis/VaultsApi.md#createVaultAccount) | **POST** /vault/accounts | Create a new vault account
*VaultsApi* | [**createVaultAccountAsset**](docs/apis/VaultsApi.md#createVaultAccountAsset) | **POST** /vault/accounts/{vaultAccountId}/{assetId} | Create a new vault wallet
*VaultsApi* | [**createVaultAccountAssetAddress**](docs/apis/VaultsApi.md#createVaultAccountAssetAddress) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Create new asset deposit address
*VaultsApi* | [**deactivateUsdcGatewayWallet**](docs/apis/VaultsApi.md#deactivateUsdcGatewayWallet) | **POST** /vault/accounts/{vaultAccountId}/usdc_gateway/deactivate | Deactivate a USDC Gateway wallet
*VaultsApi* | [**disableUsdcGatewayDepositAutomationSchedule**](docs/apis/VaultsApi.md#disableUsdcGatewayDepositAutomationSchedule) | **DELETE** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation/{automationId} | Stop a USDC Gateway deposit automation\&#39;s schedule
*VaultsApi* | [**getAssetWallets**](docs/apis/VaultsApi.md#getAssetWallets) | **GET** /vault/asset_wallets | Get vault wallets (Paginated)
*VaultsApi* | [**getCreateMultipleDepositAddressesJobStatus**](docs/apis/VaultsApi.md#getCreateMultipleDepositAddressesJobStatus) | **GET** /vault/accounts/addresses/bulk/{jobId} | Get the job status of the bulk deposit address creation
*VaultsApi* | [**getCreateMultipleVaultAccountsJobStatus**](docs/apis/VaultsApi.md#getCreateMultipleVaultAccountsJobStatus) | **GET** /vault/accounts/bulk/{jobId} | Get job status of bulk creation of new vault accounts
*VaultsApi* | [**getMaxBipIndexUsed**](docs/apis/VaultsApi.md#getMaxBipIndexUsed) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/max_bip44_index_used | Get maximum BIP44 index used
*VaultsApi* | [**getMaxSpendableAmount**](docs/apis/VaultsApi.md#getMaxSpendableAmount) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/max_spendable_amount | Get max spendable amount in a transaction
*VaultsApi* | [**getOmnibusAddresses**](docs/apis/VaultsApi.md#getOmnibusAddresses) | **GET** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses | List omnibus deposit addresses
*VaultsApi* | [**getOmnibusBalances**](docs/apis/VaultsApi.md#getOmnibusBalances) | **GET** /vault/accounts/{vaultAccountId}/omnibus/EVM/{assetId}/balances | List omnibus deposit address balances
*VaultsApi* | [**getPagedVaultAccounts**](docs/apis/VaultsApi.md#getPagedVaultAccounts) | **GET** /vault/accounts_paged | Get vault accounts (Paginated)
*VaultsApi* | [**getPublicKeyInfo**](docs/apis/VaultsApi.md#getPublicKeyInfo) | **GET** /vault/public_key_info | Get the public key for a derivation path
*VaultsApi* | [**getPublicKeyInfoForAddress**](docs/apis/VaultsApi.md#getPublicKeyInfoForAddress) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get an asset\&#39;s public key
*VaultsApi* | [**getUnspentInputs**](docs/apis/VaultsApi.md#getUnspentInputs) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/unspent_inputs | Get UTXO unspent inputs information
*VaultsApi* | [**getUsdcGatewayDepositAutomation**](docs/apis/VaultsApi.md#getUsdcGatewayDepositAutomation) | **GET** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation | Read the USDC Gateway deposit automations for a vault account
*VaultsApi* | [**getUsdcGatewayWalletInfo**](docs/apis/VaultsApi.md#getUsdcGatewayWalletInfo) | **GET** /vault/accounts/{vaultAccountId}/usdc_gateway | Get USDC Gateway wallet info
*VaultsApi* | [**getVaultAccount**](docs/apis/VaultsApi.md#getVaultAccount) | **GET** /vault/accounts/{vaultAccountId} | Get a vault account by ID
*VaultsApi* | [**getVaultAccountAsset**](docs/apis/VaultsApi.md#getVaultAccountAsset) | **GET** /vault/accounts/{vaultAccountId}/{assetId} | Get the asset balance for a vault account
*VaultsApi* | [**getVaultAccountAssetAddresses**](docs/apis/VaultsApi.md#getVaultAccountAssetAddresses) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Get asset addresses
*VaultsApi* | [**getVaultAccountAssetAddressesPaginated**](docs/apis/VaultsApi.md#getVaultAccountAssetAddressesPaginated) | **GET** /vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated | Get addresses (Paginated)
*VaultsApi* | [**getVaultAccounts**](docs/apis/VaultsApi.md#getVaultAccounts) | **GET** /vault/accounts | Get vault accounts
*VaultsApi* | [**getVaultAssets**](docs/apis/VaultsApi.md#getVaultAssets) | **GET** /vault/assets | Get asset balance for chosen assets
*VaultsApi* | [**getVaultBalanceByAsset**](docs/apis/VaultsApi.md#getVaultBalanceByAsset) | **GET** /vault/assets/{assetId} | Get vault balance by an asset
*VaultsApi* | [**hideVaultAccount**](docs/apis/VaultsApi.md#hideVaultAccount) | **POST** /vault/accounts/{vaultAccountId}/hide | Hide a vault account in the console
*VaultsApi* | [**lookupVaultByAddress**](docs/apis/VaultsApi.md#lookupVaultByAddress) | **GET** /vault/lookup_by_address | Look up a vault account by blockchain address
*VaultsApi* | [**registerTempoOmnibusWallet**](docs/apis/VaultsApi.md#registerTempoOmnibusWallet) | **POST** /vault/accounts/{vaultAccountId}/omnibus/TEMPO/{assetId}/register | Register a Tempo omnibus wallet
*VaultsApi* | [**setCustomerRefIdForAddress**](docs/apis/VaultsApi.md#setCustomerRefIdForAddress) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/set_customer_ref_id | Assign AML customer reference ID
*VaultsApi* | [**setUsdcGatewayDepositAutomation**](docs/apis/VaultsApi.md#setUsdcGatewayDepositAutomation) | **POST** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation | Set up a USDC Gateway deposit automation for a vault account
*VaultsApi* | [**setVaultAccountAutoFuel**](docs/apis/VaultsApi.md#setVaultAccountAutoFuel) | **POST** /vault/accounts/{vaultAccountId}/set_auto_fuel | Set auto fueling to on or off
*VaultsApi* | [**setVaultAccountCustomerRefId**](docs/apis/VaultsApi.md#setVaultAccountCustomerRefId) | **POST** /vault/accounts/{vaultAccountId}/set_customer_ref_id | Set an AML/KYT ID for a vault account
*VaultsApi* | [**triggerOmnibusSweep**](docs/apis/VaultsApi.md#triggerOmnibusSweep) | **POST** /vault/accounts/{vaultAccountId}/omnibus/EVM/{assetId}/sweep | Sweep omnibus deposit addresses
*VaultsApi* | [**unhideVaultAccount**](docs/apis/VaultsApi.md#unhideVaultAccount) | **POST** /vault/accounts/{vaultAccountId}/unhide | Unhide a vault account in the console
*VaultsApi* | [**updateOmnibusAddressDescription**](docs/apis/VaultsApi.md#updateOmnibusAddressDescription) | **PATCH** /vault/accounts/{vaultAccountId}/omnibus/{protocol}/{assetId}/addresses/{addressIndex} | Update an omnibus deposit address description
*VaultsApi* | [**updateUsdcGatewayDepositAutomation**](docs/apis/VaultsApi.md#updateUsdcGatewayDepositAutomation) | **PATCH** /vault/accounts/{vaultAccountId}/virtual_asset_wallet/usdc_gateway/deposit_automation/{automationId} | Change a USDC Gateway deposit automation
*VaultsApi* | [**updateVaultAccount**](docs/apis/VaultsApi.md#updateVaultAccount) | **PUT** /vault/accounts/{vaultAccountId} | Rename a vault account
*VaultsApi* | [**updateVaultAccountAssetAddress**](docs/apis/VaultsApi.md#updateVaultAccountAssetAddress) | **PUT** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId} | Update address description
*VaultsApi* | [**updateVaultAccountAssetBalance**](docs/apis/VaultsApi.md#updateVaultAccountAssetBalance) | **POST** /vault/accounts/{vaultAccountId}/{assetId}/balance | Refresh asset balance data
*Web3ConnectionsApi* | [**create**](docs/apis/Web3ConnectionsApi.md#create) | **POST** /connections/wc | Create a new Web3 connection.
*Web3ConnectionsApi* | [**get**](docs/apis/Web3ConnectionsApi.md#get) | **GET** /connections | List all open Web3 connections.
*Web3ConnectionsApi* | [**remove**](docs/apis/Web3ConnectionsApi.md#remove) | **DELETE** /connections/wc/{id} | Remove an existing Web3 connection.
*Web3ConnectionsApi* | [**submit**](docs/apis/Web3ConnectionsApi.md#submit) | **PUT** /connections/wc/{id} | Respond to a pending Web3 connection request.
*WebhooksApi* | [**resendTransactionWebhooks**](docs/apis/WebhooksApi.md#resendTransactionWebhooks) | **POST** /webhooks/resend/{txId} | Resend webhooks for a transaction by ID
*WebhooksApi* | [**resendWebhooks**](docs/apis/WebhooksApi.md#resendWebhooks) | **POST** /webhooks/resend | Resend failed webhooks
*WebhooksV2Api* | [**createWebhook**](docs/apis/WebhooksV2Api.md#createWebhook) | **POST** /webhooks | Create a new webhook
*WebhooksV2Api* | [**createWebhookCustomHeaders**](docs/apis/WebhooksV2Api.md#createWebhookCustomHeaders) | **POST** /webhooks_settings/custom_headers | Create a custom headers set
*WebhooksV2Api* | [**createWebhookMtlsConfig**](docs/apis/WebhooksV2Api.md#createWebhookMtlsConfig) | **POST** /webhooks_settings/mtls | Create an mTLS configuration
*WebhooksV2Api* | [**createWebhookOauth**](docs/apis/WebhooksV2Api.md#createWebhookOauth) | **POST** /webhooks_settings/oauth | Create OAuth credentials
*WebhooksV2Api* | [**deleteWebhook**](docs/apis/WebhooksV2Api.md#deleteWebhook) | **DELETE** /webhooks/{webhookId} | Delete webhook
*WebhooksV2Api* | [**deleteWebhookCustomHeaders**](docs/apis/WebhooksV2Api.md#deleteWebhookCustomHeaders) | **DELETE** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Delete a custom headers set
*WebhooksV2Api* | [**deleteWebhookMtlsConfig**](docs/apis/WebhooksV2Api.md#deleteWebhookMtlsConfig) | **DELETE** /webhooks_settings/mtls/{webhookMtlsId} | Delete an mTLS configuration
*WebhooksV2Api* | [**deleteWebhookOauth**](docs/apis/WebhooksV2Api.md#deleteWebhookOauth) | **DELETE** /webhooks_settings/oauth/{webhookOauthId} | Delete OAuth credentials
*WebhooksV2Api* | [**getMetrics**](docs/apis/WebhooksV2Api.md#getMetrics) | **GET** /webhooks/{webhookId}/metrics/{metricName} | Get webhook metrics
*WebhooksV2Api* | [**getMtlsCsr**](docs/apis/WebhooksV2Api.md#getMtlsCsr) | **GET** /webhooks_settings/mtls_csr | Get mTLS CSR
*WebhooksV2Api* | [**getNotification**](docs/apis/WebhooksV2Api.md#getNotification) | **GET** /webhooks/{webhookId}/notifications/{notificationId} | Get notification by id
*WebhooksV2Api* | [**getNotificationAttempts**](docs/apis/WebhooksV2Api.md#getNotificationAttempts) | **GET** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts
*WebhooksV2Api* | [**getNotifications**](docs/apis/WebhooksV2Api.md#getNotifications) | **GET** /webhooks/{webhookId}/notifications | Get all notifications by webhook id
*WebhooksV2Api* | [**getResendByQueryJobStatus**](docs/apis/WebhooksV2Api.md#getResendByQueryJobStatus) | **GET** /webhooks/{webhookId}/notifications/resend_by_query/jobs/{jobId} | Get resend by query job status
*WebhooksV2Api* | [**getResendJobStatus**](docs/apis/WebhooksV2Api.md#getResendJobStatus) | **GET** /webhooks/{webhookId}/notifications/resend_failed/jobs/{jobId} | Get resend job status
*WebhooksV2Api* | [**getWebhook**](docs/apis/WebhooksV2Api.md#getWebhook) | **GET** /webhooks/{webhookId} | Get webhook by id
*WebhooksV2Api* | [**getWebhookCustomHeaders**](docs/apis/WebhooksV2Api.md#getWebhookCustomHeaders) | **GET** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Get a custom headers set by id
*WebhooksV2Api* | [**getWebhookCustomHeadersList**](docs/apis/WebhooksV2Api.md#getWebhookCustomHeadersList) | **GET** /webhooks_settings/custom_headers | Get all custom headers sets
*WebhooksV2Api* | [**getWebhookMtlsConfig**](docs/apis/WebhooksV2Api.md#getWebhookMtlsConfig) | **GET** /webhooks_settings/mtls/{webhookMtlsId} | Get an mTLS configuration by id
*WebhooksV2Api* | [**getWebhookMtlsConfigs**](docs/apis/WebhooksV2Api.md#getWebhookMtlsConfigs) | **GET** /webhooks_settings/mtls | List the uploaded mTLS configurations
*WebhooksV2Api* | [**getWebhookOauth**](docs/apis/WebhooksV2Api.md#getWebhookOauth) | **GET** /webhooks_settings/oauth/{webhookOauthId} | Get OAuth credentials by id
*WebhooksV2Api* | [**getWebhookOauths**](docs/apis/WebhooksV2Api.md#getWebhookOauths) | **GET** /webhooks_settings/oauth | Get all OAuth credentials
*WebhooksV2Api* | [**getWebhooks**](docs/apis/WebhooksV2Api.md#getWebhooks) | **GET** /webhooks | Get all webhooks
*WebhooksV2Api* | [**resendFailedNotifications**](docs/apis/WebhooksV2Api.md#resendFailedNotifications) | **POST** /webhooks/{webhookId}/notifications/resend_failed | Resend failed notifications
*WebhooksV2Api* | [**resendNotificationById**](docs/apis/WebhooksV2Api.md#resendNotificationById) | **POST** /webhooks/{webhookId}/notifications/{notificationId}/resend | Resend notification by id
*WebhooksV2Api* | [**resendNotificationsByQuery**](docs/apis/WebhooksV2Api.md#resendNotificationsByQuery) | **POST** /webhooks/{webhookId}/notifications/resend_by_query | Resend notifications by query
*WebhooksV2Api* | [**resendNotificationsByResourceId**](docs/apis/WebhooksV2Api.md#resendNotificationsByResourceId) | **POST** /webhooks/{webhookId}/notifications/resend_by_resource | Resend notifications by resource Id
*WebhooksV2Api* | [**revokeWebhookOauthKey**](docs/apis/WebhooksV2Api.md#revokeWebhookOauthKey) | **POST** /webhooks_settings/oauth/{webhookOauthId}/revoke_key | Revoke a signing key of OAuth credentials
*WebhooksV2Api* | [**rotateWebhookOauthKey**](docs/apis/WebhooksV2Api.md#rotateWebhookOauthKey) | **POST** /webhooks_settings/oauth/{webhookOauthId}/rotate_key | Rotate the signing key of OAuth credentials
*WebhooksV2Api* | [**updateWebhook**](docs/apis/WebhooksV2Api.md#updateWebhook) | **PATCH** /webhooks/{webhookId} | Update webhook
*WebhooksV2Api* | [**updateWebhookCustomHeaders**](docs/apis/WebhooksV2Api.md#updateWebhookCustomHeaders) | **PATCH** /webhooks_settings/custom_headers/{webhookCustomHeadersId} | Update a custom headers set
*WebhooksV2Api* | [**updateWebhookMtlsConfig**](docs/apis/WebhooksV2Api.md#updateWebhookMtlsConfig) | **PATCH** /webhooks_settings/mtls/{webhookMtlsId} | Update an mTLS configuration
*WebhooksV2Api* | [**updateWebhookOauth**](docs/apis/WebhooksV2Api.md#updateWebhookOauth) | **PATCH** /webhooks_settings/oauth/{webhookOauthId} | Update OAuth credentials
*WhitelistIpAddressesApi* | [**getWhitelistIpAddresses**](docs/apis/WhitelistIpAddressesApi.md#getWhitelistIpAddresses) | **GET** /management/api_users/{userId}/whitelist_ip_addresses | Get whitelisted ip addresses for an API Key
*WorkspaceApi* | [**freezeWorkspace**](docs/apis/WorkspaceApi.md#freezeWorkspace) | **POST** /workspace/freeze | Freeze
*WorkspaceApi* | [**getWorkspace**](docs/apis/WorkspaceApi.md#getWorkspace) | **GET** /workspace | Get workspace
*WorkspaceStatusApi* | [**getWorkspaceStatus**](docs/apis/WorkspaceStatusApi.md#getWorkspaceStatus) | **GET** /management/workspace_status | Returns current workspace status


## Documentation for Models

 - [APIUser](docs/models/APIUser.md)
 - [APIUsers](docs/models/APIUsers.md)
 - [AbaPaymentInfo](docs/models/AbaPaymentInfo.md)
 - [AbiFunction](docs/models/AbiFunction.md)
 - [AcceptFindingRequest](docs/models/AcceptFindingRequest.md)
 - [AccessRegistryAddressItem](docs/models/AccessRegistryAddressItem.md)
 - [AccessRegistryCurrentStateResponse](docs/models/AccessRegistryCurrentStateResponse.md)
 - [AccessRegistryCurrentStateResponse2](docs/models/AccessRegistryCurrentStateResponse2.md)
 - [AccessRegistrySummaryResponse](docs/models/AccessRegistrySummaryResponse.md)
 - [AccessType](docs/models/AccessType.md)
 - [AccessTypeResponse](docs/models/AccessTypeResponse.md)
 - [Account](docs/models/Account.md)
 - [AccountAccess](docs/models/AccountAccess.md)
 - [AccountAccessResponse](docs/models/AccountAccessResponse.md)
 - [AccountBase](docs/models/AccountBase.md)
 - [AccountBasedAccessProvider](docs/models/AccountBasedAccessProvider.md)
 - [AccountBasedAccessProviderInfo](docs/models/AccountBasedAccessProviderInfo.md)
 - [AccountConfig](docs/models/AccountConfig.md)
 - [AccountHolderDetails](docs/models/AccountHolderDetails.md)
 - [AccountIdentifier](docs/models/AccountIdentifier.md)
 - [AccountReference](docs/models/AccountReference.md)
 - [AccountType](docs/models/AccountType.md)
 - [AccountType2](docs/models/AccountType2.md)
 - [AchAccountType](docs/models/AchAccountType.md)
 - [AchAddress](docs/models/AchAddress.md)
 - [AchDestination](docs/models/AchDestination.md)
 - [AchPaymentInfo](docs/models/AchPaymentInfo.md)
 - [ActionRecord](docs/models/ActionRecord.md)
 - [ActivateBlockchainResponse](docs/models/ActivateBlockchainResponse.md)
 - [ActiveContractCreateArgument](docs/models/ActiveContractCreateArgument.md)
 - [ActiveContractCreatedEvent](docs/models/ActiveContractCreatedEvent.md)
 - [ActiveContractEntry](docs/models/ActiveContractEntry.md)
 - [ActiveContractEntryBody](docs/models/ActiveContractEntryBody.md)
 - [ActiveContractInterfaceView](docs/models/ActiveContractInterfaceView.md)
 - [ActiveContractsCumulativeFilter](docs/models/ActiveContractsCumulativeFilter.md)
 - [ActiveContractsCumulativeFilterIdentifierFilter](docs/models/ActiveContractsCumulativeFilterIdentifierFilter.md)
 - [ActiveContractsEventFormat](docs/models/ActiveContractsEventFormat.md)
 - [ActiveContractsFiltersByParty](docs/models/ActiveContractsFiltersByParty.md)
 - [ActiveContractsInterfaceFilter](docs/models/ActiveContractsInterfaceFilter.md)
 - [ActiveContractsInterfaceFilterBody](docs/models/ActiveContractsInterfaceFilterBody.md)
 - [ActiveContractsInterfaceFilterValue](docs/models/ActiveContractsInterfaceFilterValue.md)
 - [ActiveContractsPartyFilter](docs/models/ActiveContractsPartyFilter.md)
 - [ActiveContractsRequest](docs/models/ActiveContractsRequest.md)
 - [ActiveContractsRequestPayload](docs/models/ActiveContractsRequestPayload.md)
 - [ActiveContractsResponse](docs/models/ActiveContractsResponse.md)
 - [ActiveContractsTemplateFilter](docs/models/ActiveContractsTemplateFilter.md)
 - [ActiveContractsTemplateFilterBody](docs/models/ActiveContractsTemplateFilterBody.md)
 - [ActiveContractsTemplateFilterValue](docs/models/ActiveContractsTemplateFilterValue.md)
 - [ActiveContractsWildcardFilter](docs/models/ActiveContractsWildcardFilter.md)
 - [ActiveContractsWildcardFilterBody](docs/models/ActiveContractsWildcardFilterBody.md)
 - [ActiveContractsWildcardFilterValue](docs/models/ActiveContractsWildcardFilterValue.md)
 - [ActiveRolesMap](docs/models/ActiveRolesMap.md)
 - [ActiveRolesResponse](docs/models/ActiveRolesResponse.md)
 - [ActiveRolesResponse2](docs/models/ActiveRolesResponse2.md)
 - [AdapterProcessingResult](docs/models/AdapterProcessingResult.md)
 - [AddAbiRequestDto](docs/models/AddAbiRequestDto.md)
 - [AddAssetToExternalWalletRequest](docs/models/AddAssetToExternalWalletRequest.md)
 - [AddCollateralRequestBody](docs/models/AddCollateralRequestBody.md)
 - [AddConnectedAccountRequest](docs/models/AddConnectedAccountRequest.md)
 - [AddConnectedAccountResponse](docs/models/AddConnectedAccountResponse.md)
 - [AddContractAssetRequest](docs/models/AddContractAssetRequest.md)
 - [AddCosignerRequest](docs/models/AddCosignerRequest.md)
 - [AddCosignerResponse](docs/models/AddCosignerResponse.md)
 - [AddExchangeAccountRequest](docs/models/AddExchangeAccountRequest.md)
 - [AddExchangeAccountResponse](docs/models/AddExchangeAccountResponse.md)
 - [AddedConnectedAccountItem](docs/models/AddedConnectedAccountItem.md)
 - [AdditionalInfo](docs/models/AdditionalInfo.md)
 - [AdditionalInfoRequest](docs/models/AdditionalInfoRequest.md)
 - [AdditionalInfoRequestAdditionalInfo](docs/models/AdditionalInfoRequestAdditionalInfo.md)
 - [AddressBalanceItemDto](docs/models/AddressBalanceItemDto.md)
 - [AddressBalancePagedResponse](docs/models/AddressBalancePagedResponse.md)
 - [AddressBalancePagedResponse2](docs/models/AddressBalancePagedResponse2.md)
 - [AddressNotAvailableError](docs/models/AddressNotAvailableError.md)
 - [AddressRegistryAddVaultOptOutsRequest](docs/models/AddressRegistryAddVaultOptOutsRequest.md)
 - [AddressRegistryAddVaultOptOutsRequestVaultAccountIdsInner](docs/models/AddressRegistryAddVaultOptOutsRequestVaultAccountIdsInner.md)
 - [AddressRegistryAddVaultOptOutsResponse](docs/models/AddressRegistryAddVaultOptOutsResponse.md)
 - [AddressRegistryCreateProofOfOwnershipRequest](docs/models/AddressRegistryCreateProofOfOwnershipRequest.md)
 - [AddressRegistryCreateProofOfOwnershipResponse](docs/models/AddressRegistryCreateProofOfOwnershipResponse.md)
 - [AddressRegistryCustomerRegistryResponse](docs/models/AddressRegistryCustomerRegistryResponse.md)
 - [AddressRegistryGetVaultOptOutResponse](docs/models/AddressRegistryGetVaultOptOutResponse.md)
 - [AddressRegistryLegalEntity](docs/models/AddressRegistryLegalEntity.md)
 - [AddressRegistryListVaultOptOutsResponse](docs/models/AddressRegistryListVaultOptOutsResponse.md)
 - [AddressRegistryRemoveAllVaultOptOutsResponse](docs/models/AddressRegistryRemoveAllVaultOptOutsResponse.md)
 - [AddressRegistryRemoveVaultOptOutResponse](docs/models/AddressRegistryRemoveVaultOptOutResponse.md)
 - [AddressRegistryTenantRegistryResponse](docs/models/AddressRegistryTenantRegistryResponse.md)
 - [AddressRegistryVaultListOrder](docs/models/AddressRegistryVaultListOrder.md)
 - [AddressRegistryVaultOptOutItem](docs/models/AddressRegistryVaultOptOutItem.md)
 - [AddressRegistryVerifyProofOfOwnershipRequest](docs/models/AddressRegistryVerifyProofOfOwnershipRequest.md)
 - [AddressRegistryVerifyProofOfOwnershipResponse](docs/models/AddressRegistryVerifyProofOfOwnershipResponse.md)
 - [AddressReverseLookupResponse](docs/models/AddressReverseLookupResponse.md)
 - [AddressesFilters](docs/models/AddressesFilters.md)
 - [AlertExposureTypeEnum](docs/models/AlertExposureTypeEnum.md)
 - [AlertLevelEnum](docs/models/AlertLevelEnum.md)
 - [AllowListPayload](docs/models/AllowListPayload.md)
 - [AllowlistEntry](docs/models/AllowlistEntry.md)
 - [AllowlistEntryProviderMetadata](docs/models/AllowlistEntryProviderMetadata.md)
 - [AllowlistEntryResponse](docs/models/AllowlistEntryResponse.md)
 - [AllowlistEntryStatus](docs/models/AllowlistEntryStatus.md)
 - [AllowlistMetadata](docs/models/AllowlistMetadata.md)
 - [AllowlistResponse](docs/models/AllowlistResponse.md)
 - [AmlAlert](docs/models/AmlAlert.md)
 - [AmlBypassReasonEnum](docs/models/AmlBypassReasonEnum.md)
 - [AmlMatchedRule](docs/models/AmlMatchedRule.md)
 - [AmlRegistrationResult](docs/models/AmlRegistrationResult.md)
 - [AmlRegistrationResultFullPayload](docs/models/AmlRegistrationResultFullPayload.md)
 - [AmlResult](docs/models/AmlResult.md)
 - [AmlScreeningResult](docs/models/AmlScreeningResult.md)
 - [AmlStatusEnum](docs/models/AmlStatusEnum.md)
 - [AmlVerdictManualRequest](docs/models/AmlVerdictManualRequest.md)
 - [AmlVerdictManualResponse](docs/models/AmlVerdictManualResponse.md)
 - [AmountAndChainDescriptor](docs/models/AmountAndChainDescriptor.md)
 - [AmountConfig](docs/models/AmountConfig.md)
 - [AmountConfigCurrency](docs/models/AmountConfigCurrency.md)
 - [AmountInfo](docs/models/AmountInfo.md)
 - [AmountOverTimeConfig](docs/models/AmountOverTimeConfig.md)
 - [AmountRange](docs/models/AmountRange.md)
 - [AmountRangeMinMax](docs/models/AmountRangeMinMax.md)
 - [AmountRangeMinMax2](docs/models/AmountRangeMinMax2.md)
 - [ApiUsersPaginatedResponse](docs/models/ApiUsersPaginatedResponse.md)
 - [ApprovalApiKey](docs/models/ApprovalApiKey.md)
 - [ApprovalApiPublicKey](docs/models/ApprovalApiPublicKey.md)
 - [ApprovalRequest](docs/models/ApprovalRequest.md)
 - [ApprovalRequestItem](docs/models/ApprovalRequestItem.md)
 - [ApproveApprovalRequest](docs/models/ApproveApprovalRequest.md)
 - [ApproversConfig](docs/models/ApproversConfig.md)
 - [ApproversConfigApprovalGroupsInner](docs/models/ApproversConfigApprovalGroupsInner.md)
 - [Apy](docs/models/Apy.md)
 - [ArsConfigResponse](docs/models/ArsConfigResponse.md)
 - [Asset](docs/models/Asset.md)
 - [AssetAlreadyExistHttpError](docs/models/AssetAlreadyExistHttpError.md)
 - [AssetAmount](docs/models/AssetAmount.md)
 - [AssetBadRequestErrorResponse](docs/models/AssetBadRequestErrorResponse.md)
 - [AssetClass](docs/models/AssetClass.md)
 - [AssetConfig](docs/models/AssetConfig.md)
 - [AssetConflictErrorResponse](docs/models/AssetConflictErrorResponse.md)
 - [AssetDetailsMetadata](docs/models/AssetDetailsMetadata.md)
 - [AssetDetailsOnchain](docs/models/AssetDetailsOnchain.md)
 - [AssetFeature](docs/models/AssetFeature.md)
 - [AssetForbiddenErrorResponse](docs/models/AssetForbiddenErrorResponse.md)
 - [AssetInternalServerErrorResponse](docs/models/AssetInternalServerErrorResponse.md)
 - [AssetMedia](docs/models/AssetMedia.md)
 - [AssetMediaAttributes](docs/models/AssetMediaAttributes.md)
 - [AssetMetadata](docs/models/AssetMetadata.md)
 - [AssetMetadataDto](docs/models/AssetMetadataDto.md)
 - [AssetMetadataRequest](docs/models/AssetMetadataRequest.md)
 - [AssetNotFoundErrorResponse](docs/models/AssetNotFoundErrorResponse.md)
 - [AssetNote](docs/models/AssetNote.md)
 - [AssetNoteRequest](docs/models/AssetNoteRequest.md)
 - [AssetOnchain](docs/models/AssetOnchain.md)
 - [AssetPriceForbiddenErrorResponse](docs/models/AssetPriceForbiddenErrorResponse.md)
 - [AssetPriceNotFoundErrorResponse](docs/models/AssetPriceNotFoundErrorResponse.md)
 - [AssetPriceResponse](docs/models/AssetPriceResponse.md)
 - [AssetResponse](docs/models/AssetResponse.md)
 - [AssetScope](docs/models/AssetScope.md)
 - [AssetTypeResponse](docs/models/AssetTypeResponse.md)
 - [AssetTypesConfig](docs/models/AssetTypesConfig.md)
 - [AssetWallet](docs/models/AssetWallet.md)
 - [AssignVaultsToLegalEntityRequest](docs/models/AssignVaultsToLegalEntityRequest.md)
 - [AssignVaultsToLegalEntityResponse](docs/models/AssignVaultsToLegalEntityResponse.md)
 - [AttachDetachUtxoLabelsRequest](docs/models/AttachDetachUtxoLabelsRequest.md)
 - [AttachDetachUtxoLabelsResponse](docs/models/AttachDetachUtxoLabelsResponse.md)
 - [AuditEventTypeEnum](docs/models/AuditEventTypeEnum.md)
 - [AuditLogData](docs/models/AuditLogData.md)
 - [AuditLogEntry](docs/models/AuditLogEntry.md)
 - [AuditLogsData](docs/models/AuditLogsData.md)
 - [AuditorData](docs/models/AuditorData.md)
 - [AuthorizationGroups](docs/models/AuthorizationGroups.md)
 - [AuthorizationInfo](docs/models/AuthorizationInfo.md)
 - [AutoApproveProtectedTagsOnVaultCreation](docs/models/AutoApproveProtectedTagsOnVaultCreation.md)
 - [AutomationSettingsRequest](docs/models/AutomationSettingsRequest.md)
 - [AutomationSettingsResponse](docs/models/AutomationSettingsResponse.md)
 - [BalanceHistoryItemDto](docs/models/BalanceHistoryItemDto.md)
 - [BalanceHistoryPagedResponse](docs/models/BalanceHistoryPagedResponse.md)
 - [BalanceHistoryPagedResponse2](docs/models/BalanceHistoryPagedResponse2.md)
 - [BankAddress](docs/models/BankAddress.md)
 - [BaseProvider](docs/models/BaseProvider.md)
 - [BasicAddressRequest](docs/models/BasicAddressRequest.md)
 - [BlockInfo](docs/models/BlockInfo.md)
 - [Blockchain](docs/models/Blockchain.md)
 - [BlockchainAddress](docs/models/BlockchainAddress.md)
 - [BlockchainDeclaredProperties](docs/models/BlockchainDeclaredProperties.md)
 - [BlockchainDestination](docs/models/BlockchainDestination.md)
 - [BlockchainEnvironment](docs/models/BlockchainEnvironment.md)
 - [BlockchainExplorer](docs/models/BlockchainExplorer.md)
 - [BlockchainMedia](docs/models/BlockchainMedia.md)
 - [BlockchainMetadata](docs/models/BlockchainMetadata.md)
 - [BlockchainNotFoundErrorResponse](docs/models/BlockchainNotFoundErrorResponse.md)
 - [BlockchainOnchain](docs/models/BlockchainOnchain.md)
 - [BlockchainResponse](docs/models/BlockchainResponse.md)
 - [BlockchainRpcAuth](docs/models/BlockchainRpcAuth.md)
 - [BlockchainSortField](docs/models/BlockchainSortField.md)
 - [BlockchainStateFilter](docs/models/BlockchainStateFilter.md)
 - [BlockchainTransfer](docs/models/BlockchainTransfer.md)
 - [BpsFee](docs/models/BpsFee.md)
 - [BulkProofOfOwnership](docs/models/BulkProofOfOwnership.md)
 - [BulkSigningKey](docs/models/BulkSigningKey.md)
 - [BulkSigningKeyJob](docs/models/BulkSigningKeyJob.md)
 - [BulkTransfer](docs/models/BulkTransfer.md)
 - [BulkTransferAsset](docs/models/BulkTransferAsset.md)
 - [BulkTransferBase](docs/models/BulkTransferBase.md)
 - [BulkTransferBatch](docs/models/BulkTransferBatch.md)
 - [BulkTransferBatchesPagedResponse](docs/models/BulkTransferBatchesPagedResponse.md)
 - [BulkTransferDetails](docs/models/BulkTransferDetails.md)
 - [BulkTransferListItem](docs/models/BulkTransferListItem.md)
 - [BulkTransferListItemDetails](docs/models/BulkTransferListItemDetails.md)
 - [BulkTransferListSimulation](docs/models/BulkTransferListSimulation.md)
 - [BulkTransferListSimulationDetails](docs/models/BulkTransferListSimulationDetails.md)
 - [BulkTransferListStatus](docs/models/BulkTransferListStatus.md)
 - [BulkTransferListStatusFilter](docs/models/BulkTransferListStatusFilter.md)
 - [BulkTransferSimulation](docs/models/BulkTransferSimulation.md)
 - [BulkTransferSimulationBase](docs/models/BulkTransferSimulationBase.md)
 - [BulkTransferSimulationDetails](docs/models/BulkTransferSimulationDetails.md)
 - [BulkTransferValidationSummary](docs/models/BulkTransferValidationSummary.md)
 - [BulkTransfersPagedResponse](docs/models/BulkTransfersPagedResponse.md)
 - [BusinessEntityTypeEnum](docs/models/BusinessEntityTypeEnum.md)
 - [BusinessIdentification](docs/models/BusinessIdentification.md)
 - [ByorkConfigResponse](docs/models/ByorkConfigResponse.md)
 - [ByorkSetTimeoutsRequest](docs/models/ByorkSetTimeoutsRequest.md)
 - [ByorkSetVerdictEnum](docs/models/ByorkSetVerdictEnum.md)
 - [ByorkTimeoutRange](docs/models/ByorkTimeoutRange.md)
 - [ByorkVerdictEnum](docs/models/ByorkVerdictEnum.md)
 - [ByorkVerdictRequest](docs/models/ByorkVerdictRequest.md)
 - [ByorkVerdictResponse](docs/models/ByorkVerdictResponse.md)
 - [ByorkVerdictResponseStatusEnum](docs/models/ByorkVerdictResponseStatusEnum.md)
 - [BypassReasonEnum](docs/models/BypassReasonEnum.md)
 - [CallAccepted](docs/models/CallAccepted.md)
 - [CallbackHandler](docs/models/CallbackHandler.md)
 - [CallbackHandlerRequest](docs/models/CallbackHandlerRequest.md)
 - [CancelTransactionResponse](docs/models/CancelTransactionResponse.md)
 - [CantonCall](docs/models/CantonCall.md)
 - [CantonCallAllowListAdd](docs/models/CantonCallAllowListAdd.md)
 - [CantonCallAllowListRemove](docs/models/CantonCallAllowListRemove.md)
 - [CantonCallCreateCommand](docs/models/CantonCallCreateCommand.md)
 - [CantonCallCreateCommandItem](docs/models/CantonCallCreateCommandItem.md)
 - [CantonCallDetails](docs/models/CantonCallDetails.md)
 - [CantonCallEndInvestorInvite](docs/models/CantonCallEndInvestorInvite.md)
 - [CantonCallEndInvestorInviteCancel](docs/models/CantonCallEndInvestorInviteCancel.md)
 - [CantonCallEndInvestorOffboard](docs/models/CantonCallEndInvestorOffboard.md)
 - [CantonCallExerciseCommand](docs/models/CantonCallExerciseCommand.md)
 - [CantonCallExerciseCommandItem](docs/models/CantonCallExerciseCommandItem.md)
 - [CantonCallGeneric](docs/models/CantonCallGeneric.md)
 - [CantonCallGenericPayload](docs/models/CantonCallGenericPayload.md)
 - [CantonCallJsCommands](docs/models/CantonCallJsCommands.md)
 - [CantonCallJsCommandsCommandsInner](docs/models/CantonCallJsCommandsCommandsInner.md)
 - [CantonCallParticipantOnboarding](docs/models/CantonCallParticipantOnboarding.md)
 - [CantonDetails](docs/models/CantonDetails.md)
 - [CantonDomainEnum](docs/models/CantonDomainEnum.md)
 - [CantonGenericCallData](docs/models/CantonGenericCallData.md)
 - [CantonGenericCallDetails](docs/models/CantonGenericCallDetails.md)
 - [CantonOfferResponseDetails](docs/models/CantonOfferResponseDetails.md)
 - [CantonSettlementDetails](docs/models/CantonSettlementDetails.md)
 - [CantonVendorEnum](docs/models/CantonVendorEnum.md)
 - [ChainDescriptor](docs/models/ChainDescriptor.md)
 - [ChainInfoResponse](docs/models/ChainInfoResponse.md)
 - [ChannelDvnConfigWithConfirmations](docs/models/ChannelDvnConfigWithConfirmations.md)
 - [ChapsAddress](docs/models/ChapsAddress.md)
 - [ChapsDestination](docs/models/ChapsDestination.md)
 - [ChapsPaymentInfo](docs/models/ChapsPaymentInfo.md)
 - [CipsAddress](docs/models/CipsAddress.md)
 - [CipsDestination](docs/models/CipsDestination.md)
 - [CipsPaymentInfo](docs/models/CipsPaymentInfo.md)
 - [ClaimRewardsRequest](docs/models/ClaimRewardsRequest.md)
 - [CollectionBurnRequestDto](docs/models/CollectionBurnRequestDto.md)
 - [CollectionBurnResponseDto](docs/models/CollectionBurnResponseDto.md)
 - [CollectionDeployRequestDto](docs/models/CollectionDeployRequestDto.md)
 - [CollectionLinkDto](docs/models/CollectionLinkDto.md)
 - [CollectionMetadataDto](docs/models/CollectionMetadataDto.md)
 - [CollectionMintRequestDto](docs/models/CollectionMintRequestDto.md)
 - [CollectionMintResponseDto](docs/models/CollectionMintResponseDto.md)
 - [CollectionOwnershipResponse](docs/models/CollectionOwnershipResponse.md)
 - [CollectionTokenMetadataAttributeDto](docs/models/CollectionTokenMetadataAttributeDto.md)
 - [CollectionTokenMetadataDto](docs/models/CollectionTokenMetadataDto.md)
 - [CollectionType](docs/models/CollectionType.md)
 - [ComplianceRequirement](docs/models/ComplianceRequirement.md)
 - [ComplianceResultFullPayload](docs/models/ComplianceResultFullPayload.md)
 - [ComplianceResultStatusesEnum](docs/models/ComplianceResultStatusesEnum.md)
 - [ComplianceResults](docs/models/ComplianceResults.md)
 - [ComplianceScreeningResult](docs/models/ComplianceScreeningResult.md)
 - [ComplianceScreeningResultFullPayload](docs/models/ComplianceScreeningResultFullPayload.md)
 - [ComplianceScreeningStatusEnum](docs/models/ComplianceScreeningStatusEnum.md)
 - [ConfigChangeRequestStatus](docs/models/ConfigChangeRequestStatus.md)
 - [ConfigConversionOperationSnapshot](docs/models/ConfigConversionOperationSnapshot.md)
 - [ConfigDisbursementOperationSnapshot](docs/models/ConfigDisbursementOperationSnapshot.md)
 - [ConfigOperation](docs/models/ConfigOperation.md)
 - [ConfigOperationSnapshot](docs/models/ConfigOperationSnapshot.md)
 - [ConfigOperationStatus](docs/models/ConfigOperationStatus.md)
 - [ConfigTransferOperationSnapshot](docs/models/ConfigTransferOperationSnapshot.md)
 - [ConnectedAccount](docs/models/ConnectedAccount.md)
 - [ConnectedAccountApprovalStatus](docs/models/ConnectedAccountApprovalStatus.md)
 - [ConnectedAccountAssetType](docs/models/ConnectedAccountAssetType.md)
 - [ConnectedAccountBalances](docs/models/ConnectedAccountBalances.md)
 - [ConnectedAccountBalancesResponse](docs/models/ConnectedAccountBalancesResponse.md)
 - [ConnectedAccountCapability](docs/models/ConnectedAccountCapability.md)
 - [ConnectedAccountCredit](docs/models/ConnectedAccountCredit.md)
 - [ConnectedAccountErrorResponse](docs/models/ConnectedAccountErrorResponse.md)
 - [ConnectedAccountManifest](docs/models/ConnectedAccountManifest.md)
 - [ConnectedAccountRateResponse](docs/models/ConnectedAccountRateResponse.md)
 - [ConnectedAccountTotalBalance](docs/models/ConnectedAccountTotalBalance.md)
 - [ConnectedAccountTradingPair](docs/models/ConnectedAccountTradingPair.md)
 - [ConnectedAccountTradingPairSupportedType](docs/models/ConnectedAccountTradingPairSupportedType.md)
 - [ConnectedAccountTradingPairsResponse](docs/models/ConnectedAccountTradingPairsResponse.md)
 - [ConnectedAccountType](docs/models/ConnectedAccountType.md)
 - [ConnectedAccountsResponse](docs/models/ConnectedAccountsResponse.md)
 - [ConnectedSingleAccount](docs/models/ConnectedSingleAccount.md)
 - [ConnectedSingleAccountResponse](docs/models/ConnectedSingleAccountResponse.md)
 - [ConnectorStatusEnum](docs/models/ConnectorStatusEnum.md)
 - [ConnectorVerdictEnum](docs/models/ConnectorVerdictEnum.md)
 - [ConsoleUser](docs/models/ConsoleUser.md)
 - [ConsoleUsers](docs/models/ConsoleUsers.md)
 - [Contact](docs/models/Contact.md)
 - [ContactApprovalRequest](docs/models/ContactApprovalRequest.md)
 - [ContactTag](docs/models/ContactTag.md)
 - [ContactTagAttachmentPending](docs/models/ContactTagAttachmentPending.md)
 - [ContactsPagedResponse](docs/models/ContactsPagedResponse.md)
 - [ContractAbiResponseDto](docs/models/ContractAbiResponseDto.md)
 - [ContractAbiResponseDtoAbiInner](docs/models/ContractAbiResponseDtoAbiInner.md)
 - [ContractAddressResponse](docs/models/ContractAddressResponse.md)
 - [ContractAttributes](docs/models/ContractAttributes.md)
 - [ContractDataDecodeDataType](docs/models/ContractDataDecodeDataType.md)
 - [ContractDataDecodeError](docs/models/ContractDataDecodeError.md)
 - [ContractDataDecodeRequest](docs/models/ContractDataDecodeRequest.md)
 - [ContractDataDecodeRequestData](docs/models/ContractDataDecodeRequestData.md)
 - [ContractDataDecodeResponseParams](docs/models/ContractDataDecodeResponseParams.md)
 - [ContractDataDecodedResponse](docs/models/ContractDataDecodedResponse.md)
 - [ContractDataLogDataParam](docs/models/ContractDataLogDataParam.md)
 - [ContractDeployRequest](docs/models/ContractDeployRequest.md)
 - [ContractDeployResponse](docs/models/ContractDeployResponse.md)
 - [ContractDoc](docs/models/ContractDoc.md)
 - [ContractMetadataDto](docs/models/ContractMetadataDto.md)
 - [ContractMethodConfig](docs/models/ContractMethodConfig.md)
 - [ContractMethodPattern](docs/models/ContractMethodPattern.md)
 - [ContractTemplateDto](docs/models/ContractTemplateDto.md)
 - [ContractUploadRequest](docs/models/ContractUploadRequest.md)
 - [ContractWithAbiDto](docs/models/ContractWithAbiDto.md)
 - [ConversionConfigOperation](docs/models/ConversionConfigOperation.md)
 - [ConversionOperationConfigParams](docs/models/ConversionOperationConfigParams.md)
 - [ConversionOperationExecution](docs/models/ConversionOperationExecution.md)
 - [ConversionOperationExecutionOutput](docs/models/ConversionOperationExecutionOutput.md)
 - [ConversionOperationExecutionParams](docs/models/ConversionOperationExecutionParams.md)
 - [ConversionOperationExecutionParamsExecutionParams](docs/models/ConversionOperationExecutionParamsExecutionParams.md)
 - [ConversionOperationFailure](docs/models/ConversionOperationFailure.md)
 - [ConversionOperationPreview](docs/models/ConversionOperationPreview.md)
 - [ConversionOperationPreviewOutput](docs/models/ConversionOperationPreviewOutput.md)
 - [ConversionOperationType](docs/models/ConversionOperationType.md)
 - [ConversionValidationFailure](docs/models/ConversionValidationFailure.md)
 - [ConvertAssetsRequest](docs/models/ConvertAssetsRequest.md)
 - [ConvertAssetsResponse](docs/models/ConvertAssetsResponse.md)
 - [Cosigner](docs/models/Cosigner.md)
 - [CosignerApiUser](docs/models/CosignerApiUser.md)
 - [CosignerVersion](docs/models/CosignerVersion.md)
 - [CosignerVersionInstaller](docs/models/CosignerVersionInstaller.md)
 - [CosignersPaginatedResponse](docs/models/CosignersPaginatedResponse.md)
 - [CounterpartyGroup](docs/models/CounterpartyGroup.md)
 - [CounterpartyGroupsPaginatedResponse](docs/models/CounterpartyGroupsPaginatedResponse.md)
 - [CreateAPIUser](docs/models/CreateAPIUser.md)
 - [CreateAddressRequest](docs/models/CreateAddressRequest.md)
 - [CreateAddressResponse](docs/models/CreateAddressResponse.md)
 - [CreateAddressesReportRequest](docs/models/CreateAddressesReportRequest.md)
 - [CreateAssetsRequest](docs/models/CreateAssetsRequest.md)
 - [CreateBlockchainRequest](docs/models/CreateBlockchainRequest.md)
 - [CreateBlockchainResponse](docs/models/CreateBlockchainResponse.md)
 - [CreateBulkSigningKeys](docs/models/CreateBulkSigningKeys.md)
 - [CreateBulkSigningKeysResponse](docs/models/CreateBulkSigningKeysResponse.md)
 - [CreateBulkTransferRequest](docs/models/CreateBulkTransferRequest.md)
 - [CreateConfigOperationRequest](docs/models/CreateConfigOperationRequest.md)
 - [CreateConnectionRequest](docs/models/CreateConnectionRequest.md)
 - [CreateConnectionResponse](docs/models/CreateConnectionResponse.md)
 - [CreateConsoleUser](docs/models/CreateConsoleUser.md)
 - [CreateContractRequest](docs/models/CreateContractRequest.md)
 - [CreateConversionConfigOperationRequest](docs/models/CreateConversionConfigOperationRequest.md)
 - [CreateCounterpartyGroupRequest](docs/models/CreateCounterpartyGroupRequest.md)
 - [CreateDisbursementConfigOperationRequest](docs/models/CreateDisbursementConfigOperationRequest.md)
 - [CreateEarnActionRequest](docs/models/CreateEarnActionRequest.md)
 - [CreateEarnActionResponse](docs/models/CreateEarnActionResponse.md)
 - [CreateInternalTransferRequest](docs/models/CreateInternalTransferRequest.md)
 - [CreateInternalWalletAssetRequest](docs/models/CreateInternalWalletAssetRequest.md)
 - [CreateMultichainTokenRequest](docs/models/CreateMultichainTokenRequest.md)
 - [CreateMultipleAccountsRequest](docs/models/CreateMultipleAccountsRequest.md)
 - [CreateMultipleDepositAddressesJobStatus](docs/models/CreateMultipleDepositAddressesJobStatus.md)
 - [CreateMultipleDepositAddressesRequest](docs/models/CreateMultipleDepositAddressesRequest.md)
 - [CreateMultipleVaultAccountsJobStatus](docs/models/CreateMultipleVaultAccountsJobStatus.md)
 - [CreateNcwConnectionRequest](docs/models/CreateNcwConnectionRequest.md)
 - [CreateNetworkIdRequest](docs/models/CreateNetworkIdRequest.md)
 - [CreateOffersRequest](docs/models/CreateOffersRequest.md)
 - [CreateOmnibusAddressesRequest](docs/models/CreateOmnibusAddressesRequest.md)
 - [CreateOmnibusAddressesResponse](docs/models/CreateOmnibusAddressesResponse.md)
 - [CreateOrderRequest](docs/models/CreateOrderRequest.md)
 - [CreatePayoutRequest](docs/models/CreatePayoutRequest.md)
 - [CreateQuote](docs/models/CreateQuote.md)
 - [CreateQuoteScopeInner](docs/models/CreateQuoteScopeInner.md)
 - [CreateReportRequest](docs/models/CreateReportRequest.md)
 - [CreateReportResponse](docs/models/CreateReportResponse.md)
 - [CreateSigningKeyDto](docs/models/CreateSigningKeyDto.md)
 - [CreateSigningKeyDtoProofOfOwnership](docs/models/CreateSigningKeyDtoProofOfOwnership.md)
 - [CreateTagRequest](docs/models/CreateTagRequest.md)
 - [CreateTempoTransferRequest](docs/models/CreateTempoTransferRequest.md)
 - [CreateTempoTransferResponse](docs/models/CreateTempoTransferResponse.md)
 - [CreateTokenRequestDto](docs/models/CreateTokenRequestDto.md)
 - [CreateTokenRequestDtoCreateParams](docs/models/CreateTokenRequestDtoCreateParams.md)
 - [CreateTransactionResponse](docs/models/CreateTransactionResponse.md)
 - [CreateTransferConfigOperationRequest](docs/models/CreateTransferConfigOperationRequest.md)
 - [CreateUserGroupResponse](docs/models/CreateUserGroupResponse.md)
 - [CreateValidationKeyDto](docs/models/CreateValidationKeyDto.md)
 - [CreateValidationKeyResponseDto](docs/models/CreateValidationKeyResponseDto.md)
 - [CreateVaultAccountConnectionRequest](docs/models/CreateVaultAccountConnectionRequest.md)
 - [CreateVaultAccountRequest](docs/models/CreateVaultAccountRequest.md)
 - [CreateVaultAccountsReportRequest](docs/models/CreateVaultAccountsReportRequest.md)
 - [CreateVaultAssetResponse](docs/models/CreateVaultAssetResponse.md)
 - [CreateWalletRequest](docs/models/CreateWalletRequest.md)
 - [CreateWebhookCustomHeadersRequest](docs/models/CreateWebhookCustomHeadersRequest.md)
 - [CreateWebhookMtlsConfigRequest](docs/models/CreateWebhookMtlsConfigRequest.md)
 - [CreateWebhookOauthRequest](docs/models/CreateWebhookOauthRequest.md)
 - [CreateWebhookRequest](docs/models/CreateWebhookRequest.md)
 - [CreateWorkflowExecutionRequestParamsInner](docs/models/CreateWorkflowExecutionRequestParamsInner.md)
 - [CurrentCosignerVersion](docs/models/CurrentCosignerVersion.md)
 - [CustomRoutingDest](docs/models/CustomRoutingDest.md)
 - [DAppAddressConfig](docs/models/DAppAddressConfig.md)
 - [DVPSettlement](docs/models/DVPSettlement.md)
 - [DVPSettlementType](docs/models/DVPSettlementType.md)
 - [DecodedLog](docs/models/DecodedLog.md)
 - [DecodedLog2](docs/models/DecodedLog2.md)
 - [DefaultNetworkRoutingDest](docs/models/DefaultNetworkRoutingDest.md)
 - [Delegation](docs/models/Delegation.md)
 - [DelegationBlockchainPositionInfo](docs/models/DelegationBlockchainPositionInfo.md)
 - [DelegationSummary](docs/models/DelegationSummary.md)
 - [DeleteApprovalApiKeyResponse](docs/models/DeleteApprovalApiKeyResponse.md)
 - [DeleteNetworkConnectionResponse](docs/models/DeleteNetworkConnectionResponse.md)
 - [DeleteNetworkIdResponse](docs/models/DeleteNetworkIdResponse.md)
 - [DeleteWebhookCustomHeadersResponse](docs/models/DeleteWebhookCustomHeadersResponse.md)
 - [DeleteWebhookMtlsConfigResponse](docs/models/DeleteWebhookMtlsConfigResponse.md)
 - [DeleteWebhookOauthResponse](docs/models/DeleteWebhookOauthResponse.md)
 - [DeployLayerZeroAdaptersRequest](docs/models/DeployLayerZeroAdaptersRequest.md)
 - [DeployLayerZeroAdaptersResponse](docs/models/DeployLayerZeroAdaptersResponse.md)
 - [DeployableAddressResponse](docs/models/DeployableAddressResponse.md)
 - [DeployedContractNotFoundError](docs/models/DeployedContractNotFoundError.md)
 - [DeployedContractResponseDto](docs/models/DeployedContractResponseDto.md)
 - [DeployedContractsPaginatedResponse](docs/models/DeployedContractsPaginatedResponse.md)
 - [DepositFundsFromLinkedDDAResponse](docs/models/DepositFundsFromLinkedDDAResponse.md)
 - [DerivationPathConfig](docs/models/DerivationPathConfig.md)
 - [DesignatedSignersConfig](docs/models/DesignatedSignersConfig.md)
 - [Destination](docs/models/Destination.md)
 - [DestinationConfig](docs/models/DestinationConfig.md)
 - [DestinationTransferPeerPath](docs/models/DestinationTransferPeerPath.md)
 - [DestinationTransferPeerPathResponse](docs/models/DestinationTransferPeerPathResponse.md)
 - [DestinationType](docs/models/DestinationType.md)
 - [DirectAccess](docs/models/DirectAccess.md)
 - [DirectAccessProvider](docs/models/DirectAccessProvider.md)
 - [DirectAccessProviderInfo](docs/models/DirectAccessProviderInfo.md)
 - [DirectAccessResponse](docs/models/DirectAccessResponse.md)
 - [DirectAccessResponseInfo](docs/models/DirectAccessResponseInfo.md)
 - [DisbursementAmountInstruction](docs/models/DisbursementAmountInstruction.md)
 - [DisbursementConfigOperation](docs/models/DisbursementConfigOperation.md)
 - [DisbursementInstruction](docs/models/DisbursementInstruction.md)
 - [DisbursementInstructionOutput](docs/models/DisbursementInstructionOutput.md)
 - [DisbursementOperationConfigParams](docs/models/DisbursementOperationConfigParams.md)
 - [DisbursementOperationExecution](docs/models/DisbursementOperationExecution.md)
 - [DisbursementOperationExecutionOutput](docs/models/DisbursementOperationExecutionOutput.md)
 - [DisbursementOperationExecutionParams](docs/models/DisbursementOperationExecutionParams.md)
 - [DisbursementOperationExecutionParamsExecutionParams](docs/models/DisbursementOperationExecutionParamsExecutionParams.md)
 - [DisbursementOperationInput](docs/models/DisbursementOperationInput.md)
 - [DisbursementOperationPreview](docs/models/DisbursementOperationPreview.md)
 - [DisbursementOperationPreviewOutput](docs/models/DisbursementOperationPreviewOutput.md)
 - [DisbursementOperationPreviewOutputInstructionSetInner](docs/models/DisbursementOperationPreviewOutputInstructionSetInner.md)
 - [DisbursementOperationType](docs/models/DisbursementOperationType.md)
 - [DisbursementPercentageInstruction](docs/models/DisbursementPercentageInstruction.md)
 - [DisbursementValidationFailure](docs/models/DisbursementValidationFailure.md)
 - [DispatchPayoutResponse](docs/models/DispatchPayoutResponse.md)
 - [DraftResponse](docs/models/DraftResponse.md)
 - [DraftReviewAndValidationResponse](docs/models/DraftReviewAndValidationResponse.md)
 - [DropTransactionRequest](docs/models/DropTransactionRequest.md)
 - [DropTransactionResponse](docs/models/DropTransactionResponse.md)
 - [DtccOnboardingRejectPayload](docs/models/DtccOnboardingRejectPayload.md)
 - [DvnConfig](docs/models/DvnConfig.md)
 - [DvnConfigWithConfirmations](docs/models/DvnConfigWithConfirmations.md)
 - [EVMTokenCreateParamsDto](docs/models/EVMTokenCreateParamsDto.md)
 - [EarnAsset](docs/models/EarnAsset.md)
 - [EarnCurator](docs/models/EarnCurator.md)
 - [EarnMetadata](docs/models/EarnMetadata.md)
 - [EarnProvider](docs/models/EarnProvider.md)
 - [EditGasStationConfigurationResponse](docs/models/EditGasStationConfigurationResponse.md)
 - [EffectiveUtxoSelectionConfig](docs/models/EffectiveUtxoSelectionConfig.md)
 - [EmbeddedWallet](docs/models/EmbeddedWallet.md)
 - [EmbeddedWalletAccount](docs/models/EmbeddedWalletAccount.md)
 - [EmbeddedWalletAddressDetails](docs/models/EmbeddedWalletAddressDetails.md)
 - [EmbeddedWalletAlgoritm](docs/models/EmbeddedWalletAlgoritm.md)
 - [EmbeddedWalletAssetBalance](docs/models/EmbeddedWalletAssetBalance.md)
 - [EmbeddedWalletAssetResponse](docs/models/EmbeddedWalletAssetResponse.md)
 - [EmbeddedWalletAssetRewardInfo](docs/models/EmbeddedWalletAssetRewardInfo.md)
 - [EmbeddedWalletDevice](docs/models/EmbeddedWalletDevice.md)
 - [EmbeddedWalletDeviceKeySetupResponse](docs/models/EmbeddedWalletDeviceKeySetupResponse.md)
 - [EmbeddedWalletDeviceKeySetupResponseSetupStatusInner](docs/models/EmbeddedWalletDeviceKeySetupResponseSetupStatusInner.md)
 - [EmbeddedWalletLatestBackupKey](docs/models/EmbeddedWalletLatestBackupKey.md)
 - [EmbeddedWalletLatestBackupResponse](docs/models/EmbeddedWalletLatestBackupResponse.md)
 - [EmbeddedWalletPaginatedAddressesResponse](docs/models/EmbeddedWalletPaginatedAddressesResponse.md)
 - [EmbeddedWalletPaginatedAssetsResponse](docs/models/EmbeddedWalletPaginatedAssetsResponse.md)
 - [EmbeddedWalletPaginatedDevicesResponse](docs/models/EmbeddedWalletPaginatedDevicesResponse.md)
 - [EmbeddedWalletPaginatedWalletsResponse](docs/models/EmbeddedWalletPaginatedWalletsResponse.md)
 - [EmbeddedWalletRequiredAlgorithms](docs/models/EmbeddedWalletRequiredAlgorithms.md)
 - [EmbeddedWalletSetUpStatus](docs/models/EmbeddedWalletSetUpStatus.md)
 - [EmbeddedWalletSetupStatusResponse](docs/models/EmbeddedWalletSetupStatusResponse.md)
 - [EnableDevice](docs/models/EnableDevice.md)
 - [EnableWallet](docs/models/EnableWallet.md)
 - [EndInvestorPayload](docs/models/EndInvestorPayload.md)
 - [ErrorResponse](docs/models/ErrorResponse.md)
 - [ErrorResponseError](docs/models/ErrorResponseError.md)
 - [ErrorSchema](docs/models/ErrorSchema.md)
 - [EstimatedFeeDetails](docs/models/EstimatedFeeDetails.md)
 - [EstimatedNetworkFeeResponse](docs/models/EstimatedNetworkFeeResponse.md)
 - [EstimatedTransactionFeeResponse](docs/models/EstimatedTransactionFeeResponse.md)
 - [EthereumBlockchainData](docs/models/EthereumBlockchainData.md)
 - [EuropeanSEPAAddress](docs/models/EuropeanSEPAAddress.md)
 - [EuropeanSEPADestination](docs/models/EuropeanSEPADestination.md)
 - [ExchangeAccount](docs/models/ExchangeAccount.md)
 - [ExchangeAsset](docs/models/ExchangeAsset.md)
 - [ExchangeSettlementTransactionsResponse](docs/models/ExchangeSettlementTransactionsResponse.md)
 - [ExchangeTradingAccount](docs/models/ExchangeTradingAccount.md)
 - [ExchangeType](docs/models/ExchangeType.md)
 - [ExecutionConversionOperation](docs/models/ExecutionConversionOperation.md)
 - [ExecutionDisbursementOperation](docs/models/ExecutionDisbursementOperation.md)
 - [ExecutionOperationStatus](docs/models/ExecutionOperationStatus.md)
 - [ExecutionRequestBaseDetails](docs/models/ExecutionRequestBaseDetails.md)
 - [ExecutionRequestDetails](docs/models/ExecutionRequestDetails.md)
 - [ExecutionRequestDetailsType](docs/models/ExecutionRequestDetailsType.md)
 - [ExecutionResponseBaseDetails](docs/models/ExecutionResponseBaseDetails.md)
 - [ExecutionResponseDetails](docs/models/ExecutionResponseDetails.md)
 - [ExecutionScreeningOperation](docs/models/ExecutionScreeningOperation.md)
 - [ExecutionStepError](docs/models/ExecutionStepError.md)
 - [ExecutionStepStatusEnum](docs/models/ExecutionStepStatusEnum.md)
 - [ExecutionStepType](docs/models/ExecutionStepType.md)
 - [ExecutionTransferOperation](docs/models/ExecutionTransferOperation.md)
 - [Exposure](docs/models/Exposure.md)
 - [ExternalAccount](docs/models/ExternalAccount.md)
 - [ExternalAccountLocalBankAfrica](docs/models/ExternalAccountLocalBankAfrica.md)
 - [ExternalAccountMobileMoney](docs/models/ExternalAccountMobileMoney.md)
 - [ExternalAccountMobileMoneyProvider](docs/models/ExternalAccountMobileMoneyProvider.md)
 - [ExternalAccountMobileMoneyType](docs/models/ExternalAccountMobileMoneyType.md)
 - [ExternalAccountSenderInformation](docs/models/ExternalAccountSenderInformation.md)
 - [ExternalAccountType](docs/models/ExternalAccountType.md)
 - [ExternalWalletAsset](docs/models/ExternalWalletAsset.md)
 - [ExtraParameters](docs/models/ExtraParameters.md)
 - [Failure](docs/models/Failure.md)
 - [FailureReason](docs/models/FailureReason.md)
 - [FedwireAddress](docs/models/FedwireAddress.md)
 - [FedwireDestination](docs/models/FedwireDestination.md)
 - [FedwirePaymentInfo](docs/models/FedwirePaymentInfo.md)
 - [Fee](docs/models/Fee.md)
 - [FeeBreakdown](docs/models/FeeBreakdown.md)
 - [FeeInfo](docs/models/FeeInfo.md)
 - [FeeLevel](docs/models/FeeLevel.md)
 - [FeePayerInfo](docs/models/FeePayerInfo.md)
 - [FeePropertiesDetails](docs/models/FeePropertiesDetails.md)
 - [FeeTypeEnum](docs/models/FeeTypeEnum.md)
 - [FetchAbiRequestDto](docs/models/FetchAbiRequestDto.md)
 - [FiatAccount](docs/models/FiatAccount.md)
 - [FiatAccountType](docs/models/FiatAccountType.md)
 - [FiatAsset](docs/models/FiatAsset.md)
 - [FiatDestination](docs/models/FiatDestination.md)
 - [FiatPaymentMetadata](docs/models/FiatPaymentMetadata.md)
 - [FiatTransfer](docs/models/FiatTransfer.md)
 - [FindingInfo](docs/models/FindingInfo.md)
 - [FixedAmountTypeEnum](docs/models/FixedAmountTypeEnum.md)
 - [FixedFee](docs/models/FixedFee.md)
 - [FlowDirection](docs/models/FlowDirection.md)
 - [FokTimeInForce](docs/models/FokTimeInForce.md)
 - [FpsHkAddress](docs/models/FpsHkAddress.md)
 - [FpsHkDestination](docs/models/FpsHkDestination.md)
 - [FpsHkPaymentInfo](docs/models/FpsHkPaymentInfo.md)
 - [FpsUkAddress](docs/models/FpsUkAddress.md)
 - [FpsUkDestination](docs/models/FpsUkDestination.md)
 - [FpsUkPaymentInfo](docs/models/FpsUkPaymentInfo.md)
 - [FreezeTransactionResponse](docs/models/FreezeTransactionResponse.md)
 - [FunctionDoc](docs/models/FunctionDoc.md)
 - [Funds](docs/models/Funds.md)
 - [FundsAssessment](docs/models/FundsAssessment.md)
 - [FundsAssessmentStatus](docs/models/FundsAssessmentStatus.md)
 - [FundsAssessmentSummary](docs/models/FundsAssessmentSummary.md)
 - [FundsBalance](docs/models/FundsBalance.md)
 - [FundsFeeCheck](docs/models/FundsFeeCheck.md)
 - [FundsIssue](docs/models/FundsIssue.md)
 - [GasStationConfiguration](docs/models/GasStationConfiguration.md)
 - [GasStationConfigurationResponse](docs/models/GasStationConfigurationResponse.md)
 - [GasStationPropertiesResponse](docs/models/GasStationPropertiesResponse.md)
 - [GaslessInfo](docs/models/GaslessInfo.md)
 - [GasslessStandardConfigurations](docs/models/GasslessStandardConfigurations.md)
 - [GasslessStandardConfigurationsGaslessStandardConfigurationsValue](docs/models/GasslessStandardConfigurationsGaslessStandardConfigurationsValue.md)
 - [GenieChatMessage](docs/models/GenieChatMessage.md)
 - [GenieCreateSessionResponse](docs/models/GenieCreateSessionResponse.md)
 - [GenieSendMessageRequest](docs/models/GenieSendMessageRequest.md)
 - [GetAPIUsersResponse](docs/models/GetAPIUsersResponse.md)
 - [GetActionResponse](docs/models/GetActionResponse.md)
 - [GetActionsResponse](docs/models/GetActionsResponse.md)
 - [GetAuditLogsResponse](docs/models/GetAuditLogsResponse.md)
 - [GetAutomationSettingsResponse](docs/models/GetAutomationSettingsResponse.md)
 - [GetBillingInfoResponse](docs/models/GetBillingInfoResponse.md)
 - [GetBlockchainByIdResponse](docs/models/GetBlockchainByIdResponse.md)
 - [GetBulkSigningKeysJobsResponse](docs/models/GetBulkSigningKeysJobsResponse.md)
 - [GetByorkVerdictResponse](docs/models/GetByorkVerdictResponse.md)
 - [GetConnectedAccountsCredentialsPublicKeyResponse](docs/models/GetConnectedAccountsCredentialsPublicKeyResponse.md)
 - [GetConnectionsResponse](docs/models/GetConnectionsResponse.md)
 - [GetConsoleUsersResponse](docs/models/GetConsoleUsersResponse.md)
 - [GetContractsResponse](docs/models/GetContractsResponse.md)
 - [GetDeployableAddressRequest](docs/models/GetDeployableAddressRequest.md)
 - [GetExchangeAccountsCredentialsPublicKeyResponse](docs/models/GetExchangeAccountsCredentialsPublicKeyResponse.md)
 - [GetExternalWalletsResponse](docs/models/GetExternalWalletsResponse.md)
 - [GetFiatAccountsResponse](docs/models/GetFiatAccountsResponse.md)
 - [GetFilterParameter](docs/models/GetFilterParameter.md)
 - [GetFindingsExternalResponse](docs/models/GetFindingsExternalResponse.md)
 - [GetInternalWalletsResponse](docs/models/GetInternalWalletsResponse.md)
 - [GetLayerZeroDvnConfigResponse](docs/models/GetLayerZeroDvnConfigResponse.md)
 - [GetLayerZeroPeersResponse](docs/models/GetLayerZeroPeersResponse.md)
 - [GetLinkedCollectionsPaginatedResponse](docs/models/GetLinkedCollectionsPaginatedResponse.md)
 - [GetMaxBipIndexUsedResponse](docs/models/GetMaxBipIndexUsedResponse.md)
 - [GetMaxSpendableAmountResponse](docs/models/GetMaxSpendableAmountResponse.md)
 - [GetMpcKeysResponse](docs/models/GetMpcKeysResponse.md)
 - [GetNFTsResponse](docs/models/GetNFTsResponse.md)
 - [GetNetworkConnectionsResponse](docs/models/GetNetworkConnectionsResponse.md)
 - [GetNetworkIdsResponse](docs/models/GetNetworkIdsResponse.md)
 - [GetOmnibusBalancesResponse](docs/models/GetOmnibusBalancesResponse.md)
 - [GetOpportunitiesResponse](docs/models/GetOpportunitiesResponse.md)
 - [GetOrdersResponse](docs/models/GetOrdersResponse.md)
 - [GetOtaStatusResponse](docs/models/GetOtaStatusResponse.md)
 - [GetOwnershipTokensResponse](docs/models/GetOwnershipTokensResponse.md)
 - [GetPagedExchangeAccountsResponse](docs/models/GetPagedExchangeAccountsResponse.md)
 - [GetPagedExchangeAccountsResponsePaging](docs/models/GetPagedExchangeAccountsResponsePaging.md)
 - [GetPositionsResponse](docs/models/GetPositionsResponse.md)
 - [GetProvidersResponse](docs/models/GetProvidersResponse.md)
 - [GetRoutingPolicyAssetGroupsResponse](docs/models/GetRoutingPolicyAssetGroupsResponse.md)
 - [GetScreeningResultResponse](docs/models/GetScreeningResultResponse.md)
 - [GetSigningKeyResponseDto](docs/models/GetSigningKeyResponseDto.md)
 - [GetSupportedAssetsResponse](docs/models/GetSupportedAssetsResponse.md)
 - [GetTestWalletAddressResponse](docs/models/GetTestWalletAddressResponse.md)
 - [GetTransactionOperation](docs/models/GetTransactionOperation.md)
 - [GetTransactionsResponse](docs/models/GetTransactionsResponse.md)
 - [GetUnspentInputsResponse](docs/models/GetUnspentInputsResponse.md)
 - [GetUsersResponse](docs/models/GetUsersResponse.md)
 - [GetValidationKeyResponseDto](docs/models/GetValidationKeyResponseDto.md)
 - [GetVaultAccountAssetAddressesResponse](docs/models/GetVaultAccountAssetAddressesResponse.md)
 - [GetVaultAccountsResponse](docs/models/GetVaultAccountsResponse.md)
 - [GetVaultAssetsResponse](docs/models/GetVaultAssetsResponse.md)
 - [GetWhitelistIpAddressesResponse](docs/models/GetWhitelistIpAddressesResponse.md)
 - [GetWorkflowResponse](docs/models/GetWorkflowResponse.md)
 - [GetWorkspaceStatusResponse](docs/models/GetWorkspaceStatusResponse.md)
 - [GleifData](docs/models/GleifData.md)
 - [GleifOtherLegalEntityName](docs/models/GleifOtherLegalEntityName.md)
 - [HttpContractDoesNotExistError](docs/models/HttpContractDoesNotExistError.md)
 - [IbanAddress](docs/models/IbanAddress.md)
 - [IbanDestination](docs/models/IbanDestination.md)
 - [IbanPaymentInfo](docs/models/IbanPaymentInfo.md)
 - [Identification](docs/models/Identification.md)
 - [IdentificationPolicyOverride](docs/models/IdentificationPolicyOverride.md)
 - [IdlType](docs/models/IdlType.md)
 - [InitiatorConfig](docs/models/InitiatorConfig.md)
 - [InitiatorConfigPattern](docs/models/InitiatorConfigPattern.md)
 - [InstaPayAddress](docs/models/InstaPayAddress.md)
 - [InstaPayDestination](docs/models/InstaPayDestination.md)
 - [InstaPayPaymentInfo](docs/models/InstaPayPaymentInfo.md)
 - [InstructionAmount](docs/models/InstructionAmount.md)
 - [InteracAddress](docs/models/InteracAddress.md)
 - [InteracDestination](docs/models/InteracDestination.md)
 - [InteracPaymentInfo](docs/models/InteracPaymentInfo.md)
 - [InternalReference](docs/models/InternalReference.md)
 - [InternalTransferAddress](docs/models/InternalTransferAddress.md)
 - [InternalTransferDestination](docs/models/InternalTransferDestination.md)
 - [InternalTransferResponse](docs/models/InternalTransferResponse.md)
 - [InvalidParamaterValueError](docs/models/InvalidParamaterValueError.md)
 - [InvalidTransferRequest](docs/models/InvalidTransferRequest.md)
 - [InvalidTransferRequestsPagedResponse](docs/models/InvalidTransferRequestsPagedResponse.md)
 - [InvestAssetClass](docs/models/InvestAssetClass.md)
 - [InvestAverageAnnualTotalReturns](docs/models/InvestAverageAnnualTotalReturns.md)
 - [InvestBpsFee](docs/models/InvestBpsFee.md)
 - [InvestCostBasisMethod](docs/models/InvestCostBasisMethod.md)
 - [InvestEligibility](docs/models/InvestEligibility.md)
 - [InvestEligibilityGranularity](docs/models/InvestEligibilityGranularity.md)
 - [InvestEligibilitySource](docs/models/InvestEligibilitySource.md)
 - [InvestEligibilityState](docs/models/InvestEligibilityState.md)
 - [InvestExpenseRatio](docs/models/InvestExpenseRatio.md)
 - [InvestFee](docs/models/InvestFee.md)
 - [InvestFeeType](docs/models/InvestFeeType.md)
 - [InvestFixedFee](docs/models/InvestFixedFee.md)
 - [InvestGetEligibilityResponse](docs/models/InvestGetEligibilityResponse.md)
 - [InvestGetPositionsResponse](docs/models/InvestGetPositionsResponse.md)
 - [InvestGetProductsResponse](docs/models/InvestGetProductsResponse.md)
 - [InvestGetProvidersResponse](docs/models/InvestGetProvidersResponse.md)
 - [InvestMinimumAmountRange](docs/models/InvestMinimumAmountRange.md)
 - [InvestOrderExecutionStep](docs/models/InvestOrderExecutionStep.md)
 - [InvestOrderSide](docs/models/InvestOrderSide.md)
 - [InvestOrderTicketDisclosures](docs/models/InvestOrderTicketDisclosures.md)
 - [InvestPosition](docs/models/InvestPosition.md)
 - [InvestPositionLatestOrder](docs/models/InvestPositionLatestOrder.md)
 - [InvestPositionOrderSummary](docs/models/InvestPositionOrderSummary.md)
 - [InvestPositionStatus](docs/models/InvestPositionStatus.md)
 - [InvestProduct](docs/models/InvestProduct.md)
 - [InvestProductDisclosures](docs/models/InvestProductDisclosures.md)
 - [InvestProductPerformance](docs/models/InvestProductPerformance.md)
 - [InvestProvider](docs/models/InvestProvider.md)
 - [InvestProviderDisclosures](docs/models/InvestProviderDisclosures.md)
 - [InvestProviderType](docs/models/InvestProviderType.md)
 - [InvestPurchaseType](docs/models/InvestPurchaseType.md)
 - [InvestSecuritiesStatus](docs/models/InvestSecuritiesStatus.md)
 - [InvestTradingPair](docs/models/InvestTradingPair.md)
 - [InvestYieldBasis](docs/models/InvestYieldBasis.md)
 - [IssueApiUserPairingTokenResponse](docs/models/IssueApiUserPairingTokenResponse.md)
 - [IssueTokenMultichainResponse](docs/models/IssueTokenMultichainResponse.md)
 - [JobCreated](docs/models/JobCreated.md)
 - [JsActiveContract](docs/models/JsActiveContract.md)
 - [LatestCosignerVersion](docs/models/LatestCosignerVersion.md)
 - [LayerZeroAdapterCreateParams](docs/models/LayerZeroAdapterCreateParams.md)
 - [LbtPaymentInfo](docs/models/LbtPaymentInfo.md)
 - [LeanAbiFunction](docs/models/LeanAbiFunction.md)
 - [LeanContractDto](docs/models/LeanContractDto.md)
 - [LeanDeployedContractResponseDto](docs/models/LeanDeployedContractResponseDto.md)
 - [LegalEntityRegistration](docs/models/LegalEntityRegistration.md)
 - [LeiStatus](docs/models/LeiStatus.md)
 - [LimitExecutionRequestDetails](docs/models/LimitExecutionRequestDetails.md)
 - [LimitExecutionResponseDetails](docs/models/LimitExecutionResponseDetails.md)
 - [LimitTypeDetails](docs/models/LimitTypeDetails.md)
 - [LimitTypeEnum](docs/models/LimitTypeEnum.md)
 - [LinkedTokensCount](docs/models/LinkedTokensCount.md)
 - [ListApprovalApiKeysResponse](docs/models/ListApprovalApiKeysResponse.md)
 - [ListApprovalsResponse](docs/models/ListApprovalsResponse.md)
 - [ListAssetsResponse](docs/models/ListAssetsResponse.md)
 - [ListBlockchainsResponse](docs/models/ListBlockchainsResponse.md)
 - [ListBlockchainsResponse2](docs/models/ListBlockchainsResponse2.md)
 - [ListBulkTransferAssetsResponse](docs/models/ListBulkTransferAssetsResponse.md)
 - [ListLegalEntitiesResponse](docs/models/ListLegalEntitiesResponse.md)
 - [ListOmnibusAddressesResponse](docs/models/ListOmnibusAddressesResponse.md)
 - [ListOwnedCollectionsResponse](docs/models/ListOwnedCollectionsResponse.md)
 - [ListOwnedTokensResponse](docs/models/ListOwnedTokensResponse.md)
 - [ListUtxosResponse](docs/models/ListUtxosResponse.md)
 - [ListVaultsForRegistrationResponse](docs/models/ListVaultsForRegistrationResponse.md)
 - [LocalBankTransferAfricaAddress](docs/models/LocalBankTransferAfricaAddress.md)
 - [LocalBankTransferAfricaDestination](docs/models/LocalBankTransferAfricaDestination.md)
 - [Manifest](docs/models/Manifest.md)
 - [ManifestBase](docs/models/ManifestBase.md)
 - [ManifestOrder](docs/models/ManifestOrder.md)
 - [ManifestOrderInfo](docs/models/ManifestOrderInfo.md)
 - [ManifestQuote](docs/models/ManifestQuote.md)
 - [ManifestQuoteInfo](docs/models/ManifestQuoteInfo.md)
 - [MarketExecutionRequestDetails](docs/models/MarketExecutionRequestDetails.md)
 - [MarketExecutionResponseDetails](docs/models/MarketExecutionResponseDetails.md)
 - [MarketRequoteRequestDetails](docs/models/MarketRequoteRequestDetails.md)
 - [MarketRequoteTypeEnum](docs/models/MarketRequoteTypeEnum.md)
 - [MarketTypeDetails](docs/models/MarketTypeDetails.md)
 - [MarketTypeEnum](docs/models/MarketTypeEnum.md)
 - [MediaEntityResponse](docs/models/MediaEntityResponse.md)
 - [MergeStakeAccountsRequest](docs/models/MergeStakeAccountsRequest.md)
 - [MergeStakeAccountsResponse](docs/models/MergeStakeAccountsResponse.md)
 - [MobileMoneyAddress](docs/models/MobileMoneyAddress.md)
 - [MobileMoneyDestination](docs/models/MobileMoneyDestination.md)
 - [ModifySigningKeyAgentIdDto](docs/models/ModifySigningKeyAgentIdDto.md)
 - [ModifySigningKeyDto](docs/models/ModifySigningKeyDto.md)
 - [ModifyValidationKeyDto](docs/models/ModifyValidationKeyDto.md)
 - [MomoPaymentInfo](docs/models/MomoPaymentInfo.md)
 - [MpcKey](docs/models/MpcKey.md)
 - [MultichainDeploymentMetadata](docs/models/MultichainDeploymentMetadata.md)
 - [NequiAddress](docs/models/NequiAddress.md)
 - [NequiDestination](docs/models/NequiDestination.md)
 - [NequiPaymentInfo](docs/models/NequiPaymentInfo.md)
 - [NetworkChannel](docs/models/NetworkChannel.md)
 - [NetworkConnection](docs/models/NetworkConnection.md)
 - [NetworkConnectionResponse](docs/models/NetworkConnectionResponse.md)
 - [NetworkConnectionRoutingPolicy](docs/models/NetworkConnectionRoutingPolicy.md)
 - [NetworkConnectionRoutingPolicyValue](docs/models/NetworkConnectionRoutingPolicyValue.md)
 - [NetworkConnectionStatus](docs/models/NetworkConnectionStatus.md)
 - [NetworkFee](docs/models/NetworkFee.md)
 - [NetworkId](docs/models/NetworkId.md)
 - [NetworkIdResponse](docs/models/NetworkIdResponse.md)
 - [NetworkIdRoutingPolicy](docs/models/NetworkIdRoutingPolicy.md)
 - [NetworkIdRoutingPolicyValue](docs/models/NetworkIdRoutingPolicyValue.md)
 - [NetworkRecord](docs/models/NetworkRecord.md)
 - [NewAddress](docs/models/NewAddress.md)
 - [NoneNetworkRoutingDest](docs/models/NoneNetworkRoutingDest.md)
 - [NotFoundException](docs/models/NotFoundException.md)
 - [Notification](docs/models/Notification.md)
 - [NotificationAttempt](docs/models/NotificationAttempt.md)
 - [NotificationAttemptsPaginatedResponse](docs/models/NotificationAttemptsPaginatedResponse.md)
 - [NotificationPaginatedResponse](docs/models/NotificationPaginatedResponse.md)
 - [NotificationStatus](docs/models/NotificationStatus.md)
 - [NotificationWithData](docs/models/NotificationWithData.md)
 - [Offer](docs/models/Offer.md)
 - [OfferResponse](docs/models/OfferResponse.md)
 - [OfferResponseAccepted](docs/models/OfferResponseAccepted.md)
 - [OfferResponseAllocationAccept](docs/models/OfferResponseAllocationAccept.md)
 - [OfferResponseAllocationReject](docs/models/OfferResponseAllocationReject.md)
 - [OfferResponseAllocationWithdraw](docs/models/OfferResponseAllocationWithdraw.md)
 - [OfferResponseDtccOnboardingAccept](docs/models/OfferResponseDtccOnboardingAccept.md)
 - [OfferResponseDtccOnboardingReject](docs/models/OfferResponseDtccOnboardingReject.md)
 - [OfferResponseTradewebAccept](docs/models/OfferResponseTradewebAccept.md)
 - [OfferResponseTradewebReject](docs/models/OfferResponseTradewebReject.md)
 - [OfferResponseTransferAccept](docs/models/OfferResponseTransferAccept.md)
 - [OfferResponseTransferReject](docs/models/OfferResponseTransferReject.md)
 - [OfferResponseTransferWithdraw](docs/models/OfferResponseTransferWithdraw.md)
 - [OffersResponse](docs/models/OffersResponse.md)
 - [OmnibusAddress](docs/models/OmnibusAddress.md)
 - [OmnibusAddressAmount](docs/models/OmnibusAddressAmount.md)
 - [OmnibusAddressBalances](docs/models/OmnibusAddressBalances.md)
 - [OmnibusAssetBalance](docs/models/OmnibusAssetBalance.md)
 - [OnchainEvent](docs/models/OnchainEvent.md)
 - [OnchainEventsPagedResponse](docs/models/OnchainEventsPagedResponse.md)
 - [OnchainTransaction](docs/models/OnchainTransaction.md)
 - [OnchainTransaction2](docs/models/OnchainTransaction2.md)
 - [OnchainTransactionsPagedResponse](docs/models/OnchainTransactionsPagedResponse.md)
 - [OnchainTransactionsPagedResponse2](docs/models/OnchainTransactionsPagedResponse2.md)
 - [OnchainTransferEvent](docs/models/OnchainTransferEvent.md)
 - [OnchainTransfersPagedResponse](docs/models/OnchainTransfersPagedResponse.md)
 - [OneTimeAddress](docs/models/OneTimeAddress.md)
 - [OneTimeAddressAccount](docs/models/OneTimeAddressAccount.md)
 - [OneTimeAddressPeerType](docs/models/OneTimeAddressPeerType.md)
 - [OneTimeAddressReference](docs/models/OneTimeAddressReference.md)
 - [OperationExecutionFailure](docs/models/OperationExecutionFailure.md)
 - [Opportunity](docs/models/Opportunity.md)
 - [OrderDetails](docs/models/OrderDetails.md)
 - [OrderExecutionStep](docs/models/OrderExecutionStep.md)
 - [OrderRequirementAllowedFileType](docs/models/OrderRequirementAllowedFileType.md)
 - [OrderRequirementDetails](docs/models/OrderRequirementDetails.md)
 - [OrderRequirementFile](docs/models/OrderRequirementFile.md)
 - [OrderSide](docs/models/OrderSide.md)
 - [OrderStatus](docs/models/OrderStatus.md)
 - [OrderSummary](docs/models/OrderSummary.md)
 - [PaginatedAddressResponse](docs/models/PaginatedAddressResponse.md)
 - [PaginatedAddressResponsePaging](docs/models/PaginatedAddressResponsePaging.md)
 - [PaginatedAssetWalletResponse](docs/models/PaginatedAssetWalletResponse.md)
 - [PaginatedAssetWalletResponsePaging](docs/models/PaginatedAssetWalletResponsePaging.md)
 - [PaginatedAssetsResponse](docs/models/PaginatedAssetsResponse.md)
 - [Paging](docs/models/Paging.md)
 - [PairApiUserRequest](docs/models/PairApiUserRequest.md)
 - [PairApiUserResponse](docs/models/PairApiUserResponse.md)
 - [Parameter](docs/models/Parameter.md)
 - [ParameterWithValue](docs/models/ParameterWithValue.md)
 - [ParameterWithValueList](docs/models/ParameterWithValueList.md)
 - [ParticipantOnboardingPayload](docs/models/ParticipantOnboardingPayload.md)
 - [ParticipantRelationshipType](docs/models/ParticipantRelationshipType.md)
 - [ParticipantsIdentification](docs/models/ParticipantsIdentification.md)
 - [ParticipantsIdentificationPolicy](docs/models/ParticipantsIdentificationPolicy.md)
 - [PayeeAccount](docs/models/PayeeAccount.md)
 - [PayeeAccountResponse](docs/models/PayeeAccountResponse.md)
 - [PayeeAccountType](docs/models/PayeeAccountType.md)
 - [PayidAddress](docs/models/PayidAddress.md)
 - [PayidDestination](docs/models/PayidDestination.md)
 - [PayidPaymentInfo](docs/models/PayidPaymentInfo.md)
 - [PaymentAccount](docs/models/PaymentAccount.md)
 - [PaymentAccountResponse](docs/models/PaymentAccountResponse.md)
 - [PaymentAccountType](docs/models/PaymentAccountType.md)
 - [PaymentInstructions](docs/models/PaymentInstructions.md)
 - [PaymentInstructionsOneOf](docs/models/PaymentInstructionsOneOf.md)
 - [PaymentRedirect](docs/models/PaymentRedirect.md)
 - [PayoutInitMethod](docs/models/PayoutInitMethod.md)
 - [PayoutInstruction](docs/models/PayoutInstruction.md)
 - [PayoutInstructionResponse](docs/models/PayoutInstructionResponse.md)
 - [PayoutInstructionState](docs/models/PayoutInstructionState.md)
 - [PayoutResponse](docs/models/PayoutResponse.md)
 - [PayoutState](docs/models/PayoutState.md)
 - [PayoutStatus](docs/models/PayoutStatus.md)
 - [PeerAdapterInfo](docs/models/PeerAdapterInfo.md)
 - [PeerType](docs/models/PeerType.md)
 - [PersonalEntityTypeEnum](docs/models/PersonalEntityTypeEnum.md)
 - [PersonalIdentification](docs/models/PersonalIdentification.md)
 - [PersonalIdentificationDocument](docs/models/PersonalIdentificationDocument.md)
 - [PersonalIdentificationFullName](docs/models/PersonalIdentificationFullName.md)
 - [PersonalIdentificationType](docs/models/PersonalIdentificationType.md)
 - [PesonetAddress](docs/models/PesonetAddress.md)
 - [PesonetDestination](docs/models/PesonetDestination.md)
 - [PesonetPaymentInfo](docs/models/PesonetPaymentInfo.md)
 - [PixAddress](docs/models/PixAddress.md)
 - [PixDestination](docs/models/PixDestination.md)
 - [PixPaymentInfo](docs/models/PixPaymentInfo.md)
 - [PlatformAccount](docs/models/PlatformAccount.md)
 - [PlatformPeerType](docs/models/PlatformPeerType.md)
 - [Players](docs/models/Players.md)
 - [PolicyAndValidationResponse](docs/models/PolicyAndValidationResponse.md)
 - [PolicyCheckResult](docs/models/PolicyCheckResult.md)
 - [PolicyCurrency](docs/models/PolicyCurrency.md)
 - [PolicyGroupIds](docs/models/PolicyGroupIds.md)
 - [PolicyMetadata](docs/models/PolicyMetadata.md)
 - [PolicyMetadataEntry](docs/models/PolicyMetadataEntry.md)
 - [PolicyOperator](docs/models/PolicyOperator.md)
 - [PolicyResponse](docs/models/PolicyResponse.md)
 - [PolicyReview](docs/models/PolicyReview.md)
 - [PolicyRule](docs/models/PolicyRule.md)
 - [PolicyRuleCheckResult](docs/models/PolicyRuleCheckResult.md)
 - [PolicyRuleError](docs/models/PolicyRuleError.md)
 - [PolicyRuleQuotaParticipant](docs/models/PolicyRuleQuotaParticipant.md)
 - [PolicyRuleQuotaRequest](docs/models/PolicyRuleQuotaRequest.md)
 - [PolicyRuleQuotaResponse](docs/models/PolicyRuleQuotaResponse.md)
 - [PolicyStatus](docs/models/PolicyStatus.md)
 - [PolicyTag](docs/models/PolicyTag.md)
 - [PolicyType](docs/models/PolicyType.md)
 - [PolicyUserIds](docs/models/PolicyUserIds.md)
 - [PolicyValidation](docs/models/PolicyValidation.md)
 - [PolicyVerdictActionEnum](docs/models/PolicyVerdictActionEnum.md)
 - [PolicyVerdictActionEnum2](docs/models/PolicyVerdictActionEnum2.md)
 - [Position](docs/models/Position.md)
 - [Position2](docs/models/Position2.md)
 - [PositionRelatedTransaction](docs/models/PositionRelatedTransaction.md)
 - [PostTradeSettlement](docs/models/PostTradeSettlement.md)
 - [PostTradeSettlementType](docs/models/PostTradeSettlementType.md)
 - [PostalAddress](docs/models/PostalAddress.md)
 - [PreScreening](docs/models/PreScreening.md)
 - [PrefundedSettlement](docs/models/PrefundedSettlement.md)
 - [PrefundedSettlementType](docs/models/PrefundedSettlementType.md)
 - [PricingSide](docs/models/PricingSide.md)
 - [ProgramCallConfig](docs/models/ProgramCallConfig.md)
 - [ProgramCallDecodedDataItem](docs/models/ProgramCallDecodedDataItem.md)
 - [ProgramCallInstructionData](docs/models/ProgramCallInstructionData.md)
 - [Provider](docs/models/Provider.md)
 - [ProvidersListResponse](docs/models/ProvidersListResponse.md)
 - [PublicKeyInformation](docs/models/PublicKeyInformation.md)
 - [PublishDraftRequest](docs/models/PublishDraftRequest.md)
 - [PublishResult](docs/models/PublishResult.md)
 - [QuorumApprovalState](docs/models/QuorumApprovalState.md)
 - [QuorumGroup](docs/models/QuorumGroup.md)
 - [QuorumRequestState](docs/models/QuorumRequestState.md)
 - [QuorumRuleset](docs/models/QuorumRuleset.md)
 - [QuorumStatus](docs/models/QuorumStatus.md)
 - [QuorumStatusQuorum](docs/models/QuorumStatusQuorum.md)
 - [QuorumUser](docs/models/QuorumUser.md)
 - [Quote](docs/models/Quote.md)
 - [QuoteExecutionRequestDetails](docs/models/QuoteExecutionRequestDetails.md)
 - [QuoteExecutionStep](docs/models/QuoteExecutionStep.md)
 - [QuoteExecutionTypeDetails](docs/models/QuoteExecutionTypeDetails.md)
 - [QuoteExecutionTypeEnum](docs/models/QuoteExecutionTypeEnum.md)
 - [QuoteExecutionWithRequoteRequestDetails](docs/models/QuoteExecutionWithRequoteRequestDetails.md)
 - [QuoteExecutionWithRequoteResponseDetails](docs/models/QuoteExecutionWithRequoteResponseDetails.md)
 - [QuoteOffer](docs/models/QuoteOffer.md)
 - [QuoteOfferType](docs/models/QuoteOfferType.md)
 - [QuotesResponse](docs/models/QuotesResponse.md)
 - [Rate](docs/models/Rate.md)
 - [RateOffer](docs/models/RateOffer.md)
 - [RateOfferType](docs/models/RateOfferType.md)
 - [RatesRequest](docs/models/RatesRequest.md)
 - [RatesResponse](docs/models/RatesResponse.md)
 - [ReQuoteDetails](docs/models/ReQuoteDetails.md)
 - [ReQuoteDetailsReQuote](docs/models/ReQuoteDetailsReQuote.md)
 - [ReadAbiFunction](docs/models/ReadAbiFunction.md)
 - [ReadCallFunctionDto](docs/models/ReadCallFunctionDto.md)
 - [ReadCallFunctionDtoAbiFunction](docs/models/ReadCallFunctionDtoAbiFunction.md)
 - [ReadOnlyDraftResponse](docs/models/ReadOnlyDraftResponse.md)
 - [ReadOnlyDraftReviewAndValidationResponse](docs/models/ReadOnlyDraftReviewAndValidationResponse.md)
 - [ReasonForPaymentEnum](docs/models/ReasonForPaymentEnum.md)
 - [RecipientHandle](docs/models/RecipientHandle.md)
 - [RedeemFundsToLinkedDDAResponse](docs/models/RedeemFundsToLinkedDDAResponse.md)
 - [RegisterApprovalApiKeyRequest](docs/models/RegisterApprovalApiKeyRequest.md)
 - [RegisterApprovalApiKeyResponse](docs/models/RegisterApprovalApiKeyResponse.md)
 - [RegisterLegalEntityRequest](docs/models/RegisterLegalEntityRequest.md)
 - [RegisterNewAssetRequest](docs/models/RegisterNewAssetRequest.md)
 - [RegisterTempoOmnibusResponse](docs/models/RegisterTempoOmnibusResponse.md)
 - [ReissueMultichainTokenRequest](docs/models/ReissueMultichainTokenRequest.md)
 - [RelatedRequest](docs/models/RelatedRequest.md)
 - [RelatedTransaction](docs/models/RelatedTransaction.md)
 - [RemoveCollateralRequestBody](docs/models/RemoveCollateralRequestBody.md)
 - [RemoveLayerZeroAdapterFailedResult](docs/models/RemoveLayerZeroAdapterFailedResult.md)
 - [RemoveLayerZeroAdaptersRequest](docs/models/RemoveLayerZeroAdaptersRequest.md)
 - [RemoveLayerZeroAdaptersResponse](docs/models/RemoveLayerZeroAdaptersResponse.md)
 - [RemoveLayerZeroPeersRequest](docs/models/RemoveLayerZeroPeersRequest.md)
 - [RemoveLayerZeroPeersResponse](docs/models/RemoveLayerZeroPeersResponse.md)
 - [RenameConnectedAccountRequest](docs/models/RenameConnectedAccountRequest.md)
 - [RenameConnectedAccountResponse](docs/models/RenameConnectedAccountResponse.md)
 - [RenameCosigner](docs/models/RenameCosigner.md)
 - [RenameVaultAccountResponse](docs/models/RenameVaultAccountResponse.md)
 - [ReopenFindingRequest](docs/models/ReopenFindingRequest.md)
 - [ReportConflictResponse](docs/models/ReportConflictResponse.md)
 - [ReportJob](docs/models/ReportJob.md)
 - [ReportJobLinks](docs/models/ReportJobLinks.md)
 - [ReportJobResponse](docs/models/ReportJobResponse.md)
 - [ReportListResponse](docs/models/ReportListResponse.md)
 - [ReportOutputFormat](docs/models/ReportOutputFormat.md)
 - [ReportStatus](docs/models/ReportStatus.md)
 - [ReportType](docs/models/ReportType.md)
 - [RescreenTransactionRequest](docs/models/RescreenTransactionRequest.md)
 - [RescreenTransactionResponse](docs/models/RescreenTransactionResponse.md)
 - [ResendByQueryRequest](docs/models/ResendByQueryRequest.md)
 - [ResendByQueryResponse](docs/models/ResendByQueryResponse.md)
 - [ResendFailedNotificationsJobStatusResponse](docs/models/ResendFailedNotificationsJobStatusResponse.md)
 - [ResendFailedNotificationsRequest](docs/models/ResendFailedNotificationsRequest.md)
 - [ResendFailedNotificationsResponse](docs/models/ResendFailedNotificationsResponse.md)
 - [ResendNotificationsByResourceIdRequest](docs/models/ResendNotificationsByResourceIdRequest.md)
 - [ResendTransactionWebhooksRequest](docs/models/ResendTransactionWebhooksRequest.md)
 - [ResendWebhooksByTransactionIdResponse](docs/models/ResendWebhooksByTransactionIdResponse.md)
 - [ResendWebhooksResponse](docs/models/ResendWebhooksResponse.md)
 - [RespondToConnectionRequest](docs/models/RespondToConnectionRequest.md)
 - [RetryRequoteRequestDetails](docs/models/RetryRequoteRequestDetails.md)
 - [RetryRequoteTypeEnum](docs/models/RetryRequoteTypeEnum.md)
 - [RevokeWebhookOauthKeyRequest](docs/models/RevokeWebhookOauthKeyRequest.md)
 - [RevokeWebhookOauthKeyResponse](docs/models/RevokeWebhookOauthKeyResponse.md)
 - [RewardInfo](docs/models/RewardInfo.md)
 - [RewardsInfo](docs/models/RewardsInfo.md)
 - [RiskLevelEnum](docs/models/RiskLevelEnum.md)
 - [RoleDetails](docs/models/RoleDetails.md)
 - [RoleDetails2](docs/models/RoleDetails2.md)
 - [RoleFeeInfo](docs/models/RoleFeeInfo.md)
 - [RoleGrantee](docs/models/RoleGrantee.md)
 - [RotateWebhookOauthKeyResponse](docs/models/RotateWebhookOauthKeyResponse.md)
 - [Rule](docs/models/Rule.md)
 - [RuleActionEnum](docs/models/RuleActionEnum.md)
 - [RuleCondition](docs/models/RuleCondition.md)
 - [RuleConditionOperatorEnum](docs/models/RuleConditionOperatorEnum.md)
 - [RuleSet](docs/models/RuleSet.md)
 - [RulesetQuorum](docs/models/RulesetQuorum.md)
 - [SEPAAddress](docs/models/SEPAAddress.md)
 - [SEPADestination](docs/models/SEPADestination.md)
 - [SOLAccount](docs/models/SOLAccount.md)
 - [SOLAccountWithValue](docs/models/SOLAccountWithValue.md)
 - [SaveAutomationSettingsResponse](docs/models/SaveAutomationSettingsResponse.md)
 - [ScopeItem](docs/models/ScopeItem.md)
 - [ScopeItemFailure](docs/models/ScopeItemFailure.md)
 - [ScreeningAlertExposureTypeEnum](docs/models/ScreeningAlertExposureTypeEnum.md)
 - [ScreeningAmlAlert](docs/models/ScreeningAmlAlert.md)
 - [ScreeningAmlMatchedRule](docs/models/ScreeningAmlMatchedRule.md)
 - [ScreeningAmlResult](docs/models/ScreeningAmlResult.md)
 - [ScreeningConfigurationsRequest](docs/models/ScreeningConfigurationsRequest.md)
 - [ScreeningInput](docs/models/ScreeningInput.md)
 - [ScreeningMetadataConfig](docs/models/ScreeningMetadataConfig.md)
 - [ScreeningOperationEnum](docs/models/ScreeningOperationEnum.md)
 - [ScreeningOperationExecution](docs/models/ScreeningOperationExecution.md)
 - [ScreeningOperationExecutionOutput](docs/models/ScreeningOperationExecutionOutput.md)
 - [ScreeningOperationFailure](docs/models/ScreeningOperationFailure.md)
 - [ScreeningOperationType](docs/models/ScreeningOperationType.md)
 - [ScreeningOutcomeEnum](docs/models/ScreeningOutcomeEnum.md)
 - [ScreeningPayload](docs/models/ScreeningPayload.md)
 - [ScreeningPolicyAmount](docs/models/ScreeningPolicyAmount.md)
 - [ScreeningPolicyAmountRange](docs/models/ScreeningPolicyAmountRange.md)
 - [ScreeningPolicyCurrency](docs/models/ScreeningPolicyCurrency.md)
 - [ScreeningPolicyResponse](docs/models/ScreeningPolicyResponse.md)
 - [ScreeningProviderResponse](docs/models/ScreeningProviderResponse.md)
 - [ScreeningProviderRulesConfigurationResponse](docs/models/ScreeningProviderRulesConfigurationResponse.md)
 - [ScreeningStatusEnum](docs/models/ScreeningStatusEnum.md)
 - [ScreeningTRLinkAmount](docs/models/ScreeningTRLinkAmount.md)
 - [ScreeningTRLinkMissingTrmDecision](docs/models/ScreeningTRLinkMissingTrmDecision.md)
 - [ScreeningTRLinkMissingTrmRule](docs/models/ScreeningTRLinkMissingTrmRule.md)
 - [ScreeningTRLinkPostScreeningRule](docs/models/ScreeningTRLinkPostScreeningRule.md)
 - [ScreeningTRLinkPrescreeningRule](docs/models/ScreeningTRLinkPrescreeningRule.md)
 - [ScreeningTRLinkRuleBase](docs/models/ScreeningTRLinkRuleBase.md)
 - [ScreeningTravelRuleMatchedRule](docs/models/ScreeningTravelRuleMatchedRule.md)
 - [ScreeningTravelRulePrescreeningRule](docs/models/ScreeningTravelRulePrescreeningRule.md)
 - [ScreeningTravelRuleResult](docs/models/ScreeningTravelRuleResult.md)
 - [ScreeningUpdateConfigurations](docs/models/ScreeningUpdateConfigurations.md)
 - [ScreeningValidationFailure](docs/models/ScreeningValidationFailure.md)
 - [ScreeningVerdict](docs/models/ScreeningVerdict.md)
 - [ScreeningVerdictEnum](docs/models/ScreeningVerdictEnum.md)
 - [ScreeningVerdictMatchedRule](docs/models/ScreeningVerdictMatchedRule.md)
 - [SearchNetworkIdsResponse](docs/models/SearchNetworkIdsResponse.md)
 - [SecurityFinding](docs/models/SecurityFinding.md)
 - [SecurityFindingDetailed](docs/models/SecurityFindingDetailed.md)
 - [SepaPaymentInfo](docs/models/SepaPaymentInfo.md)
 - [SessionDTO](docs/models/SessionDTO.md)
 - [SessionMetadata](docs/models/SessionMetadata.md)
 - [SetAssetPriceRequest](docs/models/SetAssetPriceRequest.md)
 - [SetAutoFuelRequest](docs/models/SetAutoFuelRequest.md)
 - [SetConfirmationsThresholdRequest](docs/models/SetConfirmationsThresholdRequest.md)
 - [SetConfirmationsThresholdResponse](docs/models/SetConfirmationsThresholdResponse.md)
 - [SetCustomerRefIdForAddressRequest](docs/models/SetCustomerRefIdForAddressRequest.md)
 - [SetCustomerRefIdRequest](docs/models/SetCustomerRefIdRequest.md)
 - [SetLayerZeroDvnConfigRequest](docs/models/SetLayerZeroDvnConfigRequest.md)
 - [SetLayerZeroDvnConfigResponse](docs/models/SetLayerZeroDvnConfigResponse.md)
 - [SetLayerZeroPeersRequest](docs/models/SetLayerZeroPeersRequest.md)
 - [SetLayerZeroPeersResponse](docs/models/SetLayerZeroPeersResponse.md)
 - [SetNetworkIdDiscoverabilityRequest](docs/models/SetNetworkIdDiscoverabilityRequest.md)
 - [SetNetworkIdNameRequest](docs/models/SetNetworkIdNameRequest.md)
 - [SetNetworkIdResponse](docs/models/SetNetworkIdResponse.md)
 - [SetNetworkIdRoutingPolicyRequest](docs/models/SetNetworkIdRoutingPolicyRequest.md)
 - [SetOtaStatusRequest](docs/models/SetOtaStatusRequest.md)
 - [SetOtaStatusResponse](docs/models/SetOtaStatusResponse.md)
 - [SetOtaStatusResponseOneOf](docs/models/SetOtaStatusResponseOneOf.md)
 - [SetRoutingPolicyRequest](docs/models/SetRoutingPolicyRequest.md)
 - [SetRoutingPolicyResponse](docs/models/SetRoutingPolicyResponse.md)
 - [Settlement](docs/models/Settlement.md)
 - [SettlementRequestBody](docs/models/SettlementRequestBody.md)
 - [SettlementResponse](docs/models/SettlementResponse.md)
 - [SettlementSourceAccount](docs/models/SettlementSourceAccount.md)
 - [SettlementTypeEnum](docs/models/SettlementTypeEnum.md)
 - [Side](docs/models/Side.md)
 - [SignedMessage](docs/models/SignedMessage.md)
 - [SignedMessageSignature](docs/models/SignedMessageSignature.md)
 - [SignedMessages](docs/models/SignedMessages.md)
 - [SigningKeyDto](docs/models/SigningKeyDto.md)
 - [SimpleQuorum](docs/models/SimpleQuorum.md)
 - [SmartTransferApproveTerm](docs/models/SmartTransferApproveTerm.md)
 - [SmartTransferBadRequestResponse](docs/models/SmartTransferBadRequestResponse.md)
 - [SmartTransferCoinStatistic](docs/models/SmartTransferCoinStatistic.md)
 - [SmartTransferCreateTicket](docs/models/SmartTransferCreateTicket.md)
 - [SmartTransferCreateTicketTerm](docs/models/SmartTransferCreateTicketTerm.md)
 - [SmartTransferForbiddenResponse](docs/models/SmartTransferForbiddenResponse.md)
 - [SmartTransferFundDvpTicket](docs/models/SmartTransferFundDvpTicket.md)
 - [SmartTransferFundTerm](docs/models/SmartTransferFundTerm.md)
 - [SmartTransferManuallyFundTerm](docs/models/SmartTransferManuallyFundTerm.md)
 - [SmartTransferNotFoundResponse](docs/models/SmartTransferNotFoundResponse.md)
 - [SmartTransferSetTicketExpiration](docs/models/SmartTransferSetTicketExpiration.md)
 - [SmartTransferSetTicketExternalId](docs/models/SmartTransferSetTicketExternalId.md)
 - [SmartTransferSetUserGroups](docs/models/SmartTransferSetUserGroups.md)
 - [SmartTransferStatistic](docs/models/SmartTransferStatistic.md)
 - [SmartTransferStatisticInflow](docs/models/SmartTransferStatisticInflow.md)
 - [SmartTransferStatisticOutflow](docs/models/SmartTransferStatisticOutflow.md)
 - [SmartTransferSubmitTicket](docs/models/SmartTransferSubmitTicket.md)
 - [SmartTransferTicket](docs/models/SmartTransferTicket.md)
 - [SmartTransferTicketFilteredResponse](docs/models/SmartTransferTicketFilteredResponse.md)
 - [SmartTransferTicketResponse](docs/models/SmartTransferTicketResponse.md)
 - [SmartTransferTicketTerm](docs/models/SmartTransferTicketTerm.md)
 - [SmartTransferTicketTermResponse](docs/models/SmartTransferTicketTermResponse.md)
 - [SmartTransferUpdateTicketTerm](docs/models/SmartTransferUpdateTicketTerm.md)
 - [SmartTransferUserGroups](docs/models/SmartTransferUserGroups.md)
 - [SmartTransferUserGroupsResponse](docs/models/SmartTransferUserGroupsResponse.md)
 - [SolParameter](docs/models/SolParameter.md)
 - [SolParameterWithValue](docs/models/SolParameterWithValue.md)
 - [SolanaBlockchainData](docs/models/SolanaBlockchainData.md)
 - [SolanaConfig](docs/models/SolanaConfig.md)
 - [SolanaInstruction](docs/models/SolanaInstruction.md)
 - [SolanaInstructionWithValue](docs/models/SolanaInstructionWithValue.md)
 - [SolanaRewardsBreakdown](docs/models/SolanaRewardsBreakdown.md)
 - [SolanaSimpleCreateParams](docs/models/SolanaSimpleCreateParams.md)
 - [SorobanCallData](docs/models/SorobanCallData.md)
 - [SourceConfig](docs/models/SourceConfig.md)
 - [SourceOfFunds](docs/models/SourceOfFunds.md)
 - [SourceTransferPeerPath](docs/models/SourceTransferPeerPath.md)
 - [SourceTransferPeerPathResponse](docs/models/SourceTransferPeerPathResponse.md)
 - [SpamOwnershipResponse](docs/models/SpamOwnershipResponse.md)
 - [SpamTokenResponse](docs/models/SpamTokenResponse.md)
 - [SpeiAddress](docs/models/SpeiAddress.md)
 - [SpeiAdvancedPaymentInfo](docs/models/SpeiAdvancedPaymentInfo.md)
 - [SpeiBasicPaymentInfo](docs/models/SpeiBasicPaymentInfo.md)
 - [SpeiDestination](docs/models/SpeiDestination.md)
 - [SplitRequest](docs/models/SplitRequest.md)
 - [SplitResponse](docs/models/SplitResponse.md)
 - [StEthBlockchainData](docs/models/StEthBlockchainData.md)
 - [StakeRequest](docs/models/StakeRequest.md)
 - [StakeResponse](docs/models/StakeResponse.md)
 - [StakingErrorSchema](docs/models/StakingErrorSchema.md)
 - [StakingGetAllDelegationsResponse](docs/models/StakingGetAllDelegationsResponse.md)
 - [StakingGetChainsResponse](docs/models/StakingGetChainsResponse.md)
 - [StakingGetProvidersResponse](docs/models/StakingGetProvidersResponse.md)
 - [StakingGetSummaryByVaultResponse](docs/models/StakingGetSummaryByVaultResponse.md)
 - [StakingPositionRelatedTransactionsPaginatedResponse](docs/models/StakingPositionRelatedTransactionsPaginatedResponse.md)
 - [StakingPositionsPaginatedResponse](docs/models/StakingPositionsPaginatedResponse.md)
 - [StakingProvider](docs/models/StakingProvider.md)
 - [Status](docs/models/Status.md)
 - [StellarRippleCreateParamsDto](docs/models/StellarRippleCreateParamsDto.md)
 - [StepConfig](docs/models/StepConfig.md)
 - [StepOperationConfig](docs/models/StepOperationConfig.md)
 - [StepResult](docs/models/StepResult.md)
 - [StepResultMetadata](docs/models/StepResultMetadata.md)
 - [SubmitBulkTransferRequest](docs/models/SubmitBulkTransferRequest.md)
 - [SubmitOrderRequirementRequest](docs/models/SubmitOrderRequirementRequest.md)
 - [SupportedBlockChainsResponse](docs/models/SupportedBlockChainsResponse.md)
 - [SupportedBlockchain](docs/models/SupportedBlockchain.md)
 - [SwiftAddress](docs/models/SwiftAddress.md)
 - [SwiftDestination](docs/models/SwiftDestination.md)
 - [SystemMessageInfo](docs/models/SystemMessageInfo.md)
 - [TRLinkAPIPagedResponse](docs/models/TRLinkAPIPagedResponse.md)
 - [TRLinkAmount](docs/models/TRLinkAmount.md)
 - [TRLinkAssessTravelRuleRequest](docs/models/TRLinkAssessTravelRuleRequest.md)
 - [TRLinkAssessTravelRuleResponse](docs/models/TRLinkAssessTravelRuleResponse.md)
 - [TRLinkAssessmentDecision](docs/models/TRLinkAssessmentDecision.md)
 - [TRLinkAsset](docs/models/TRLinkAsset.md)
 - [TRLinkAssetData](docs/models/TRLinkAssetData.md)
 - [TRLinkAssetFormat](docs/models/TRLinkAssetFormat.md)
 - [TRLinkAssetsListPagedResponse](docs/models/TRLinkAssetsListPagedResponse.md)
 - [TRLinkBeneficiaryPii](docs/models/TRLinkBeneficiaryPii.md)
 - [TRLinkCancelTrmRequest](docs/models/TRLinkCancelTrmRequest.md)
 - [TRLinkConnectIntegrationRequest](docs/models/TRLinkConnectIntegrationRequest.md)
 - [TRLinkCreateCustomerRequest](docs/models/TRLinkCreateCustomerRequest.md)
 - [TRLinkCreateIntegrationRequest](docs/models/TRLinkCreateIntegrationRequest.md)
 - [TRLinkCreateTrmRequest](docs/models/TRLinkCreateTrmRequest.md)
 - [TRLinkCustomerIntegrationResponse](docs/models/TRLinkCustomerIntegrationResponse.md)
 - [TRLinkCustomerIntegrationsListResponse](docs/models/TRLinkCustomerIntegrationsListResponse.md)
 - [TRLinkCustomerResponse](docs/models/TRLinkCustomerResponse.md)
 - [TRLinkCustomersListResponse](docs/models/TRLinkCustomersListResponse.md)
 - [TRLinkDestinationTransferPeerPath](docs/models/TRLinkDestinationTransferPeerPath.md)
 - [TRLinkDiscoverableStatus](docs/models/TRLinkDiscoverableStatus.md)
 - [TRLinkFiatValue](docs/models/TRLinkFiatValue.md)
 - [TRLinkGeographicAddressRequest](docs/models/TRLinkGeographicAddressRequest.md)
 - [TRLinkGetRequiredActionsResponse](docs/models/TRLinkGetRequiredActionsResponse.md)
 - [TRLinkGetSupportedAssetResponse](docs/models/TRLinkGetSupportedAssetResponse.md)
 - [TRLinkIvms](docs/models/TRLinkIvms.md)
 - [TRLinkIvmsResponse](docs/models/TRLinkIvmsResponse.md)
 - [TRLinkJwkPublicKey](docs/models/TRLinkJwkPublicKey.md)
 - [TRLinkManualDecisionAction](docs/models/TRLinkManualDecisionAction.md)
 - [TRLinkManualDecisionDestinationDetail](docs/models/TRLinkManualDecisionDestinationDetail.md)
 - [TRLinkManualDecisionRequest](docs/models/TRLinkManualDecisionRequest.md)
 - [TRLinkManualDecisionResponse](docs/models/TRLinkManualDecisionResponse.md)
 - [TRLinkManualDecisionResponseStatusEnum](docs/models/TRLinkManualDecisionResponseStatusEnum.md)
 - [TRLinkManualDecisionSource](docs/models/TRLinkManualDecisionSource.md)
 - [TRLinkMissingTrmAction](docs/models/TRLinkMissingTrmAction.md)
 - [TRLinkMissingTrmAction2](docs/models/TRLinkMissingTrmAction2.md)
 - [TRLinkMissingTrmActionEnum](docs/models/TRLinkMissingTrmActionEnum.md)
 - [TRLinkMissingTrmDecision](docs/models/TRLinkMissingTrmDecision.md)
 - [TRLinkMissingTrmRule](docs/models/TRLinkMissingTrmRule.md)
 - [TRLinkMissingTrmRule2](docs/models/TRLinkMissingTrmRule2.md)
 - [TRLinkOneTimeAddress](docs/models/TRLinkOneTimeAddress.md)
 - [TRLinkPaging](docs/models/TRLinkPaging.md)
 - [TRLinkPartnerResponse](docs/models/TRLinkPartnerResponse.md)
 - [TRLinkPartnersListResponse](docs/models/TRLinkPartnersListResponse.md)
 - [TRLinkPolicyResponse](docs/models/TRLinkPolicyResponse.md)
 - [TRLinkPostScreeningAction](docs/models/TRLinkPostScreeningAction.md)
 - [TRLinkPostScreeningRule](docs/models/TRLinkPostScreeningRule.md)
 - [TRLinkPostScreeningRule2](docs/models/TRLinkPostScreeningRule2.md)
 - [TRLinkPreScreeningAction](docs/models/TRLinkPreScreeningAction.md)
 - [TRLinkPreScreeningAction2](docs/models/TRLinkPreScreeningAction2.md)
 - [TRLinkPreScreeningActionEnum](docs/models/TRLinkPreScreeningActionEnum.md)
 - [TRLinkPreScreeningRule](docs/models/TRLinkPreScreeningRule.md)
 - [TRLinkPreScreeningRule2](docs/models/TRLinkPreScreeningRule2.md)
 - [TRLinkProviderData](docs/models/TRLinkProviderData.md)
 - [TRLinkProviderResult](docs/models/TRLinkProviderResult.md)
 - [TRLinkProviderResultWithRule](docs/models/TRLinkProviderResultWithRule.md)
 - [TRLinkProviderResultWithRule2](docs/models/TRLinkProviderResultWithRule2.md)
 - [TRLinkPublicAssetInfo](docs/models/TRLinkPublicAssetInfo.md)
 - [TRLinkPublicKeyResponse](docs/models/TRLinkPublicKeyResponse.md)
 - [TRLinkRedirectTrmRequest](docs/models/TRLinkRedirectTrmRequest.md)
 - [TRLinkRegistrationResult](docs/models/TRLinkRegistrationResult.md)
 - [TRLinkRegistrationResultFullPayload](docs/models/TRLinkRegistrationResultFullPayload.md)
 - [TRLinkRegistrationStatus](docs/models/TRLinkRegistrationStatus.md)
 - [TRLinkRegistrationStatusEnum](docs/models/TRLinkRegistrationStatusEnum.md)
 - [TRLinkRequiredAction](docs/models/TRLinkRequiredAction.md)
 - [TRLinkRequiredActionData](docs/models/TRLinkRequiredActionData.md)
 - [TRLinkRequiredField](docs/models/TRLinkRequiredField.md)
 - [TRLinkResolveActionData](docs/models/TRLinkResolveActionData.md)
 - [TRLinkResolveActionRequest](docs/models/TRLinkResolveActionRequest.md)
 - [TRLinkResult](docs/models/TRLinkResult.md)
 - [TRLinkResultFullPayload](docs/models/TRLinkResultFullPayload.md)
 - [TRLinkRuleBase](docs/models/TRLinkRuleBase.md)
 - [TRLinkSetDestinationTravelRuleMessageIdRequest](docs/models/TRLinkSetDestinationTravelRuleMessageIdRequest.md)
 - [TRLinkSetDestinationTravelRuleMessageIdResponse](docs/models/TRLinkSetDestinationTravelRuleMessageIdResponse.md)
 - [TRLinkSetTransactionTravelRuleMessageIdRequest](docs/models/TRLinkSetTransactionTravelRuleMessageIdRequest.md)
 - [TRLinkSetTransactionTravelRuleMessageIdResponse](docs/models/TRLinkSetTransactionTravelRuleMessageIdResponse.md)
 - [TRLinkSourceTransferPeerPath](docs/models/TRLinkSourceTransferPeerPath.md)
 - [TRLinkTestConnectionResponse](docs/models/TRLinkTestConnectionResponse.md)
 - [TRLinkThresholds](docs/models/TRLinkThresholds.md)
 - [TRLinkTransactionDirection](docs/models/TRLinkTransactionDirection.md)
 - [TRLinkTransferPeerPath](docs/models/TRLinkTransferPeerPath.md)
 - [TRLinkTrmDirection](docs/models/TRLinkTrmDirection.md)
 - [TRLinkTrmInfoResponse](docs/models/TRLinkTrmInfoResponse.md)
 - [TRLinkTrmScreeningStatus](docs/models/TRLinkTrmScreeningStatus.md)
 - [TRLinkTrmScreeningStatusEnum](docs/models/TRLinkTrmScreeningStatusEnum.md)
 - [TRLinkTrmStatus](docs/models/TRLinkTrmStatus.md)
 - [TRLinkTxnInfo](docs/models/TRLinkTxnInfo.md)
 - [TRLinkUpdateCustomerRequest](docs/models/TRLinkUpdateCustomerRequest.md)
 - [TRLinkVaspDto](docs/models/TRLinkVaspDto.md)
 - [TRLinkVaspGeographicAddress](docs/models/TRLinkVaspGeographicAddress.md)
 - [TRLinkVaspListDto](docs/models/TRLinkVaspListDto.md)
 - [TRLinkVaspNationalIdentification](docs/models/TRLinkVaspNationalIdentification.md)
 - [TRLinkVerdict](docs/models/TRLinkVerdict.md)
 - [TRLinkVerdictEnum](docs/models/TRLinkVerdictEnum.md)
 - [Tag](docs/models/Tag.md)
 - [TagAttachmentOperationAction](docs/models/TagAttachmentOperationAction.md)
 - [TagType](docs/models/TagType.md)
 - [TagsPagedResponse](docs/models/TagsPagedResponse.md)
 - [TagsSettingApprovalRequest](docs/models/TagsSettingApprovalRequest.md)
 - [TagsSettings](docs/models/TagsSettings.md)
 - [TemplatesPaginatedResponse](docs/models/TemplatesPaginatedResponse.md)
 - [TempoTransferDestination](docs/models/TempoTransferDestination.md)
 - [TempoTransferDestinationItem](docs/models/TempoTransferDestinationItem.md)
 - [TempoTransferSource](docs/models/TempoTransferSource.md)
 - [ThirdPartyRouting](docs/models/ThirdPartyRouting.md)
 - [TimeBasedTrigger](docs/models/TimeBasedTrigger.md)
 - [TimeInForce](docs/models/TimeInForce.md)
 - [TimePeriodConfig](docs/models/TimePeriodConfig.md)
 - [TimePeriodMatchType](docs/models/TimePeriodMatchType.md)
 - [ToCollateralTransaction](docs/models/ToCollateralTransaction.md)
 - [ToExchangeTransaction](docs/models/ToExchangeTransaction.md)
 - [TokenCollectionResponse](docs/models/TokenCollectionResponse.md)
 - [TokenContractSummaryResponse](docs/models/TokenContractSummaryResponse.md)
 - [TokenInfoNotFoundErrorResponse](docs/models/TokenInfoNotFoundErrorResponse.md)
 - [TokenLinkDto](docs/models/TokenLinkDto.md)
 - [TokenLinkDtoTokenMetadata](docs/models/TokenLinkDtoTokenMetadata.md)
 - [TokenLinkExistsHttpError](docs/models/TokenLinkExistsHttpError.md)
 - [TokenLinkNotMultichainCompatibleHttpError](docs/models/TokenLinkNotMultichainCompatibleHttpError.md)
 - [TokenLinkRequestDto](docs/models/TokenLinkRequestDto.md)
 - [TokenOwnershipResponse](docs/models/TokenOwnershipResponse.md)
 - [TokenOwnershipSpamUpdatePayload](docs/models/TokenOwnershipSpamUpdatePayload.md)
 - [TokenOwnershipStatusUpdatePayload](docs/models/TokenOwnershipStatusUpdatePayload.md)
 - [TokenResponse](docs/models/TokenResponse.md)
 - [TokensPaginatedResponse](docs/models/TokensPaginatedResponse.md)
 - [TotalSupplyItemDto](docs/models/TotalSupplyItemDto.md)
 - [TotalSupplyPagedResponse](docs/models/TotalSupplyPagedResponse.md)
 - [TotalSupplyPagedResponse2](docs/models/TotalSupplyPagedResponse2.md)
 - [TradeClass](docs/models/TradeClass.md)
 - [TradingAccountType](docs/models/TradingAccountType.md)
 - [TradingErrorSchema](docs/models/TradingErrorSchema.md)
 - [TradingPair](docs/models/TradingPair.md)
 - [TradingPairAggregation](docs/models/TradingPairAggregation.md)
 - [TradingPairSide](docs/models/TradingPairSide.md)
 - [TradingPairsListPage](docs/models/TradingPairsListPage.md)
 - [TradingProvider](docs/models/TradingProvider.md)
 - [Transaction](docs/models/Transaction.md)
 - [TransactionConfigurations](docs/models/TransactionConfigurations.md)
 - [TransactionDirection](docs/models/TransactionDirection.md)
 - [TransactionFee](docs/models/TransactionFee.md)
 - [TransactionOperation](docs/models/TransactionOperation.md)
 - [TransactionOperationEnum](docs/models/TransactionOperationEnum.md)
 - [TransactionReceiptResponse](docs/models/TransactionReceiptResponse.md)
 - [TransactionRequest](docs/models/TransactionRequest.md)
 - [TransactionRequestAmount](docs/models/TransactionRequestAmount.md)
 - [TransactionRequestDestination](docs/models/TransactionRequestDestination.md)
 - [TransactionRequestFee](docs/models/TransactionRequestFee.md)
 - [TransactionRequestGasLimit](docs/models/TransactionRequestGasLimit.md)
 - [TransactionRequestGasPrice](docs/models/TransactionRequestGasPrice.md)
 - [TransactionRequestNetworkFee](docs/models/TransactionRequestNetworkFee.md)
 - [TransactionRequestNetworkStaking](docs/models/TransactionRequestNetworkStaking.md)
 - [TransactionRequestPriorityFee](docs/models/TransactionRequestPriorityFee.md)
 - [TransactionResponse](docs/models/TransactionResponse.md)
 - [TransactionResponseContractCallDecodedData](docs/models/TransactionResponseContractCallDecodedData.md)
 - [TransactionResponseDestination](docs/models/TransactionResponseDestination.md)
 - [TransactionTag](docs/models/TransactionTag.md)
 - [TransferConfigOperation](docs/models/TransferConfigOperation.md)
 - [TransferDirectionEnum](docs/models/TransferDirectionEnum.md)
 - [TransferOperationConfigParams](docs/models/TransferOperationConfigParams.md)
 - [TransferOperationExecution](docs/models/TransferOperationExecution.md)
 - [TransferOperationExecutionOutput](docs/models/TransferOperationExecutionOutput.md)
 - [TransferOperationExecutionParams](docs/models/TransferOperationExecutionParams.md)
 - [TransferOperationExecutionParamsExecutionParams](docs/models/TransferOperationExecutionParamsExecutionParams.md)
 - [TransferOperationFailure](docs/models/TransferOperationFailure.md)
 - [TransferOperationFailureData](docs/models/TransferOperationFailureData.md)
 - [TransferOperationPreview](docs/models/TransferOperationPreview.md)
 - [TransferOperationPreviewOutput](docs/models/TransferOperationPreviewOutput.md)
 - [TransferOperationType](docs/models/TransferOperationType.md)
 - [TransferPeerPathSubType](docs/models/TransferPeerPathSubType.md)
 - [TransferPeerPathType](docs/models/TransferPeerPathType.md)
 - [TransferPeerSubTypeEnum](docs/models/TransferPeerSubTypeEnum.md)
 - [TransferPeerTypeEnum](docs/models/TransferPeerTypeEnum.md)
 - [TransferPeerTypeEnum2](docs/models/TransferPeerTypeEnum2.md)
 - [TransferRail](docs/models/TransferRail.md)
 - [TransferReceipt](docs/models/TransferReceipt.md)
 - [TransferRequest](docs/models/TransferRequest.md)
 - [TransferRequestCounts](docs/models/TransferRequestCounts.md)
 - [TransferRequestRow](docs/models/TransferRequestRow.md)
 - [TransferRequestState](docs/models/TransferRequestState.md)
 - [TransferRequestStateFilter](docs/models/TransferRequestStateFilter.md)
 - [TransferRequestStatusSummary](docs/models/TransferRequestStatusSummary.md)
 - [TransferRequestsPagedResponse](docs/models/TransferRequestsPagedResponse.md)
 - [TransferValidationFailure](docs/models/TransferValidationFailure.md)
 - [TravelRuleActionEnum](docs/models/TravelRuleActionEnum.md)
 - [TravelRuleAddress](docs/models/TravelRuleAddress.md)
 - [TravelRuleCreateTransactionRequest](docs/models/TravelRuleCreateTransactionRequest.md)
 - [TravelRuleDateAndPlaceOfBirth](docs/models/TravelRuleDateAndPlaceOfBirth.md)
 - [TravelRuleDirectionEnum](docs/models/TravelRuleDirectionEnum.md)
 - [TravelRuleFieldsEnum](docs/models/TravelRuleFieldsEnum.md)
 - [TravelRuleGeographicAddress](docs/models/TravelRuleGeographicAddress.md)
 - [TravelRuleGetAllVASPsResponse](docs/models/TravelRuleGetAllVASPsResponse.md)
 - [TravelRuleIssuer](docs/models/TravelRuleIssuer.md)
 - [TravelRuleIssuers](docs/models/TravelRuleIssuers.md)
 - [TravelRuleLegalNameIdentifier](docs/models/TravelRuleLegalNameIdentifier.md)
 - [TravelRuleLegalPerson](docs/models/TravelRuleLegalPerson.md)
 - [TravelRuleLegalPersonNameIdentifier](docs/models/TravelRuleLegalPersonNameIdentifier.md)
 - [TravelRuleMatchedRule](docs/models/TravelRuleMatchedRule.md)
 - [TravelRuleNationalIdentification](docs/models/TravelRuleNationalIdentification.md)
 - [TravelRuleNaturalNameIdentifier](docs/models/TravelRuleNaturalNameIdentifier.md)
 - [TravelRuleNaturalPerson](docs/models/TravelRuleNaturalPerson.md)
 - [TravelRuleNaturalPersonNameIdentifier](docs/models/TravelRuleNaturalPersonNameIdentifier.md)
 - [TravelRuleNotationEnum](docs/models/TravelRuleNotationEnum.md)
 - [TravelRuleOwnershipProof](docs/models/TravelRuleOwnershipProof.md)
 - [TravelRulePerson](docs/models/TravelRulePerson.md)
 - [TravelRulePiiIVMS](docs/models/TravelRulePiiIVMS.md)
 - [TravelRulePolicyRuleResponse](docs/models/TravelRulePolicyRuleResponse.md)
 - [TravelRulePrescreeningRule](docs/models/TravelRulePrescreeningRule.md)
 - [TravelRuleProvider](docs/models/TravelRuleProvider.md)
 - [TravelRuleResult](docs/models/TravelRuleResult.md)
 - [TravelRuleStatusEnum](docs/models/TravelRuleStatusEnum.md)
 - [TravelRuleTransactionBlockchainInfo](docs/models/TravelRuleTransactionBlockchainInfo.md)
 - [TravelRuleUpdateVASPDetails](docs/models/TravelRuleUpdateVASPDetails.md)
 - [TravelRuleVASP](docs/models/TravelRuleVASP.md)
 - [TravelRuleVASPCompliancePhaseData](docs/models/TravelRuleVASPCompliancePhaseData.md)
 - [TravelRuleVASPExternalEntity](docs/models/TravelRuleVASPExternalEntity.md)
 - [TravelRuleVASPExternalEntityConfig](docs/models/TravelRuleVASPExternalEntityConfig.md)
 - [TravelRuleVASPExternalEntityRegistration](docs/models/TravelRuleVASPExternalEntityRegistration.md)
 - [TravelRuleValidateDateAndPlaceOfBirth](docs/models/TravelRuleValidateDateAndPlaceOfBirth.md)
 - [TravelRuleValidateFullTransactionRequest](docs/models/TravelRuleValidateFullTransactionRequest.md)
 - [TravelRuleValidateGeographicAddress](docs/models/TravelRuleValidateGeographicAddress.md)
 - [TravelRuleValidateLegalNameIdentifier](docs/models/TravelRuleValidateLegalNameIdentifier.md)
 - [TravelRuleValidateLegalPerson](docs/models/TravelRuleValidateLegalPerson.md)
 - [TravelRuleValidateLegalPersonNameIdentifier](docs/models/TravelRuleValidateLegalPersonNameIdentifier.md)
 - [TravelRuleValidateNationalIdentification](docs/models/TravelRuleValidateNationalIdentification.md)
 - [TravelRuleValidateNaturalNameIdentifier](docs/models/TravelRuleValidateNaturalNameIdentifier.md)
 - [TravelRuleValidateNaturalPerson](docs/models/TravelRuleValidateNaturalPerson.md)
 - [TravelRuleValidateNaturalPersonNameIdentifier](docs/models/TravelRuleValidateNaturalPersonNameIdentifier.md)
 - [TravelRuleValidatePerson](docs/models/TravelRuleValidatePerson.md)
 - [TravelRuleValidatePiiIVMS](docs/models/TravelRuleValidatePiiIVMS.md)
 - [TravelRuleValidateTransactionRequest](docs/models/TravelRuleValidateTransactionRequest.md)
 - [TravelRuleValidateTransactionResponse](docs/models/TravelRuleValidateTransactionResponse.md)
 - [TravelRuleVaspForVault](docs/models/TravelRuleVaspForVault.md)
 - [TravelRuleVerdictEnum](docs/models/TravelRuleVerdictEnum.md)
 - [TriggerOmnibusSweepRequest](docs/models/TriggerOmnibusSweepRequest.md)
 - [TriggerOmnibusSweepResponse](docs/models/TriggerOmnibusSweepResponse.md)
 - [TriggerRuleOutcomeEnum](docs/models/TriggerRuleOutcomeEnum.md)
 - [TriggerScreeningRequest](docs/models/TriggerScreeningRequest.md)
 - [TriggerScreeningResponse](docs/models/TriggerScreeningResponse.md)
 - [TriggerValidationFlowResponse](docs/models/TriggerValidationFlowResponse.md)
 - [TrustProofOfAddressCreateResponse](docs/models/TrustProofOfAddressCreateResponse.md)
 - [TrustProofOfAddressRequest](docs/models/TrustProofOfAddressRequest.md)
 - [TrustProofOfAddressResponse](docs/models/TrustProofOfAddressResponse.md)
 - [TxLog](docs/models/TxLog.md)
 - [TypedMessageTransactionStatusEnum](docs/models/TypedMessageTransactionStatusEnum.md)
 - [USWireAddress](docs/models/USWireAddress.md)
 - [USWireDestination](docs/models/USWireDestination.md)
 - [UnfreezeTransactionResponse](docs/models/UnfreezeTransactionResponse.md)
 - [UnmanagedWallet](docs/models/UnmanagedWallet.md)
 - [UnspentInput](docs/models/UnspentInput.md)
 - [UnspentInputsResponse](docs/models/UnspentInputsResponse.md)
 - [UnstakeRequest](docs/models/UnstakeRequest.md)
 - [UpdateAssetUserMetadataRequest](docs/models/UpdateAssetUserMetadataRequest.md)
 - [UpdateAutomationSettingsRequest](docs/models/UpdateAutomationSettingsRequest.md)
 - [UpdateBlockchainResponse](docs/models/UpdateBlockchainResponse.md)
 - [UpdateBulkTransferRequest](docs/models/UpdateBulkTransferRequest.md)
 - [UpdateCallbackHandlerRequest](docs/models/UpdateCallbackHandlerRequest.md)
 - [UpdateCallbackHandlerResponse](docs/models/UpdateCallbackHandlerResponse.md)
 - [UpdateConnectedAccountCredentialsRequest](docs/models/UpdateConnectedAccountCredentialsRequest.md)
 - [UpdateConnectedAccountCredentialsResponse](docs/models/UpdateConnectedAccountCredentialsResponse.md)
 - [UpdateCounterpartyGroupRequest](docs/models/UpdateCounterpartyGroupRequest.md)
 - [UpdateDraftRequest](docs/models/UpdateDraftRequest.md)
 - [UpdateFindingExternalRequest](docs/models/UpdateFindingExternalRequest.md)
 - [UpdateLegalEntityRequest](docs/models/UpdateLegalEntityRequest.md)
 - [UpdateOmnibusAddressDescriptionRequest](docs/models/UpdateOmnibusAddressDescriptionRequest.md)
 - [UpdateTagRequest](docs/models/UpdateTagRequest.md)
 - [UpdateTokenOwnershipStatusDto](docs/models/UpdateTokenOwnershipStatusDto.md)
 - [UpdateTokensOwnershipSpamRequest](docs/models/UpdateTokensOwnershipSpamRequest.md)
 - [UpdateTokensOwnershipStatusRequest](docs/models/UpdateTokensOwnershipStatusRequest.md)
 - [UpdateTransferRequestRequest](docs/models/UpdateTransferRequestRequest.md)
 - [UpdateTransferRequestResponse](docs/models/UpdateTransferRequestResponse.md)
 - [UpdateVaultAccountAssetAddressRequest](docs/models/UpdateVaultAccountAssetAddressRequest.md)
 - [UpdateVaultAccountRequest](docs/models/UpdateVaultAccountRequest.md)
 - [UpdateWebhookCustomHeadersRequest](docs/models/UpdateWebhookCustomHeadersRequest.md)
 - [UpdateWebhookMtlsConfigRequest](docs/models/UpdateWebhookMtlsConfigRequest.md)
 - [UpdateWebhookOauthRequest](docs/models/UpdateWebhookOauthRequest.md)
 - [UpdateWebhookRequest](docs/models/UpdateWebhookRequest.md)
 - [UpdateWorkflowStatusRequest](docs/models/UpdateWorkflowStatusRequest.md)
 - [UpdateWorkflowStatusResponse](docs/models/UpdateWorkflowStatusResponse.md)
 - [UpsertUtxoSelectionConfigRequest](docs/models/UpsertUtxoSelectionConfigRequest.md)
 - [UsWirePaymentInfo](docs/models/UsWirePaymentInfo.md)
 - [UsdValuation](docs/models/UsdValuation.md)
 - [UsdcGatewayWalletAsset](docs/models/UsdcGatewayWalletAsset.md)
 - [UsdcGatewayWalletInfoResponse](docs/models/UsdcGatewayWalletInfoResponse.md)
 - [UsdcGatewayWalletStatusResponse](docs/models/UsdcGatewayWalletStatusResponse.md)
 - [UserGroupCreateRequest](docs/models/UserGroupCreateRequest.md)
 - [UserGroupCreateResponse](docs/models/UserGroupCreateResponse.md)
 - [UserGroupResponse](docs/models/UserGroupResponse.md)
 - [UserGroupUpdateRequest](docs/models/UserGroupUpdateRequest.md)
 - [UserGroupsResponse](docs/models/UserGroupsResponse.md)
 - [UserResponse](docs/models/UserResponse.md)
 - [UserRole](docs/models/UserRole.md)
 - [UserStatus](docs/models/UserStatus.md)
 - [UserType](docs/models/UserType.md)
 - [UtxoBoostErrorResponse](docs/models/UtxoBoostErrorResponse.md)
 - [UtxoBoostErrorResponseOneOf](docs/models/UtxoBoostErrorResponseOneOf.md)
 - [UtxoBoostTransactionRequest](docs/models/UtxoBoostTransactionRequest.md)
 - [UtxoBoostTransactionResponse](docs/models/UtxoBoostTransactionResponse.md)
 - [UtxoIdentifier](docs/models/UtxoIdentifier.md)
 - [UtxoInput](docs/models/UtxoInput.md)
 - [UtxoInput2](docs/models/UtxoInput2.md)
 - [UtxoInputSelection](docs/models/UtxoInputSelection.md)
 - [UtxoLabelFailure](docs/models/UtxoLabelFailure.md)
 - [UtxoLabelsErrorResponse](docs/models/UtxoLabelsErrorResponse.md)
 - [UtxoOutput](docs/models/UtxoOutput.md)
 - [UtxoSelectionConfigEntry](docs/models/UtxoSelectionConfigEntry.md)
 - [UtxoSelectionConfigResponse](docs/models/UtxoSelectionConfigResponse.md)
 - [UtxoSelectionConfigSourceEnum](docs/models/UtxoSelectionConfigSourceEnum.md)
 - [UtxoSelectionFilters](docs/models/UtxoSelectionFilters.md)
 - [UtxoSelectionParams](docs/models/UtxoSelectionParams.md)
 - [UtxoSelectionStrategyEnum](docs/models/UtxoSelectionStrategyEnum.md)
 - [ValidateAddressResponse](docs/models/ValidateAddressResponse.md)
 - [ValidateBulkTransferRequest](docs/models/ValidateBulkTransferRequest.md)
 - [ValidateLayerZeroChannelResponse](docs/models/ValidateLayerZeroChannelResponse.md)
 - [ValidationKeyDto](docs/models/ValidationKeyDto.md)
 - [Validator](docs/models/Validator.md)
 - [VaultAccount](docs/models/VaultAccount.md)
 - [VaultAccountTagAttachmentOperation](docs/models/VaultAccountTagAttachmentOperation.md)
 - [VaultAccountTagAttachmentPendingOperation](docs/models/VaultAccountTagAttachmentPendingOperation.md)
 - [VaultAccountTagAttachmentRejectedOperation](docs/models/VaultAccountTagAttachmentRejectedOperation.md)
 - [VaultAccountsFilters](docs/models/VaultAccountsFilters.md)
 - [VaultAccountsPagedResponse](docs/models/VaultAccountsPagedResponse.md)
 - [VaultAccountsPagedResponsePaging](docs/models/VaultAccountsPagedResponsePaging.md)
 - [VaultAccountsTagAttachmentOperationsRequest](docs/models/VaultAccountsTagAttachmentOperationsRequest.md)
 - [VaultAccountsTagAttachmentOperationsResponse](docs/models/VaultAccountsTagAttachmentOperationsResponse.md)
 - [VaultActionStatus](docs/models/VaultActionStatus.md)
 - [VaultAsset](docs/models/VaultAsset.md)
 - [VaultWalletAddress](docs/models/VaultWalletAddress.md)
 - [VendorDto](docs/models/VendorDto.md)
 - [VerdictConfig](docs/models/VerdictConfig.md)
 - [VersionSummary](docs/models/VersionSummary.md)
 - [WalletAsset](docs/models/WalletAsset.md)
 - [WalletAssetAdditionalInfo](docs/models/WalletAssetAdditionalInfo.md)
 - [Webhook](docs/models/Webhook.md)
 - [WebhookCustomHeadersMap](docs/models/WebhookCustomHeadersMap.md)
 - [WebhookCustomHeadersMapUpdate](docs/models/WebhookCustomHeadersMapUpdate.md)
 - [WebhookCustomHeadersSet](docs/models/WebhookCustomHeadersSet.md)
 - [WebhookCustomHeadersSetList](docs/models/WebhookCustomHeadersSetList.md)
 - [WebhookEvent](docs/models/WebhookEvent.md)
 - [WebhookMetric](docs/models/WebhookMetric.md)
 - [WebhookMtlsConfig](docs/models/WebhookMtlsConfig.md)
 - [WebhookMtlsConfigsList](docs/models/WebhookMtlsConfigsList.md)
 - [WebhookMtlsCsrResponse](docs/models/WebhookMtlsCsrResponse.md)
 - [WebhookMtlsKeyAlgorithm](docs/models/WebhookMtlsKeyAlgorithm.md)
 - [WebhookOauthCredentials](docs/models/WebhookOauthCredentials.md)
 - [WebhookOauthCustomBodyParams](docs/models/WebhookOauthCustomBodyParams.md)
 - [WebhookOauthCustomBodyParamsUpdate](docs/models/WebhookOauthCustomBodyParamsUpdate.md)
 - [WebhookOauthCustomJwtClaims](docs/models/WebhookOauthCustomJwtClaims.md)
 - [WebhookOauthCustomJwtClaimsUpdate](docs/models/WebhookOauthCustomJwtClaimsUpdate.md)
 - [WebhookOauthList](docs/models/WebhookOauthList.md)
 - [WebhookOauthSigningAlg](docs/models/WebhookOauthSigningAlg.md)
 - [WebhookPaginatedResponse](docs/models/WebhookPaginatedResponse.md)
 - [WithdrawRequest](docs/models/WithdrawRequest.md)
 - [WorkflowConfigStatus](docs/models/WorkflowConfigStatus.md)
 - [WorkflowConfigurationId](docs/models/WorkflowConfigurationId.md)
 - [WorkflowExecutionOperation](docs/models/WorkflowExecutionOperation.md)
 - [WorkflowStatusEnum](docs/models/WorkflowStatusEnum.md)
 - [Workspace](docs/models/Workspace.md)
 - [WriteAbiFunction](docs/models/WriteAbiFunction.md)
 - [WriteCallFunctionDto](docs/models/WriteCallFunctionDto.md)
 - [WriteCallFunctionDtoAbiFunction](docs/models/WriteCallFunctionDtoAbiFunction.md)
 - [WriteCallFunctionResponseDto](docs/models/WriteCallFunctionResponseDto.md)



<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="bearerTokenAuth"></a>
### bearerTokenAuth

- **Type**: Bearer authentication (JWT)

<a id="ApiKeyAuth"></a>
### ApiKeyAuth

- **Type**: API key
- **API key parameter name**: X-API-Key
- **Location**: HTTP header


## Author

support@fireblocks.com
