---
name: Sui Advanced Development
description: Advanced Sui development practices including writing efficient smart contracts, minimizing gas fees, security best practices, wallet integrations, and maximizing application reach.
---

# Sui Advanced Development

This skill covers advanced topics for building production-grade Sui applications.

## Efficient Smart Contracts

### Minimize Object Creation

Objects have storage costs. Strategies:
- Reuse objects instead of creating new ones
- Use dynamic fields instead of creating separate objects
- Batch operations to reduce per-transaction overhead

### Optimize Data Structures

```move
// PREFER: Table for large homogeneous collections (lazy loading)
use sui::table::Table;
let users: Table<address, UserInfo> = table::new(ctx);

// AVOID: vector for large collections (loaded entirely into memory)
let users: vector<UserInfo> = vector::empty();
```

### Use Appropriate Abilities

```move
// Only add abilities you need
public struct Data has store { value: u64 }          // stored in other objects
public struct Config has key { id: UID, data: Data }  // top-level object
public struct Event has copy, drop { msg: String }     // event (no storage)
```

## Minimize Gas Fees

### Gas Cost Factors

| Factor | Impact | Optimization |
|--------|--------|-------------|
| Computation | Function calls, loops | Simplify logic, avoid deep nesting |
| Storage | Object creation/mutation | Minimize objects, use dynamic fields |
| Data size | Larger objects cost more | Keep objects small |
| Shared objects | Consensus overhead | Use owned objects when possible |

### Gas-Saving Patterns

```move
// GOOD: Split only needed amount from gas coin
let [coin] = tx.splitCoins(tx.gas, [tx.pure.u64(exact_amount)]);

// GOOD: Merge small coins to reduce object count
tx.mergeCoins(tx.object(main_coin), [tx.object(dust1), tx.object(dust2)]);

// GOOD: Batch operations in single PTB
const tx = new Transaction();
// Multiple operations in one transaction = lower overhead per operation
```

### Gas Budget Best Practices

- Use `sui client call --dry-run` to estimate gas before submission
- Set gas budget slightly above estimated cost
- Batch related operations in a single PTB

## Security Best Practices

### Access Control

```move
/// Capability pattern for access control
public struct AdminCap has key, store { id: UID }

public fun admin_only_action(
    _: &AdminCap,
    // ... other args
) {
    // Only admin with the capability can call this
}
```

### Common Vulnerabilities

| Vulnerability | Prevention |
|--------------|------------|
| Missing access control | Use Capability pattern |
| Integer overflow | Use checked arithmetic or u128/u256 |
| Reentrancy | Sui's object model prevents classic reentrancy |
| Flash loan attacks | Use `sui::random` for randomness, not predictable values |
| Shared object griefing | Rate-limit or fee-gate shared object access |
| Unvalidated inputs | Always validate user inputs with assertions |

### Object Safety

```move
// Always validate object ownership
assert!(object::owner(obj) == tx_context::sender(ctx), ENotOwner);

// Validate amounts
assert!(amount > 0, EZeroAmount);
assert!(amount <= max_amount, EExceedsMax);

// Check for empty collections
assert!(!vector::is_empty(&items), EEmptyInput);
```

### Upgrade Safety

- Use `compatible` policy for most upgrades
- Make packages `immutable` once stable
- Test upgrades on testnet before mainnet
- Never remove public functions in compatible upgrades

## Wallet Integrations

### Sui Wallet Standard

All Sui wallets implement a standard interface via `@mysten/wallet-standard`:

```ts
import { getWallets } from '@mysten/wallet-standard';

// Get all available wallets
const wallets = getWallets();

// Filter for Sui wallets
const suiWallets = wallets.filter(w =>
    w.features['sui:signAndExecuteTransaction']
);
```

### dApp Kit Integration

```tsx
import {
    ConnectButton,
    useCurrentAccount,
    useSignAndExecuteTransaction,
    useSuiClient,
} from '@mysten/dapp-kit';

function MyApp() {
    const account = useCurrentAccount();
    const client = useSuiClient();
    const { mutateAsync: signAndExecute } = useSignAndExecuteTransaction();

    async function handleAction() {
        const tx = new Transaction();
        tx.moveCall({ target: '0x...::module::function' });

        const result = await signAndExecute({ transaction: tx });
        // Wait for transaction to finalize
        await client.waitForTransaction({ digest: result.digest });
    }

    return <ConnectButton />;
}
```

## Maximize Application Reach

### Cross-Platform Considerations

- Use responsive design for web apps
- Support multiple wallet providers
- Offer sponsored transactions for onboarding
- Support zkLogin for Web2 user migration

### Performance Optimization

- Use owned objects over shared objects when possible
- Batch operations in PTBs
- Use parallel execution (owned objects don't need consensus)
- Cache frequently accessed data off-chain

## Key Takeaways

1. **Tables > Vectors** for large collections (lazy loading)
2. **Capability pattern** is the primary access control mechanism
3. **Owned objects** are faster and cheaper than shared objects
4. **PTB batching** reduces per-operation gas costs
5. Always **validate inputs** and check ownership
6. Use the **dApp Kit** for standardized wallet integration
7. Consider **sponsored transactions** for user onboarding
