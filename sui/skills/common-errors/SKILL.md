---
name: Sui Common Errors & Troubleshooting
description: Comprehensive troubleshooting guide for common Sui development errors including address errors, Move package compilation errors, system errors, and transaction errors with solutions.
---

# Sui Common Errors & Troubleshooting

Quick reference for diagnosing and fixing common Sui development errors.

## Address Errors

### `Failed to build Move modules: Unresolved addresses found`

**Cause:** Using a named address (e.g., `std`) without assigning it in `Move.toml`.

**Fix:** Add the address to `[addresses]` in `Move.toml`:
```toml
[addresses]
std = "0x1"
my_package = "0x0"
```

### `Invalid Sui Address`

**Cause:** Address doesn't conform to valid format.

**Fix:** Ensure address:
- Starts with `0x`
- Is 64 hex digits long (32 bytes)
- Contains only hex characters (0-9, a-f, A-F)

## Move Package Errors

### `Invalid URL: relative URL without a base`

**Cause:** Using a relative URL string instead of absolute.

**Fix:** Always use full URLs including `http://` or `https://`:
```move
let url = url::new_unsafe_from_bytes(b"https://example.com/image.png");
```

### `Failed to resolve dependencies for package`

**Cause:** Dependency path is incorrect or `Move.toml` is missing.

**Fix:** Verify each dependency in `Move.toml`:
- Path exists and is correct
- Each dependency has a valid `Move.toml`
- No typos in paths

### `Duplicate module found`

**Cause:** Two modules with the same name/address combination.

**Fix:** Ensure unique module names. Check dependencies for conflicts.

### `Linkage not found for package`

**Cause:** Package not published to the network at the specified address.

**Fix:** Verify the package exists on the active network. Check the address is correct.

### `Failed to build Move modules: Compilation error`

**Cause:** Generic compilation error. Common sub-errors:

| Sub-Error | Solution |
|-----------|----------|
| Unbound variable/module | Declare and import all references |
| Duplicate declaration | Use unique names for functions/structs |
| Invalid declaration | Specify address for modules |
| Unbound type/member | Define and import correctly |
| Edition not specified | Add `edition = "2024"` to `Move.toml` |

### `Modules must all have 0x0 as their addresses`

**Cause:** Module has an explicit non-zero address.

**Fix:** Don't wrap modules in `address ... { ... }` blocks. Use `0x0` — Sui assigns the real address on publish.

### `The signer only expects one signature`

**Cause:** Providing more signers than the function expects.

**Fix:** Match the number of signer arguments in your function signature.

### `destroy_zero`

**Cause:** Trying to destroy a resource with non-zero value.

**Fix:** Split or burn the value until zero before destroying:
```move
// For coins
let remaining = coin::into_balance(my_coin);
balance::destroy_zero(remaining);  // Only works if value is 0
```

## System Errors

### `Segmentation fault (core dumped)`

**Cause:** Low-level memory crash in toolchain.

**Fix:**
```sh
sui move clean     # Clean build artifacts
# Also try upgrading Sui CLI to latest version
```

### `Permission denied (os error 13)`

**Cause:** Insufficient file/directory permissions.

**Fix:**
```sh
chmod -R u+rw /path/to/project/files
```

### `sui move build` hangs

**Cause:** Common on Windows 11.

**Fix:** Use Windows Subsystem for Linux (WSL) instead of native Windows terminal.

### `Fetch failed error (Header Timeout)`

**Cause:** Network timeout.

**Fix:** Retry the request or increase timeout duration.

## Transaction Errors

### `Requires a connection to the network`

**Cause:** Network unreachable or misconfigured.

**Fix:**
```sh
sui client envs           # Check configured networks
sui client switch --env testnet  # Try switching networks
```

### `UnusedValueWithoutDrop`

**Cause:** A Move value without `drop` ability was left unused.

**Fix:** Every value without `drop` must be:
- Transferred to an address
- Explicitly destroyed
- Used as input for another function

```move
// BAD: leaving object unused
let obj = create_object(ctx);
// Transaction fails!

// GOOD: transfer or destroy
let obj = create_object(ctx);
transfer::public_transfer(obj, tx_context::sender(ctx));
```

### `VMVerificationOrDeserializationError`

**Cause:** Bytecode verification or deserialization failure.

| Sub-Error | Solution |
|-----------|----------|
| `ZERO_SIZED_STRUCT` | Add at least one field to struct |
| `FIELD_MISSING_TYPE_ABILITY` | Add required abilities (key, store) |
| `CONSTRAINT_NOT_SATISFIED` | Satisfy type parameter constraints |
| `WRITEREF_WITHOUT_DROP_ABILITY` | Add `drop` ability to the type |

### `Objects reserved for another transaction`

**Cause:** Object is locked by a concurrent transaction.

**Fix:** Wait for the other transaction to complete, then retry. Don't use the same object in parallel transactions.

### `Object equivocated until next epoch`

**Cause:** Conflicting transactions caused object equivocation.

**Fix:** Wait for the next epoch. Avoid signing concurrent transactions that touch the same owned objects.

### `Unexpected status code: 403`

**Cause:** RPC provider blocking the request.

**Fix:** Check authentication, rate limits, and regional restrictions with your RPC provider.

### `Transaction validator signing failed`

**Cause:** Invalid transaction inputs.

**Fix:** Ensure all objects:
- Exist on-chain
- Use current version (not stale)
- Are not referenced twice
- Don't exceed protocol limits

### `No valid gas coins found`

**Cause:** Insufficient SUI balance for gas.

**Fix:**
```sh
sui client faucet   # Get test coins (testnet/devnet)
sui client gas      # Check balance
```

## Quick Diagnostic Checklist

1. ✅ Is the correct network active? (`sui client active-env`)
2. ✅ Do you have gas coins? (`sui client gas`)
3. ✅ Is `Move.toml` configured correctly?
4. ✅ Are all addresses resolved?
5. ✅ Are all dependencies accessible?
6. ✅ Are you using the latest Sui CLI? (`sui --version`)
7. ✅ Have you cleaned build artifacts? (`sui move clean`)
