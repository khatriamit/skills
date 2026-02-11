---
name: Sui Transactions
description: Complete guide to Sui transactions including Programmable Transaction Blocks (PTBs), building and signing transactions, sponsored transactions, and transaction lifecycle. Essential for any Sui application.
---

# Sui Transactions

This skill covers how transactions work on Sui — from building and signing to advanced patterns like sponsored transactions.

## Transaction Overview

A Sui transaction is the fundamental unit of activity on the network. Every mutation of on-chain state happens through a transaction.

### Transaction Types

1. **Programmable Transaction Blocks (PTBs):** User transactions composed of commands
2. **System Transactions:** Epoch changes, checkpoints (not user-initiated)

### Transaction Lifecycle

1. **Construction:** Build the PTB with inputs and commands
2. **Signing:** Sign with sender's private key
3. **Submission:** Submit to a full node
4. **Validation:** Network validates signatures, gas, and object ownership
5. **Execution:** Commands execute in order
6. **Effects:** Object changes applied atomically
7. **Finality:** Transaction is finalized (usually < 1 second)

## Programmable Transaction Blocks (PTBs)

PTBs are groups of commands that execute as a single transaction. They allow calling multiple Move functions, managing objects, and managing coins without publishing a new package.

### PTB Structure

```rust
{
    inputs: [Input],     // Objects or pure values
    commands: [Command], // Operations to execute
}
```

### Available Commands

| Command | Description | Example |
|---------|-------------|---------|
| `splitCoins` | Split coins into new coins | `tx.splitCoins(tx.gas, [tx.pure.u64(100)])` |
| `mergeCoins` | Merge multiple coins | `tx.mergeCoins(tx.object(coin1), [tx.object(coin2)])` |
| `transferObjects` | Transfer objects to address | `tx.transferObjects([obj], tx.pure.address(addr))` |
| `moveCall` | Call a Move function | `tx.moveCall({ target: '0x2::coin::split' })` |
| `makeMoveVec` | Create a vector of objects | `tx.makeMoveVec({ elements: [obj1, obj2] })` |
| `publish` | Publish a Move package | `tx.publish(modules, deps)` |
| `upgrade` | Upgrade a package | `tx.upgrade(modules, deps, pkgId, ticket)` |

### Argument Types

- **`Input(u16)`:** Reference an input by index
- **`GasCoin`:** The SUI coin used for gas (special restrictions)
- **`Result(u16)`:** Result from a previous command (single return)
- **`NestedResult(u16, u16)`:** Result from command with multiple returns

### Execution Rules

1. Commands execute **in order**
2. Results from earlier commands can be used by later commands
3. Effects are applied **atomically** — all or nothing
4. Up to **1,024 unique operations** per PTB
5. If one command fails, the **entire block fails**

### Argument Usage Rules

