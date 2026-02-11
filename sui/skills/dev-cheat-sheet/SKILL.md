---
name: Sui Developer Cheat Sheet
description: Quick reference of best practices for Sui Move development, app architecture, signing patterns, testing, composability, package upgrades, and zkLogin security. Essential dos and don'ts for production Sui applications.
---

# Sui Developer Cheat Sheet

Quick reference on best practices for Sui Network developers.

## Move Best Practices

### General

- Follow the [Move conventions](https://move-book.com/guides/code-quality-checklist/) for consistent naming and coding style
- **Object size limit:** 250KB maximum. Transactions creating larger objects abort
- Use `vector`-backed collections (`vector`, `VecSet`, `VecMap`) only for ≤ 1000 items
- Use `Table`, `Bag`, `ObjectTable`, `ObjectBag`, `LinkedTable` for larger or unbounded collections
- **Payment pattern:** Use `fun f(payment: Coin<SUI>)` NOT `fun f(payment: &mut Coin<SUI>, amount: u64)`
  - Safer for callers — they know exactly how much they pay

### Composability

- Use **Sui Object Display** to customize how objects appear in wallets and explorers
- **Avoid self-transfers** — Return objects from functions so they can be used in subsequent PTB commands:

```move
// BAD: Self-transfer prevents PTB composition
public fun create(ctx: &mut TxContext) {
    let obj = MyObject { id: object::new(ctx) };
    transfer::transfer(obj, tx_context::sender(ctx));
}

// GOOD: Return the object for PTB composition
public fun create(ctx: &mut TxContext): MyObject {
    MyObject { id: object::new(ctx) }
}
```

### Package Upgrades

- **Packages are immutable** after publishing — anyone can call them forever
- Use **object versioning** to prevent older versions from being called
- `P1` upgrade to `P2` does NOT auto-update dependents — they must explicitly point to `P2`
- `public` function signatures cannot change — use `public(package)` for internal functions
- `struct` types cannot be deleted or modified after publishing
- Provide stable interfaces for extension packages (see Wormhole MessageTicket pattern)

### Testing

```sh
# Run tests
sui move test

# Run with coverage
sui move test --coverage

# View uncovered lines
sui move coverage source --module <name>
```

- Push coverage to **100%** if feasible
- Use `sui::test_scenario` for multi-transaction, multi-sender tests
- Use `std::unit_test` for `assert_eq!` macros
- Use `sui::test_utils::destroy` to consume test objects
- Use `std::debug::print` for debug output

## App Best Practices

### Read-After-Write Consistency

```ts
// RECOMMENDED: Sign with wallet, execute on YOUR full node
const signed = await wallet.signTransactionBlock({ transactionBlock: tx });
const result = await appFullNode.executeTransactionBlock({
    transactionBlock: signed.transactionBlockBytes,
    signature: signed.signature,
});
// Reads from appFullNode immediately reflect the write
```

vs.

```ts
// NOT RECOMMENDED: Let wallet execute (reads may lag)
const result = await wallet.signAndExecuteTransactionBlock({ transactionBlock: tx });
```

### Performance

- Implement **local cache** for frequently read data
- Use **PTBs** to batch operations instead of publishing new contracts
- Leave **gas budget, price, and coin selection** to the wallet
- Wallets should dry-run transactions to prevent failures

## Signing Best Practices

### Critical Rules

| Rule | Consequence of Violation |
|------|------------------------|
| Never sign concurrent txns touching same owned object | Object equivocation → locked until next epoch |
| Match signer count to function signature | Transaction rejection |
| Use `--serialize-output` for offline signing | N/A |

### Serialize for External Signing

```sh
sui client call \
    --package 0x... \
    --module my_module \
    --function my_func \
    --serialize-unsigned-transaction
```

### Supported Signature Schemes

- Ed25519
- Secp256k1 (Ethereum compatible)
- Secp256r1 (WebAuthn/Passkey)
- Native multisig (mixing schemes)

## zkLogin Best Practices

### Security Rules

1. **Call proving service sparingly** — only when user is about to transact
2. **Protect ephemeral private keys** — treat like passwords
3. If an unexpired ephemeral key + ZK proof leaks → **attacker can steal assets**
4. Set short expiration epochs for ephemeral keys

## Quick Reference Table

| Topic | Do | Don't |
|-------|----|-------|
| Collections | `Table` for >1000 items | `vector` for unbounded data |
| Objects | Return from functions | Self-transfer in every function |
| Payments | `fun f(payment: Coin<SUI>)` | `fun f(coin: &mut Coin, amount: u64)` |
| Upgrades | Version your shared objects | Assume dependents auto-update |
| Signing | Sequential for same objects | Concurrent txns on same object |
| Gas | Let wallet handle gas | Hardcode gas budget |
| Testing | 100% coverage | Skip edge cases |
| Cache | Local cache for reads | Over-fetch from RPC |
