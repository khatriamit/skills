---
name: Stablecoins on Sui
description: Guide to integrating and using stablecoins on the Sui blockchain including USDC, USDT, AUSD, and USDY. Covers stablecoin addresses, integration patterns, and usage in programmable transaction blocks.
---

# Stablecoins on Sui

This skill covers integrating and using stablecoins on the Sui blockchain.

## Overview

Stablecoins are cryptocurrencies designed to maintain a stable value relative to a fiat currency. On Sui, stablecoins are implemented as `Coin<T>` objects following the standard coin interface.

## Available Stablecoins

### USDC (USD Coin)

Fully collateralized US dollar stablecoin issued by Circle. Each USDC is backed 1:1 by USD reserves.

| Property | Value |
|----------|-------|
| Type | `0x...::usdc::USDC` |
| Decimals | 6 |
| Network | Mainnet |
| Issuer | Circle |

### USDT (Tether)

Largest stablecoin by market cap, issued by Tether.

| Property | Value |
|----------|-------|
| Type | `0x...::usdt::USDT` |
| Decimals | 6 |
| Network | Mainnet |
| Issuer | Tether |

### AUSD (Agora)

USD-backed stablecoin by Agora.

### USDY (Ondo)

Yield-bearing stablecoin by Ondo Finance.

## Using Stablecoins in Move

### Accept Stablecoin Payment

```move
use sui::coin::Coin;

// Replace USDC_TYPE with actual package address
public struct USDC has drop {}

public fun accept_payment(
    payment: Coin<USDC>,
    expected_amount: u64,
    ctx: &mut TxContext,
) {
    assert!(coin::value(&payment) >= expected_amount, EInsufficientPayment);
    // Process payment...
    transfer::public_transfer(payment, @treasury);
}
```

### Swap Between Stablecoins

```move
public fun swap<CoinIn, CoinOut>(
    pool: &mut Pool<CoinIn, CoinOut>,
    coin_in: Coin<CoinIn>,
    min_out: u64,
    ctx: &mut TxContext,
): Coin<CoinOut> {
    let amount_in = coin::value(&coin_in);
    // Calculate output based on pool price
    let amount_out = calculate_output(pool, amount_in);
    assert!(amount_out >= min_out, ESlippageExceeded);
    // ... execute swap ...
}
```

## Using Stablecoins in PTBs

### Transfer USDC

```ts
import { Transaction } from '@mysten/sui/transactions';

const USDC_TYPE = '0xPACKAGE::usdc::USDC';

const tx = new Transaction();

// Split exact USDC amount from a coin
const [payment] = tx.splitCoins(
    tx.object('0xMY_USDC_COIN_ID'),
    [tx.pure.u64(1_000_000)]  // 1 USDC (6 decimals)
);

// Transfer to recipient
tx.transferObjects([payment], tx.pure.address('0xRECIPIENT'));
```

### Pay with USDC in a Move Call

```ts
const tx = new Transaction();

// Merge all USDC coins first
const usdcCoins = await client.getCoins({
    owner: myAddress,
    coinType: USDC_TYPE,
});

if (usdcCoins.data.length > 1) {
    const [primary, ...rest] = usdcCoins.data.map(c => c.coinObjectId);
    tx.mergeCoins(
        tx.object(primary),
        rest.map(id => tx.object(id))
    );
}

// Split exact payment amount
const [payment] = tx.splitCoins(
    tx.object(usdcCoins.data[0].coinObjectId),
    [tx.pure.u64(10_000_000)]  // 10 USDC
);

// Call your smart contract
tx.moveCall({
    target: '0xPACKAGE::marketplace::purchase',
    arguments: [tx.object('0xITEM_ID'), payment],
    typeArguments: [USDC_TYPE],
});
```

## Stablecoin Integration Patterns

### Multi-Currency Support

Accept multiple stablecoins by using generic type parameters:

```move
public fun pay<T>(
    payment: Coin<T>,
    amount: u64,
) {
    assert!(coin::value(&payment) >= amount, EInsufficientPayment);
    // ... process any coin type ...
}
```

### Price Denomination

When building DeFi, denominate prices in stablecoin units:

```move
public struct Listing has key {
    id: UID,
    price_usdc: u64,  // Price in USDC (6 decimals)
    item: ID,
}
```

### Decimal Handling

Most stablecoins use 6 decimals:

| Amount | Raw Value |
|--------|----------|
| $1.00 | 1_000_000 |
| $0.01 | 10_000 |
| $100.00 | 100_000_000 |
| $1,000.00 | 1_000_000_000 |

```ts
// Convert dollars to raw amount
const toRawAmount = (dollars: number, decimals = 6) =>
    Math.floor(dollars * 10 ** decimals);

// 50 USDC = 50_000_000 raw
const payment = toRawAmount(50); // 50_000_000
```

## Key Takeaways

1. Stablecoins on Sui are standard `Coin<T>` objects
2. Most use **6 decimals** (1 USDC = 1,000,000 raw units)
3. Use **generic type parameters** for multi-currency support
4. **Merge coins** before splitting to ensure sufficient balance
5. Working with stablecoins in PTBs follows the same patterns as SUI
