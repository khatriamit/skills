---
name: Sui Objects & Storage
description: Deep dive into Sui's object model, ownership types, dynamic fields, tables, bags, transfers, versioning, derived objects, local fee markets, and simulating references. The foundation of all Sui smart contract development.
---

# Sui Objects & Storage

This skill covers the Sui object model — the fundamental storage and ownership system that makes Sui unique.

## Object Model

Everything on Sui is an object. Unlike account-based blockchains, Sui structures storage around objects addressable by unique IDs.

### Object Components

Every object has:
- **Globally unique ID** (32 bytes)
- **Owner** (address or another object)
- **Version number** (increments on every change)
- **Metadata** (digest of last transaction that used it)

### Object Types

1. **Sui Object:** Any resource, asset, or data on-chain
2. **Sui Move Object:** Defined in Move with `key` ability and `id: UID` as first field
3. **Sui Move Package:** Immutable smart contract (set of Move bytecode modules)

### Creating an Object

```move
public struct MyObject has key, store {
    id: UID,
    value: u64,
    name: String,
}

public fun create(value: u64, name: String, ctx: &mut TxContext): MyObject {
    MyObject {
        id: object::new(ctx),
        value,
        name,
    }
}
```

### Referring to Objects

- **ID:** Stable identifier, useful for queries
- **Versioned ID:** (ID, version) pair — describes state at a point in history
- **Object Reference:** (ID, version, digest) triple — authenticated view at a point in time

## Object Ownership

Every object has an owner that dictates who can use it in transactions.

### Address-Owned Objects

Owned by a specific 32-byte address. Only that address can use the object in transactions.

```move
// Transfer to a specific address
transfer::transfer(obj, recipient);

// With public transfer (requires `store` ability)
transfer::public_transfer(obj, recipient);
```

### Shared Objects

Accessible by everyone. Processed through consensus (slower but enables multi-party interactions).

```move
// Share an object — anyone can use it
transfer::share_object(obj);

// Public share (requires `store` ability)
transfer::public_share_object(obj);
```

**Important shared object rules:**
- Cannot be transferred or frozen after sharing
- Can be wrapped/converted to dynamic fields during execution but must be re-shared or deleted
- Read-only shared objects cannot be used by value

### Immutable Objects

Cannot be mutated, transferred, or deleted. Anyone can read them.

```move
// Freeze an object — makes it immutable forever
transfer::freeze_object(obj);

// Public freeze (requires `store` ability)
transfer::public_freeze_object(obj);
```

### Wrapped Objects

A struct containing another struct. The inner object becomes inaccessible directly.

```move
public struct Wrapper has key {
    id: UID,
    inner: InnerObject,  // wrapped — not directly addressable
}
```

### Party Objects

New ownership type — versioned by consensus, accessible by a designated `Party`.

```move
transfer::party_transfer(obj, party);
transfer::public_party_transfer(obj, party);
```

## Dynamic Fields

Attach fields to objects at runtime. Unlike struct fields, dynamic fields are added/removed dynamically.

### Dynamic Fields vs Dynamic Object Fields

| Feature | Dynamic Field | Dynamic Object Field |
|---------|--------------|---------------------|
| Value type | Any type with `store` | Objects with `key + store` |
| Wrapping | Value is wrapped | Object retains its ID |
| Accessibility | Only through parent | Can still be looked up by ID |
| Function | `dynamic_field::add` | `dynamic_object_field::add` |

### Using Dynamic Fields

```move
use sui::dynamic_field as df;

public fun add_field(obj: &mut MyObject, name: String, value: u64) {
    df::add(&mut obj.id, name, value);
}

public fun read_field(obj: &MyObject, name: String): &u64 {
    df::borrow(&obj.id, name)
}

public fun update_field(obj: &mut MyObject, name: String, new_value: u64) {
    let field = df::borrow_mut(&mut obj.id, name);
    *field = new_value;
}

public fun remove_field(obj: &mut MyObject, name: String): u64 {
    df::remove(&mut obj.id, name)
}

public fun has_field(obj: &MyObject, name: String): bool {
    df::exists_(&obj.id, name)
}
```

