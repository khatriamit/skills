---
name: Getting Started with Sui
description: Complete beginner's guide to Sui development — installing the Sui CLI, configuring the client, creating addresses, getting test coins, writing your first Move smart contract, connecting frontends, and running a local network.
---

# Getting Started with Sui

This skill covers everything needed to set up a Sui development environment and build your first application.

## Install Sui

### Recommended: suiup

```sh
curl -sSf https://sui.io/install.sh | bash
```

### From Binaries

Download pre-built binaries from https://github.com/MystenLabs/sui/releases

### Homebrew (macOS)

```sh
brew install sui
```

### Chocolatey (Windows)

```sh
choco install sui
```

### From Source (Cargo)

```sh
cargo install --locked --git https://github.com/MystenLabs/sui.git --branch devnet sui sui-faucet
```

### Verify Installation

```sh
sui --version
```

## Configure Sui Client

### First-Time Setup

```sh
# Interactive setup
sui client

# This creates ~/.sui/sui_config/client.yaml
```

### Switch Networks

```sh
# Add a network
sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443
sui client new-env --alias mainnet --rpc https://fullnode.mainnet.sui.io:443
sui client new-env --alias devnet --rpc https://fullnode.devnet.sui.io:443

# Switch to a network
sui client switch --env testnet
```

### Check Active Environment

```sh
sui client active-env
sui client active-address
sui client envs
```

## Create a Sui Address

### Generate New Address

```sh
# Create new address (Ed25519 by default)
sui client new-address ed25519

# Other schemes
sui client new-address secp256k1
sui client new-address secp256r1
```

### Import Existing Key

```sh
# Import from mnemonic
sui keytool import "<MNEMONIC>" ed25519

# Import from private key
sui keytool import <PRIVATE_KEY_BASE64> ed25519
```

### List Addresses

```sh
sui client addresses
sui client active-address
sui client switch --address <ADDRESS>
```

## Get SUI from Faucet

### CLI Faucet

```sh
# Request test SUI (testnet/devnet only)
sui client faucet

# Check balance
sui client gas
```

### Programmatic Faucet (TypeScript)

```ts
import { requestSuiFromFaucetV0, getFaucetHost } from '@mysten/sui/faucet';

await requestSuiFromFaucetV0({
    host: getFaucetHost('testnet'),
    recipient: '0xYOUR_ADDRESS',
});
```

### Discord Faucet

Use the `#devnet-faucet` or `#testnet-faucet` channels in the Sui Discord.

## Hello, World! — First Move Package

### Create a New Package

```sh
sui move new hello_world
cd hello_world
```

### Write the Module

Create `sources/hello_world.move`:

```move
module hello_world::hello_world {
    use std::string::String;

    public struct HelloObject has key, store {
        id: UID,
        message: String,
    }

    public fun mint(message: String, ctx: &mut TxContext) {
        let hello = HelloObject {
            id: object::new(ctx),
            message,
        };
        transfer::public_transfer(hello, tx_context::sender(ctx));
    }
}
```

### Build and Test

```sh
# Build the package
sui move build

# Run tests
sui move test
```

### Publish

```sh
# Publish to the active network
sui client publish --gas-budget 100000000
```

### Call the Function

```sh
sui client call \
    --package <PACKAGE_ID> \
    --module hello_world \
    --function mint \
    --args "Hello from Sui!" \
    --gas-budget 10000000
```

## Connect a Frontend

### Install the TypeScript SDK

```sh
npm install @mysten/sui @mysten/dapp-kit @tanstack/react-query
```

### Basic Client Setup

```ts
import { SuiClient } from '@mysten/sui/client';

const client = new SuiClient({
    url: 'https://fullnode.testnet.sui.io:443',
});

// Get owned objects
const objects = await client.getOwnedObjects({
    owner: '0xYOUR_ADDRESS',
});

// Call a Move function
import { Transaction } from '@mysten/sui/transactions';

const tx = new Transaction();
tx.moveCall({
    target: '<PACKAGE>::module::function',
    arguments: [tx.pure.string('Hello!')],
});
```

### React Integration with dApp Kit

```tsx
import { createNetworkConfig, SuiClientProvider, WalletProvider } from '@mysten/dapp-kit';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const { networkConfig } = createNetworkConfig({
    testnet: { url: 'https://fullnode.testnet.sui.io:443' },
    mainnet: { url: 'https://fullnode.mainnet.sui.io:443' },
});

const queryClient = new QueryClient();

function App() {
    return (
        <QueryClientProvider client={queryClient}>
            <SuiClientProvider networks={networkConfig} defaultNetwork="testnet">
                <WalletProvider>
                    <YourApp />
                </WalletProvider>
            </SuiClientProvider>
        </QueryClientProvider>
    );
}
```

### Connect Wallet

```tsx
import { ConnectButton, useCurrentAccount, useSignAndExecuteTransaction } from '@mysten/dapp-kit';

function MyComponent() {
    const account = useCurrentAccount();
    const { mutate: signAndExecute } = useSignAndExecuteTransaction();

    const handleClick = () => {
        const tx = new Transaction();
        tx.moveCall({ target: '...' });
        signAndExecute({ transaction: tx });
    };

    return (
        <div>
            <ConnectButton />
            {account && <p>Connected: {account.address}</p>}
            <button onClick={handleClick}>Execute</button>
        </div>
    );
}
```

## Local Network

### Start a Local Network

```sh
# Start a local Sui network with a faucet
RUST_LOG="off,sui_node=info" sui start --with-faucet --force-regenesis
```

### Configure Client for Local

```sh
sui client new-env --alias local --rpc http://127.0.0.1:9000
sui client switch --env local
```

### Local Network Details

- **RPC:** http://127.0.0.1:9000
- **Faucet:** http://127.0.0.1:9123/gas
- **GraphQL:** http://127.0.0.1:9125

## SUI Wallets

Popular Sui wallets for development and testing:
- **Sui Wallet** (official browser extension)
- **Suiet** (browser extension)
- **Ethos Wallet** (browser extension)
- **Martian Wallet** (browser extension)

## Key Takeaways

1. **Install Sui** with `curl -sSf https://sui.io/install.sh | bash`
2. **Test coins** are free from faucet (testnet/devnet only)
3. **`sui move new`** creates a new package scaffold
4. **`sui client publish`** deploys to the active network
5. Use **dApp Kit** for React frontends with wallet integration
6. **Local network** is ideal for development — includes faucet and GraphQL
