---
name: Sui Coins & Tokens
description: Complete guide to creating and managing coins and tokens on Sui, including in-game currencies, loyalty tokens, regulated currencies with deny lists, and token vesting strategies using the Closed-Loop Token standard.
---

# Sui Coins & Tokens

This skill covers all aspects of creating, managing, and distributing coins and tokens on the Sui blockchain.

## In-Game Currency (Closed-Loop Tokens)

Use the Sui Closed-Loop Token standard to create tokens usable only within your application's economy.

### Key Concepts

- In-game tokens (gems, diamonds) are minted on Sui but restricted to the game economy
- Usually non-transferable with predefined amounts for scarcity
- Uses `coin::create_currency` for token creation

### Creating In-Game Currency

```move
module examples::gem {
    use sui::coin::{Self, TreasuryCap};
    use sui::token::{Self, TokenPolicy};

    /// The GEM token type
    public struct GEM has drop {}

    // Price constants (in MIST, 1 SUI = 1_000_000_000 MIST)
    const SMALL_BUNDLE: u64 = 10_000_000_000;  // 10 SUI
    const MEDIUM_BUNDLE: u64 = 50_000_000_000;  // 50 SUI
    const LARGE_BUNDLE: u64 = 100_000_000_000;  // 100 SUI

    // GEM amounts per bundle
    const SMALL_AMOUNT: u64 = 100;
    const MEDIUM_AMOUNT: u64 = 500;
    const LARGE_AMOUNT: u64 = 1200;

    fun init(otw: GEM, ctx: &mut TxContext) {
        let (treasury_cap, coin_metadata) = coin::create_currency(
            otw, 0, b"GEM", b"GEM", b"In-game currency", option::none(), ctx,
        );
        // Set up token policy and freeze metadata
        let (mut policy, policy_cap) = token::new_policy(&treasury_cap, ctx);
        // ... configure rules ...
        transfer::public_freeze_object(coin_metadata);
        transfer::public_transfer(treasury_cap, tx_context::sender(ctx));
        transfer::public_transfer(policy_cap, tx_context::sender(ctx));
        token::share_policy(policy);
    }

    public fun buy_gems(
        self: &mut TreasuryCap<GEM>,
        payment: Coin<SUI>,
        ctx: &mut TxContext,
    ): Token<GEM> {
        let amount = coin::value(&payment);
        let gem_amount = if (amount == SMALL_BUNDLE) {
            SMALL_AMOUNT
        } else if (amount == MEDIUM_BUNDLE) {
            MEDIUM_AMOUNT
        } else if (amount == LARGE_BUNDLE) {
            LARGE_AMOUNT
        } else {
            abort 0
        };
        // ... mint and return gems ...
        token::mint(self, gem_amount, ctx)
    }
}
```

### Sword Purchase with GEMs

```move
module examples::sword {
    use examples::gem::GEM;

    public struct Sword has key, store {
        id: UID,
        strength: u64,
    }

    const SWORD_PRICE: u64 = 10;

    public fun buy_sword(
        gems: Token<GEM>,
        ctx: &mut TxContext,
    ): Sword {
        assert!(token::value(&gems) >= SWORD_PRICE, 0);
        // ... spend gems, create sword ...
        Sword { id: object::new(ctx), strength: 100 }
    }
}
```

## Loyalty Tokens

Create reward tokens to incentivize user engagement:

- Grant tokens for specific actions (purchases, referrals)
- Non-transferable between users
- Redeemable for rewards within the application
- Use `token::new_policy` to set spending rules

## Regulated Currency and Deny List

Create regulated tokens with the ability to deny specific addresses:

### Key Features

- **DenyList:** A shared object containing addresses blocked from using specific coin types
- **Deny capability:** Granted to the token creator for managing the deny list
- Only the deny cap holder can add/remove addresses
- Denied addresses cannot receive, send, or hold the regulated coin

### Creating a Regulated Coin

```move
module my_coin::regulated {
    use sui::coin;

    public struct REGULATED has drop {}

    fun init(otw: REGULATED, ctx: &mut TxContext) {
        let (treasury_cap, deny_cap, coin_metadata) =
            coin::create_regulated_currency(
                otw, 9, b"REG", b"Regulated Coin",
                b"A regulated currency", option::none(), ctx,
            );
        transfer::public_freeze_object(coin_metadata);
        transfer::public_transfer(treasury_cap, tx_context::sender(ctx));
        transfer::public_transfer(deny_cap, tx_context::sender(ctx));
    }
}
```

### Managing Deny List

```move
// Add address to deny list
public fun deny_address(
    deny_list: &mut DenyList,
    deny_cap: &mut DenyCap<REGULATED>,
    addr: address,
    ctx: &mut TxContext,
) {
    coin::deny_list_v2_add(deny_list, deny_cap, addr, ctx);
}

// Remove address from deny list
public fun undeny_address(
    deny_list: &mut DenyList,
    deny_cap: &mut DenyCap<REGULATED>,
    addr: address,
    ctx: &mut TxContext,
) {
    coin::deny_list_v2_remove(deny_list, deny_cap, addr, ctx);
}
```

## Token Vesting Strategies

Implement time-based token distribution:

### Linear Vesting

Tokens unlock gradually over a period:

```move
public struct VestingSchedule has key {
    id: UID,
    total_amount: u64,
    released_amount: u64,
    start_time: u64,
    duration: u64,     // in milliseconds
    beneficiary: address,
}

public fun release(
    schedule: &mut VestingSchedule,
    clock: &Clock,
    ctx: &mut TxContext,
): u64 {
    let elapsed = clock::timestamp_ms(clock) - schedule.start_time;
    let vested = if (elapsed >= schedule.duration) {
        schedule.total_amount
    } else {
        schedule.total_amount * elapsed / schedule.duration
    };
    let releasable = vested - schedule.released_amount;
    schedule.released_amount = schedule.released_amount + releasable;
    releasable
}
```

### Cliff Vesting

No tokens released until a cliff date, then immediate partial release:

- Set cliff period (e.g., 6 months)
- After cliff: release initial percentage
- Remaining tokens vest linearly

### Milestone-Based Vesting

Tokens released upon achieving specific milestones or conditions.

## Key Takeaways

1. Use **Closed-Loop Tokens** for application-specific currencies
2. **Regulated currencies** need `create_regulated_currency` for deny list support
3. **DenyList** is a system-level shared object — don't create your own
4. Token policies control spending rules and transfer restrictions
5. Always freeze coin metadata after creation
6. Vesting schedules should use `Clock` for reliable timestamps
