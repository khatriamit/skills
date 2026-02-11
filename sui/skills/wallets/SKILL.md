---
name: Sui Wallets
description: Guide to wallet integration on Sui including SuiLink for cross-chain wallet linking, wallet standards, and building wallet-connected dApps.
---

# Sui Wallets

This skill covers wallet integration patterns for Sui applications.

## SuiLink

SuiLink enables linking external blockchain wallets (Ethereum, Solana, etc.) to Sui addresses.

### How SuiLink Works

1. User proves ownership of an external wallet (e.g., Ethereum address)
2. Link is recorded on Sui as an on-chain attestation
3. Applications can query linked wallets for cross-chain identity

### Use Cases

- **Cross-chain identity:** Verify a user owns wallets on multiple chains
- **Airdrop eligibility:** Check Ethereum NFT holdings for Sui airdrops
- **Reputation portability:** Bring reputation from other chains
- **Multi-chain applications:** Unified user profiles across chains

## Wallet Standard

Sui wallets implement the `@mysten/wallet-standard` interface.

### Supported Features

| Feature | Description |
|---------|-------------|
| `standard:connect` | Connect wallet to dApp |
| `standard:disconnect` | Disconnect wallet |
| `standard:events` | Listen for account/network changes |
| `sui:signTransaction` | Sign a transaction without executing |
| `sui:signAndExecuteTransaction` | Sign and submit a transaction |
| `sui:signPersonalMessage` | Sign an arbitrary message |
| `sui:reportTransactionEffects` | Report effects to wallet for tracking |

### Popular Sui Wallets

| Wallet | Type | Features |
|--------|------|----------|
| Sui Wallet | Browser extension | Official, full-featured |
| Suiet | Browser extension | Multi-account, NFT gallery |
| Ethos | Browser extension | Built-in explorer |
| Martian | Browser extension | Multi-chain |
| Nightly | Mobile + Extension | DeepLink support |

## Building Wallet-Connected dApps

### Using dApp Kit (Recommended)

```sh
npm install @mysten/dapp-kit @mysten/sui @tanstack/react-query
```

### Provider Setup

```tsx
import { createNetworkConfig, SuiClientProvider, WalletProvider } from '@mysten/dapp-kit';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const { networkConfig } = createNetworkConfig({
    testnet: { url: 'https://fullnode.testnet.sui.io:443' },
    mainnet: { url: 'https://fullnode.mainnet.sui.io:443' },
});

function App() {
    return (
        <QueryClientProvider client={new QueryClient()}>
            <SuiClientProvider networks={networkConfig} defaultNetwork="testnet">
                <WalletProvider>
                    <YourApp />
                </WalletProvider>
            </SuiClientProvider>
        </QueryClientProvider>
    );
}
```

### Connect and Use Wallet

```tsx
import {
    ConnectButton,
    useCurrentAccount,
    useSignAndExecuteTransaction,
    useDisconnectWallet,
    useSuiClient,
} from '@mysten/dapp-kit';
import { Transaction } from '@mysten/sui/transactions';

function WalletDemo() {
    const account = useCurrentAccount();
    const { mutateAsync: signAndExecute } = useSignAndExecuteTransaction();
    const { mutate: disconnect } = useDisconnectWallet();
    const client = useSuiClient();

    const executeTransaction = async () => {
        const tx = new Transaction();
        tx.moveCall({
            target: '0xPACKAGE::module::function',
            arguments: [tx.pure.u64(42)],
        });

        const result = await signAndExecute({ transaction: tx });
        console.log('Transaction digest:', result.digest);

        // Wait for finality
        const txDetails = await client.waitForTransaction({
            digest: result.digest,
            options: { showEffects: true },
        });
    };

    return (
        <div>
            <ConnectButton />
            {account && (
                <>
                    <p>Connected: {account.address}</p>
                    <button onClick={executeTransaction}>Execute</button>
                    <button onClick={() => disconnect()}>Disconnect</button>
                </>
            )}
        </div>
    );
}
```

### Sign Personal Message

```tsx
import { useSignPersonalMessage } from '@mysten/dapp-kit';

function SignMessage() {
    const { mutateAsync: signMessage } = useSignPersonalMessage();

    const handleSign = async () => {
        const { signature, bytes } = await signMessage({
            message: new TextEncoder().encode('Hello from Sui!'),
        });
        console.log('Signature:', signature);
    };

    return <button onClick={handleSign}>Sign Message</button>;
}
```

### Query Account Objects

```tsx
import { useSuiClientQuery } from '@mysten/dapp-kit';

function MyObjects() {
    const account = useCurrentAccount();
    const { data } = useSuiClientQuery('getOwnedObjects', {
        owner: account?.address ?? '',
        options: { showContent: true, showType: true },
    });

    return (
        <ul>
            {data?.data.map(obj => (
                <li key={obj.data?.objectId}>{obj.data?.type}</li>
            ))}
        </ul>
    );
}
```

## Key Takeaways

1. **dApp Kit** is the recommended way to integrate wallets
2. All Sui wallets follow the **Wallet Standard** interface
3. Use **ConnectButton** for quick wallet connection UI
4. **SuiLink** enables cross-chain wallet linking
5. Always **wait for transaction finality** after execution
6. Use `useSignPersonalMessage` for non-transaction signing