- `&mut T` → mutable borrow (no other borrows allowed)
- `&T` → immutable borrow (multiple allowed, no mutable borrows)
- `T` → by value (copy if `T: copy`, move otherwise)
- Objects are always **moved** (UID doesn't have `copy`)
- After a move, the argument cannot be used again

### Gas Handling

- Maximum gas budget deducted at start of execution
- Unused gas returned at end, even if gas coin changed owners
- Gas coin can only be taken by value through `TransferObjects`
- To use gas coin elsewhere, first `SplitCoins` from it

## Building PTBs with TypeScript SDK

```ts
import { Transaction } from '@mysten/sui/transactions';

const tx = new Transaction();

// Split 1000 MIST from gas coin
const [coin] = tx.splitCoins(tx.gas, [tx.pure.u64(1000)]);

// Call a Move function
tx.moveCall({
    target: '0xPACKAGE::module::function',
    arguments: [tx.object('0xOBJECT_ID'), coin],
    typeArguments: ['0x2::sui::SUI'],
});

// Transfer result to an address
tx.transferObjects([coin], tx.pure.address('0xRECIPIENT'));
```

### Complex PTB Example: Marketplace Purchase

```ts
const tx = new Transaction();

// Split payment from gas
const [payment] = tx.splitCoins(tx.gas, [tx.pure.u64(1_000_000_000)]);

// Buy two items
const [item1, item2] = tx.moveCall({
    target: '0xMARKET::marketplace::buy_two',
    arguments: [tx.object('0xMARKET_ID'), payment],
});

// Send one item + remaining gas to friend
tx.transferObjects([tx.gas, item1], tx.pure.address('0xFRIEND'));

// Keep second item for yourself
tx.transferObjects([item2], tx.pure.address('0xMY_ADDRESS'));
```

## Signing and Sending Transactions

### With TypeScript SDK

```ts
import { SuiClient } from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import { Transaction } from '@mysten/sui/transactions';

const client = new SuiClient({ url: 'https://fullnode.testnet.sui.io:443' });
const keypair = new Ed25519Keypair();

const tx = new Transaction();
tx.moveCall({ target: '0x...::module::function' });

const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
});
console.log('Digest:', result.digest);
```

### With Sui CLI

```sh
# Call a Move function
sui client call \
    --package 0xPACKAGE \
    --module my_module \
    --function my_function \
    --args 0xOBJECT_ID 42 \
    --gas-budget 10000000

# Serialize unsigned transaction (for later signing)
sui client call \
    --package 0xPACKAGE \
    --module my_module \
    --function my_function \
    --serialize-unsigned-transaction

# Sign a transaction
sui keytool sign --data <TX_BYTES>
```

### Via GraphQL

```graphql
mutation ($tx: String!, $sigs: [String!]!) {
  executeTransaction(transactionDataBcs: $tx, signatures: $sigs) {
    errors
    effects {
      status
      gasEffects { gasSummary { computationCost } }
    }
  }
}
```

## Sponsored Transactions

Allow a third party (sponsor) to pay gas fees for a user's transaction.

### How Sponsorship Works

1. User constructs the PTB (without gas coin)
2. User signs the transaction data
3. Sponsor adds gas payment and signs
4. Transaction submitted with both signatures

### TypeScript Sponsor Flow

```ts
// === User side ===
const tx = new Transaction();
tx.moveCall({ target: '0x...::module::free_mint' });
// User signs without gas
const userSignedTx = await tx.sign({ signer: userKeypair });

// === Sponsor side ===
// Sponsor receives the signed transaction, adds gas
const sponsoredTx = Transaction.from(userSignedTx.bytes);
sponsoredTx.setGasBudget(10_000_000);
sponsoredTx.setGasOwner(sponsorAddress);
// Sponsor signs
const sponsorSignature = await sponsoredTx.sign({ signer: sponsorKeypair });

// Submit with both signatures
await client.executeTransaction({
    transaction: sponsoredTx.bytes,
    signatures: [userSignedTx.signature, sponsorSignature.signature],
});
```

### Use Cases for Sponsored Transactions

- **Free-to-play games:** Sponsor pays for player actions
- **Onboarding:** New users don't need SUI to start
- **Enterprise apps:** Company pays for employee transactions
- **Promotional campaigns:** Cover gas for specific user actions

## PTB Execution Example Walkthrough

Given inputs: friend address, marketplace object, payment amount:

```
Command 0: SplitCoins(GasCoin, [100u64])
  → New coin with 100 MIST, gas coin reduced

Command 1: MoveCall("marketplace", "buy_two", [marketplace, new_coin])
  → Returns [Item1, Item2], marketplace mutated

Command 2: TransferObjects([GasCoin, Item1], friend_address)
  → Gas coin and Item1 transferred to friend

Command 3: MoveCall("sui", "tx_context", "sender", [])
  → Returns sender's address

Command 4: TransferObjects([Item2], sender_address)
  → Item2 transferred to sender
```

### End of Execution

- Input objects: Marketplace returned as shared (mutated)
- Gas coin: transferred but unused gas still returned
- All values with `drop` ability are dropped
- Shared objects must remain shared or be deleted

## Key Takeaways

1. **PTBs are the core transaction model** — compose multiple operations in one tx
2. **Up to 1,024 operations** per PTB — much cheaper than individual transactions
3. **Atomic execution** — all commands succeed or all fail
4. **Gas coin is special** — only transferable via `TransferObjects`
5. **Sponsored transactions** enable gasless UX for users
6. Results flow between commands — build complex pipelines
7. Move values without `drop` must be consumed before tx ends
