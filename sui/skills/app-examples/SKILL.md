---
name: Sui App Examples
description: Collection of complete Sui application examples with Move smart contracts and TypeScript frontends. Includes auction, blackjack, coin flip, distributed counter, oracles, Plinko, reviews, tic-tac-toe, trustless swap, and more.
---

# Sui App Examples

This skill provides complete application examples demonstrating common Sui development patterns.

## Auction

A decentralized auction system on Sui.

### Architecture

```move
public struct Auction has key {
    id: UID,
    item: Option<Item>,
    highest_bid: u64,
    highest_bidder: address,
    end_time: u64,
    owner: address,
}

public fun create_auction(
    item: Item,
    starting_bid: u64,
    duration_ms: u64,
    clock: &Clock,
    ctx: &mut TxContext,
) {
    let auction = Auction {
        id: object::new(ctx),
        item: option::some(item),
        highest_bid: starting_bid,
        highest_bidder: @0x0,
        end_time: clock::timestamp_ms(clock) + duration_ms,
        owner: tx_context::sender(ctx),
    };
    transfer::share_object(auction);
}

public fun bid(
    auction: &mut Auction,
    payment: Coin<SUI>,
    clock: &Clock,
    ctx: &mut TxContext,
) {
    assert!(clock::timestamp_ms(clock) < auction.end_time, EAuctionEnded);
    let bid_amount = coin::value(&payment);
    assert!(bid_amount > auction.highest_bid, EBidTooLow);

    // Refund previous bidder if exists
    // ... refund logic ...

    auction.highest_bid = bid_amount;
    auction.highest_bidder = tx_context::sender(ctx);
}
```

### Key Patterns

- Use **shared objects** for the auction (multiple users interact)
- Use **Clock** for time-based auction endings
- Refund previous bidders atomically
- Transfer item to winner on finalization

## Blackjack

On-chain card game using randomness.

### Key Patterns

```move
public struct Game has key {
    id: UID,
    player: address,
    player_hand: vector<u8>,
    dealer_hand: vector<u8>,
    bet: Coin<SUI>,
    status: u8,  // 0=active, 1=player_won, 2=dealer_won, 3=push
}

public fun hit(
    game: &mut Game,
    random: &Random,
    ctx: &mut TxContext,
) {
    let mut gen = random::new_generator(random, ctx);
    let card = random::generate_u8_in_range(&mut gen, 1, 13);
    vector::push_back(&mut game.player_hand, card);

    let total = calculate_hand_value(&game.player_hand);
    if (total > 21) {
        game.status = 2; // Bust — dealer wins
    }
}
```

- Use `sui::random::Random` (object `0x8`) for card dealing
- Track game state in a shared object
- Calculate hand values accounting for Aces (1 or 11)

## Coin Flip

Simple heads/tails game with on-chain randomness.

```move
public fun flip(
    bet: Coin<SUI>,
    player_guess: bool, // true = heads, false = tails
    house: &mut House,
    random: &Random,
    ctx: &mut TxContext,
) {
    let mut gen = random::new_generator(random, ctx);
    let result = random::generate_bool(&mut gen);

    if (result == player_guess) {
        // Player wins — pay double
        let payout = coin::split(&mut house.balance, coin::value(&bet), ctx);
        coin::join(&mut payout, bet);
        transfer::public_transfer(payout, tx_context::sender(ctx));
    } else {
        // House wins — keep bet
        coin::join(&mut house.balance, bet);
    }
}
```

## Distributed Counter

Shared counter demonstrating multi-user interaction.

```move
public struct Counter has key {
    id: UID,
    value: u64,
}

public fun create(ctx: &mut TxContext) {
    transfer::share_object(Counter {
        id: object::new(ctx),
        value: 0,
    });
}

public fun increment(counter: &mut Counter) {
    counter.value = counter.value + 1;
}

public fun get_value(counter: &Counter): u64 {
    counter.value
}
```

### TypeScript Frontend

