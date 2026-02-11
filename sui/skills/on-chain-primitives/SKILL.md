---
name: Sui On-Chain Primitives
description: Guide to using on-chain primitives on Sui — accessing time/epoch information via the Clock object and generating secure on-chain randomness for games, lotteries, and fair selection.
---

# Sui On-Chain Primitives

This skill covers essential on-chain primitives available in Sui smart contracts.

## Access On-Chain Time

The `Clock` object provides access to network-agreed time in Move smart contracts.

### The Clock Object

- **Singleton shared object** at address `0x6`
- Provides millisecond-precision timestamps
- Updated at the start of each checkpoint (not per-transaction)
- Must be passed as an **immutable reference** (`&Clock`)

### Reading Time

```move
use sui::clock::{Self, Clock};

public fun get_timestamp(clock: &Clock): u64 {
    clock::timestamp_ms(clock)
}
```

### Time-Based Logic

```move
public struct TimeLock has key {
    id: UID,
    unlock_time: u64,
    value: u64,
}

public fun create_lock(
    value: u64,
    duration_ms: u64,
    clock: &Clock,
    ctx: &mut TxContext,
) {
    let lock = TimeLock {
        id: object::new(ctx),
        unlock_time: clock::timestamp_ms(clock) + duration_ms,
        value,
    };
    transfer::share_object(lock);
}

public fun unlock(lock: &mut TimeLock, clock: &Clock): u64 {
    assert!(clock::timestamp_ms(clock) >= lock.unlock_time, ENotYetUnlocked);
    lock.value
}
```

### Epoch Information

```move
use sui::tx_context;

public fun get_epoch(ctx: &TxContext): u64 {
    tx_context::epoch(ctx)
}

public fun get_epoch_timestamp(ctx: &TxContext): u64 {
    tx_context::epoch_timestamp_ms(ctx)
}
```

### Time Constants

```move
const MS_PER_SECOND: u64 = 1_000;
const MS_PER_MINUTE: u64 = 60_000;
const MS_PER_HOUR: u64 = 3_600_000;
const MS_PER_DAY: u64 = 86_400_000;
const MS_PER_WEEK: u64 = 604_800_000;
```

### Using Clock in PTBs

```ts
const tx = new Transaction();
tx.moveCall({
    target: '0xPACKAGE::module::time_function',
    arguments: [tx.object('0x6')],  // Clock object ID is always 0x6
});
```

### Important Notes

- Clock resolution is **per-checkpoint**, not per-transaction
- Multiple transactions in the same checkpoint see the same time
- Use epoch for coarser time granularity
- Never use time for precise ordering between transactions

## On-Chain Randomness

Sui provides native, secure on-chain randomness through the `Random` object.

### The Random Object

- **Singleton shared object** at address `0x8`
- Provides cryptographically secure randomness
- Based on distributed random beacon (DRand)
- Cannot be predicted or manipulated by validators

### Generating Random Numbers

```move
use sui::random::{Self, Random, RandomGenerator};

/// Generate a random number in a range
public fun random_in_range(
    random: &Random,
    min: u64,
    max: u64,
    ctx: &mut TxContext,
): u64 {
    let mut generator = random::new_generator(random, ctx);
    let range = max - min + 1;
    min + random::generate_u64_in_range(&mut generator, 0, range - 1)
}
```

### Random Generator API

```move
// Create a generator (one per transaction)
let mut gen = random::new_generator(random, ctx);

// Generate different types
let random_u8: u8 = random::generate_u8(&mut gen);
let random_u16: u16 = random::generate_u16(&mut gen);
let random_u32: u32 = random::generate_u32(&mut gen);
let random_u64: u64 = random::generate_u64(&mut gen);
let random_u128: u128 = random::generate_u128(&mut gen);
let random_u256: u256 = random::generate_u256(&mut gen);
let random_bool: bool = random::generate_bool(&mut gen);

// Generate in range
let roll: u64 = random::generate_u64_in_range(&mut gen, 1, 6); // dice roll

// Generate random bytes
let bytes: vector<u8> = random::generate_bytes(&mut gen, 32);

// Shuffle a vector
random::shuffle(&mut gen, &mut my_vector);
```

### Coin Flip Example

```move
module games::coin_flip {
    use sui::random::{Self, Random};
    use sui::coin::{Self, Coin};
    use sui::sui::SUI;

    public struct Game has key {
        id: UID,
        stake: Coin<SUI>,
    }

    /// Flip a coin — player bets on heads (true) or tails (false)
    public fun flip(
        game: &mut Game,
        player_bet: bool,
        random: &Random,
        ctx: &mut TxContext,
    ) {
        let mut gen = random::new_generator(random, ctx);
        let result = random::generate_bool(&mut gen);

        if (result == player_bet) {
            // Player wins — transfer stake
            let payout = coin::split(&mut game.stake, coin::value(&game.stake) / 2, ctx);
            transfer::public_transfer(payout, tx_context::sender(ctx));
        }
        // else: house wins, stake stays
    }
}
```

### Fair Lottery Example

```move
public fun draw_winner(
    participants: &vector<address>,
    random: &Random,
    ctx: &mut TxContext,
): address {
    let mut gen = random::new_generator(random, ctx);
    let index = random::generate_u64_in_range(
        &mut gen, 0, (vector::length(participants) - 1)
    );
    *vector::borrow(participants, index)
}
```

### Random NFT Trait Assignment

```move
public fun assign_rarity(
    random: &Random,
    ctx: &mut TxContext,
): u8 {
    let mut gen = random::new_generator(random, ctx);
    let roll = random::generate_u64_in_range(&mut gen, 1, 100);

    if (roll <= 5) { 4 }        // 5% Legendary
    else if (roll <= 20) { 3 }  // 15% Epic
    else if (roll <= 45) { 2 }  // 25% Rare
    else { 1 }                   // 55% Common
}
```

### Using Random in PTBs

```ts
const tx = new Transaction();
tx.moveCall({
    target: '0xPACKAGE::games::flip',
    arguments: [
        tx.object('0xGAME_ID'),
        tx.pure.bool(true),    // bet on heads
        tx.object('0x8'),       // Random object is always 0x8
    ],
});
```

### Security Best Practices

1. **Always use the `Random` object** — never roll your own randomness
2. **One generator per transaction** — create at the start, use throughout
3. **Don't expose intermediate state** — generate and use in the same function
4. **Avoid predictable seeds** — the Random object handles seed management
5. Random values are generated **after** consensus — validators cannot manipulate

## Key Takeaways

1. **Clock** object is at address `0x6` — always pass as `&Clock`
2. **Random** object is at address `0x8` — provides secure randomness
3. Time resolution is per-checkpoint, not per-transaction
4. Use `random::generate_u64_in_range` for bounded random values
5. On-chain randomness is **consensus-safe** — no validator manipulation
6. Use epochs for coarse timing, Clock for precise timing
