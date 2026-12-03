# Hooks Reference

Complete API reference for all StellarKit UI React hooks.

## `useAccountBalance`

Fetches native XLM and custom asset balances for a Stellar public key.

### TypeScript Types

```ts
export interface AssetBalance { assetCode: string; assetIssuer?: string; assetType: string; balance: string; }
export interface UseAccountBalanceOptions { publicKey?: string | null; refreshInterval?: number; enabled?: boolean; }
export interface UseAccountBalanceReturn { xlmBalance: string; balances: AssetBalance[]; isLoading: boolean; error: Error | null; refetch: () => Promise<void>; }
```

### Parameters

- `publicKey` (`string | null`, optional): Stellar `G...` address.
- `refreshInterval` (`number`, default `15000`): Polling interval in ms.
- `enabled` (`boolean`, default `true`): Enable automatic fetching.

### Return Values

- `xlmBalance` (`string`): Native XLM balance.
- `balances` (`AssetBalance[]`): All account balances.
- `isLoading` (`boolean`): Initial loading state.
- `error` (`Error | null`): Request error.
- `refetch` (`() => Promise<void>`): Manual refresh trigger.

### Usage Example

```tsx
import { useAccountBalance } from "@stellarkit/ui";

const { xlmBalance, balances, isLoading } = useAccountBalance({ publicKey });
```

## `useTransactionHistory`

Retrieves paginated Horizon transaction records for a Stellar account.

### TypeScript Types

```ts
export interface StellarTransactionRecord { id: string; hash: string; ledger: number; createdAt: string; sourceAccount: string; feeCharged: string; operationCount: number; successful: boolean; pagingToken: string; }
export interface UseTransactionHistoryOptions { publicKey?: string | null; limit?: number; order?: "asc" | "desc"; includeFailed?: boolean; }
export interface UseTransactionHistoryReturn { transactions: StellarTransactionRecord[]; isLoading: boolean; isFetchingMore: boolean; error: Error | null; hasMore: boolean; fetchMore: () => Promise<void>; refetch: () => Promise<void>; }
```

### Parameters

- `publicKey` (`string | null`, optional): Stellar `G...` address.
- `limit` (`number`, default `10`): Records per page.
- `order` (`"asc" | "desc"`, default `"desc"`): Sort order.
- `includeFailed` (`boolean`, default `false`): Include failed transactions.

### Return Values

- `transactions` (`StellarTransactionRecord[]`): Transaction list.
- `isLoading` (`boolean`): Initial loading flag.
- `isFetchingMore` (`boolean`): Pagination loading flag.
- `error` (`Error | null`): Request error.
- `hasMore` (`boolean`): More pages available.
- `fetchMore` / `refetch` (`() => Promise<void>`): Pagination and reload helpers.

### Usage Example

```tsx
import { useTransactionHistory } from "@stellarkit/ui";

const { transactions, hasMore, fetchMore } = useTransactionHistory({ publicKey, limit: 15 });
```

## `useWalletConnect`

Manages wallet connection lifecycle (Freighter, Albedo, xBull, Lobstr) and XDR signing.

### TypeScript Types

```ts
export type SupportedWalletId = "freighter" | "albedo" | "xbull" | "lobstr";
export interface UseWalletConnectOptions { autoConnect?: boolean; onConnect?: (publicKey: string, walletId: SupportedWalletId) => void; onDisconnect?: () => void; }
export interface UseWalletConnectReturn { publicKey: string | null; walletId: SupportedWalletId | null; isConnected: boolean; isConnecting: boolean; error: Error | null; connect: (walletId?: SupportedWalletId) => Promise<string>; disconnect: () => Promise<void>; signTransaction: (xdr: string, networkPassphrase?: string) => Promise<string>; }
```

### Parameters

- `autoConnect` (`boolean`, default `true`): Reconnect persisted session on mount.
- `onConnect` / `onDisconnect`: Optional lifecycle callbacks.

### Return Values

- `publicKey` (`string | null`): Connected public key.
- `walletId` (`SupportedWalletId | null`): Active wallet ID.
- `isConnected` / `isConnecting` (`boolean`): Connection states.
- `error` (`Error | null`): Wallet error.
- `connect`, `disconnect`, `signTransaction`: Wallet action methods.

### Usage Example

```tsx
import { useWalletConnect } from "@stellarkit/ui";

const { publicKey, isConnected, connect, disconnect } = useWalletConnect();
```

## `useStellarPrice`

Fetches live XLM spot price and 24-hour percentage change.

### TypeScript Types

```ts
export type QuoteCurrency = "usd" | "eur" | "gbp" | "btc" | "usdc";
export interface UseStellarPriceOptions { currency?: QuoteCurrency; refreshInterval?: number; }
export interface UseStellarPriceReturn { price: number | null; change24h: number | null; lastUpdated: string | null; isLoading: boolean; error: Error | null; refetch: () => Promise<void>; }
```

### Parameters

- `currency` (`QuoteCurrency`, default `"usd"`): Target quote currency.
- `refreshInterval` (`number`, default `60000`): Polling interval in ms.

### Return Values

- `price` (`number | null`): Current XLM price.
- `change24h` (`number | null`): 24h percentage change.
- `lastUpdated` (`string | null`): ISO timestamp.
- `isLoading` (`boolean`), `error` (`Error | null`), `refetch` (`() => Promise<void>`).

### Usage Example

```tsx
import { useStellarPrice } from "@stellarkit/ui";

const { price, change24h, isLoading } = useStellarPrice({ currency: "usd" });
```

## `useNetwork`

Exposes active Stellar network configuration and runtime network switching.

### TypeScript Types

```ts
export type StellarNetworkName = "mainnet" | "testnet" | "futurenet" | "standalone";
export interface StellarNetworkConfig { network: StellarNetworkName; networkPassphrase: string; horizonUrl: string; sorobanRpcUrl: string; }
export interface UseNetworkReturn { network: StellarNetworkName; networkPassphrase: string; horizonUrl: string; sorobanRpcUrl: string; isMainnet: boolean; isTestnet: boolean; switchNetwork: (network: StellarNetworkName | StellarNetworkConfig) => void; }
```

### Parameters

Takes no parameters; reads context from `<StellarKitProvider>`.

### Return Values

- `network`, `networkPassphrase`, `horizonUrl`, `sorobanRpcUrl` (`string`): Active network endpoints.
- `isMainnet` / `isTestnet` (`boolean`): Network flags.
- `switchNetwork`: Switches active network.

### Usage Example

```tsx
import { useNetwork } from "@stellarkit/ui";

const { network, isTestnet, switchNetwork } = useNetwork();
```