```ts
import { Transaction } from '@mysten/sui/transactions';

const tx = new Transaction();
tx.moveCall({
    target: `${PACKAGE_ID}::counter::increment`,
    arguments: [tx.object(COUNTER_ID)],
});
```

## Oracles

Bring off-chain data on-chain.

### Weather Oracle Pattern

```move
public struct WeatherOracle has key {
    id: UID,
    admin: address,
}

public struct CityWeather has key, store {
    id: UID,
    city: String,
    temp_celsius: u64,
    humidity: u64,
    updated_at: u64,
}

public fun update_weather(
    oracle: &WeatherOracle,
    weather: &mut CityWeather,
    temp: u64,
    humidity: u64,
    clock: &Clock,
    ctx: &TxContext,
) {
    assert!(tx_context::sender(ctx) == oracle.admin, ENotAdmin);
    weather.temp_celsius = temp;
    weather.humidity = humidity;
    weather.updated_at = clock::timestamp_ms(clock);
}
```

### Meta and Pricing Oracle

- Fetch asset prices from multiple sources
- Aggregate with median/mean calculations
- Store on-chain with freshness guarantees
- Use Capability pattern for authorized updaters

## Plinko

Plinko board game with provably fair randomness.

- Ball drops through pegs using `Random`
- Each peg deflection is a random left/right choice
- Final landing position determines payout multiplier
- Higher risk = higher potential payout

## Reviews and Ratings

On-chain review system with NFT-based proof of review.

```move
public struct Review has key, store {
    id: UID,
    reviewer: address,
    target: ID,        // ID of reviewed item
    rating: u8,        // 1-5 stars
    content: String,
    timestamp: u64,
}

public struct ReviewAggregate has key {
    id: UID,
    target: ID,
    total_reviews: u64,
    total_rating: u64,
}
```

## Tic-Tac-Toe

Classic game demonstrating turn-based logic.

### Multi-Player Architecture

```move
public struct Game has key {
    id: UID,
    board: vector<vector<u8>>,  // 3x3 board (0=empty, 1=X, 2=O)
    current_turn: u8,           // 1 or 2
    player_x: address,
    player_o: address,
    status: u8,                  // 0=active, 1=x_wins, 2=o_wins, 3=draw
}

public fun make_move(
    game: &mut Game,
    row: u64,
    col: u64,
    ctx: &TxContext,
) {
    let sender = tx_context::sender(ctx);
    // Validate it's sender's turn
    // Place piece, check win condition
}
```

## Trustless Swap

Atomic swap between two parties without intermediaries.

```move
public struct Escrow<phantom T: key + store> has key {
    id: UID,
    sender: address,
    recipient: address,
    item: T,
    // Expected item in return
    expected_type: String,
}

public fun create_swap<T: key + store>(
    item: T,
    recipient: address,
    ctx: &mut TxContext,
) {
    let escrow = Escrow {
        id: object::new(ctx),
        sender: tx_context::sender(ctx),
        recipient,
        item,
        expected_type: /* ... */,
    };
    transfer::share_object(escrow);
}
```

## Prevent Bots (reCAPTCHA)

Integrate reCAPTCHA verification before on-chain actions:
- Frontend captures reCAPTCHA token
- Backend verifies token with Google
- Backend signs a transaction or provides proof
- Smart contract verifies the proof

## Client App with TypeScript SDK

Full-stack pattern for Sui dApps:

```ts
// 1. Initialize client
const client = new SuiClient({ url: getFullnodeUrl('testnet') });

// 2. Build transaction
const tx = new Transaction();
tx.moveCall({ target: '...' });

// 3. Sign and execute
const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
});

// 4. Wait for confirmation
await client.waitForTransaction({ digest: result.digest });
```

## Key Takeaways

1. **Shared objects** for multi-player games (auction, tic-tac-toe)
2. **`Random` object** for provably fair games (coin flip, blackjack, plinko)
3. **Clock** for time-dependent logic (auctions, oracle freshness)
4. **Capability pattern** for admin-only operations (oracles)
5. **Escrow pattern** for trustless swaps
6. Always **validate turns and permissions** in multiplayer games