### Using Dynamic Object Fields

```move
use sui::dynamic_object_field as dof;

public fun attach_child(parent: &mut Parent, child: Child) {
    dof::add(&mut parent.id, b"child", child);
}

public fun detach_child(parent: &mut Parent): Child {
    dof::remove(&mut parent.id, b"child")
}
```

## Tables and Bags

Higher-level collection types built on dynamic fields.

### Table

Homogeneous key-value map (all keys same type, all values same type):

```move
use sui::table::{Self, Table};

public struct Registry has key {
    id: UID,
    users: Table<address, UserInfo>,
}

public fun register(registry: &mut Registry, info: UserInfo, ctx: &TxContext) {
    table::add(&mut registry.users, tx_context::sender(ctx), info);
}

public fun lookup(registry: &Registry, addr: address): &UserInfo {
    table::borrow(&registry.users, addr)
}

public fun count(registry: &Registry): u64 {
    table::length(&registry.users)
}
```

### Bag

Heterogeneous key-value map (keys and values can be different types):

```move
use sui::bag::{Self, Bag};

public struct GameState has key {
    id: UID,
    data: Bag,
}

public fun init_game(ctx: &mut TxContext) {
    let mut data = bag::new(ctx);
    bag::add(&mut data, b"score", 0u64);
    bag::add(&mut data, b"player", @0x1);
    bag::add(&mut data, b"active", true);
    // ...
}
```

### ObjectTable and ObjectBag

Like Table/Bag but values must be objects (key + store). Objects retain their IDs.

```move
use sui::object_table::{Self, ObjectTable};
use sui::object_bag::{Self, ObjectBag};
```

### Collection Comparison

| Collection | Key Type | Value Type | Value Wrapping |
|-----------|----------|------------|---------------|
| `Table<K,V>` | Homogeneous | Homogeneous | Wrapped |
| `ObjectTable<K,V>` | Homogeneous | Objects only | Not wrapped |
| `Bag` | Heterogeneous | Heterogeneous | Wrapped |
| `ObjectBag` | Heterogeneous | Objects only | Not wrapped |

## Transfers

### Transfer Functions

```move
// For objects with only `key`
transfer::transfer(obj, recipient);       // address-owned
transfer::share_object(obj);              // shared
transfer::freeze_object(obj);             // immutable

// For objects with `key + store` (public versions)
transfer::public_transfer(obj, recipient);
transfer::public_share_object(obj);
transfer::public_freeze_object(obj);
```

### Receiving Objects

When an object is transferred to another object (not an address), use `Receiving<T>`:

```move
use sui::transfer::Receiving;

public fun accept_item(
    parent: &mut MyObject,
    item: Receiving<Item>,
): Item {
    transfer::receive(&mut parent.id, item)
}
```

## Object and Package Versioning

- Object versions increment with every mutation
- Package versions track upgrade lineage
- Use versioning for migration and backward compatibility
- Each package upgrade creates a new on-chain package object

## Derived Objects

Objects whose IDs are derived from the hash of their creation transaction and the IDs of their parent objects. Useful for deterministic ID generation.

## Object-Based Local Fee Markets

Shared objects can create congestion. Local fee markets allow:
- Higher gas bids for contested shared objects
- Priority access during high-demand periods
- Better UX for time-sensitive transactions

## Simulating References

Move doesn't have persistent references, but you can simulate them:

```move
// Use a wrapper to simulate a reference
public struct Ref<phantom T> has store {
    id: ID,  // ID of the referenced object
}

public fun create_ref<T: key>(obj: &T): Ref<T> {
    Ref { id: object::id(obj) }
}
```

## Key Takeaways

1. **Everything is an object** — Sui has no account-based storage
2. **Ownership type determines access** — address-owned, shared, immutable, or wrapped
3. **Dynamic fields** extend objects at runtime without schema changes
4. **Tables** for homogeneous data, **Bags** for heterogeneous data
5. **Shared objects** go through consensus — optimize by minimizing shared object usage
6. Object IDs are globally unique and never reused
7. Use `public_*` transfer functions for objects with `store` ability
