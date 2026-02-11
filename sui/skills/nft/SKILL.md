---
name: Sui NFTs
description: Guide to creating NFTs on Sui including asset tokenization, NFT rentals with Kiosk framework, and soulbound (non-transferable) NFTs. Covers Display standard, Transfer Policy, and advanced NFT patterns.
---

# Sui NFTs

This skill covers all NFT patterns on the Sui blockchain.

## NFT Basics on Sui

On Sui, any object with `key` and `store` abilities can function as an NFT. Unlike other chains, Sui NFTs are native objects — not entries in a registry contract.

### Creating a Basic NFT

```move
module my_nft::nft {
    use std::string::String;
    use sui::display;
    use sui::package;

    /// The NFT object
    public struct MyNFT has key, store {
        id: UID,
        name: String,
        description: String,
        image_url: String,
    }

    /// One-Time Witness for the package
    public struct MY_NFT has drop {}

    fun init(otw: MY_NFT, ctx: &mut TxContext) {
        let publisher = package::claim(otw, ctx);

        // Set up Display standard
        let mut display = display::new<MyNFT>(&publisher, ctx);
        display::add(&mut display, string::utf8(b"name"), string::utf8(b"{name}"));
        display::add(&mut display, string::utf8(b"description"), string::utf8(b"{description}"));
        display::add(&mut display, string::utf8(b"image_url"), string::utf8(b"{image_url}"));
        display::update_version(&mut display);

        transfer::public_transfer(publisher, tx_context::sender(ctx));
        transfer::public_transfer(display, tx_context::sender(ctx));
    }

    public fun mint(
        name: String,
        description: String,
        image_url: String,
        ctx: &mut TxContext,
    ): MyNFT {
        MyNFT {
            id: object::new(ctx),
            name,
            description,
            image_url,
        }
    }
}
```

## Display Standard

The Display object defines how NFTs appear in wallets, explorers, and marketplaces.

### Display Template Fields

| Field | Description | Example |
|-------|-------------|---------|
| `name` | NFT name | `"{name}"` |
| `description` | NFT description | `"{description}"` |
| `image_url` | Image URL | `"https://example.com/{image_url}"` |
| `link` | External link | `"https://myapp.com/nft/{id}"` |
| `project_url` | Project website | `"https://myproject.com"` |
| `creator` | Creator name | `"My Studio"` |

### Dynamic Display with Object Fields

```move
display::add(&mut d, string::utf8(b"name"), string::utf8(b"Sword #{id}"));
display::add(&mut d, string::utf8(b"image_url"),
    string::utf8(b"https://api.example.com/nfts/{image_url}"));
```

## Asset Tokenization

Tokenize real-world assets (RWAs) as NFTs on Sui.

### Tokenized Asset Structure

```move
public struct TokenizedAsset<phantom T> has key, store {
    id: UID,
    /// Total supply of fractions
    total_supply: u64,
    /// Current balance of fractions in this token
    balance: u64,
}

public struct AssetMetadata has key, store {
    id: UID,
    name: String,
    description: String,
    /// Total fractional supply
    total_supply: u64,
    /// Asset-specific metadata
    properties: VecMap<String, String>,
}
```

### Fractional Ownership

Split an asset into tradeable fractions:

```move
/// Split fractions from a tokenized asset
public fun split(
    asset: &mut TokenizedAsset<T>,
    amount: u64,
    ctx: &mut TxContext,
): TokenizedAsset<T> {
    assert!(asset.balance >= amount, EInsufficientBalance);
    asset.balance = asset.balance - amount;
    TokenizedAsset {
        id: object::new(ctx),
        total_supply: asset.total_supply,
        balance: amount,
    }
}

/// Merge fractions back
public fun join(
    self: &mut TokenizedAsset<T>,
    other: TokenizedAsset<T>,
) {
    let TokenizedAsset { id, total_supply: _, balance } = other;
    object::delete(id);
    self.balance = self.balance + balance;
}
```

## NFT Rental

Implement NFT rentals using the Kiosk framework and Transfer Policy.

### Rental Architecture

1. **Kiosk:** Marketplace primitive for listing and managing NFTs
2. **RentalPolicy:** Defines rental terms (duration, price)
3. **Rented state:** NFT is locked during rental period
4. **Return:** NFT automatically returns after rental expires

### Rental Flow

```
Owner → List in Kiosk → Renter pays → NFT borrowed with time lock
                                       → Rental expires → NFT returns to Kiosk
```

### Key Rental Concepts

- Use `sui::kiosk` for NFT marketplace operations
- `TransferPolicy` enforces rules on NFT transfers
- Rental duration tracked using `Clock` timestamps
- Rental fee paid upfront by the renter
- NFT cannot be transferred while rented

## Soulbound NFTs

Non-transferable NFTs bound to an address forever.

### Creating Soulbound NFTs

Remove the `store` ability to prevent transfers:

```move
/// Soulbound — only has `key`, no `store`
/// Cannot be transferred using public_transfer
public struct SoulboundBadge has key {
    id: UID,
    name: String,
    earned_at: u64,
    achievement: String,
}

public fun mint_badge(
    name: String,
    achievement: String,
    recipient: address,
    clock: &Clock,
    ctx: &mut TxContext,
) {
    let badge = SoulboundBadge {
        id: object::new(ctx),
        name,
        earned_at: clock::timestamp_ms(clock),
        achievement,
    };
    // Use transfer (not public_transfer) — only the module can transfer
    transfer::transfer(badge, recipient);
}
```

### Soulbound vs Regular NFTs

| Feature | Regular NFT | Soulbound NFT |
|---------|------------|---------------|
| Abilities | `key, store` | `key` only |
| Transferable | Yes (public_transfer) | No (only module can transfer) |
| Tradeable | Yes | No |
| Use case | Collectibles, art | Achievements, credentials |

## Kiosk Framework

The Kiosk is Sui's native marketplace primitive.

### Key Kiosk Operations

```move
use sui::kiosk::{Self, Kiosk, KioskOwnerCap};
use sui::transfer_policy::{Self, TransferPolicy};

// Create a kiosk
let (mut kiosk, kiosk_cap) = kiosk::new(ctx);

// Place an NFT in the kiosk
kiosk::place(&mut kiosk, &kiosk_cap, nft);

// List an NFT for sale
kiosk::list<MyNFT>(&mut kiosk, &kiosk_cap, nft_id, price);

// Purchase an NFT (buyer side)
let (nft, request) = kiosk::purchase<MyNFT>(&mut kiosk, nft_id, payment);

// Fulfill transfer policy
transfer_policy::confirm_request(&policy, request);
```

## Key Takeaways

1. **Any object can be an NFT** — use `key + store` abilities
2. **Display standard** defines how NFTs appear in UIs
3. **Soulbound NFTs** — omit `store` ability to prevent transfers
4. **Kiosk** is the native marketplace primitive with enforced transfer policies
5. **Asset tokenization** enables fractional ownership of real-world assets
6. **Rental** uses Kiosk + time-locked borrowing patterns
7. Always create a `Publisher` object to set up Display
