---
name: Move Language & Sui Framework - Complete Reference
description: Comprehensive reference for Move programming on Sui, covering language fundamentals, object model, storage, advanced patterns, macros, testing, and best practices. Based on The Move Book (https://move-book.com/).
---

# Move Language & Sui Framework — Complete Reference

> Source: [The Move Book](https://move-book.com/) and [Move Reference](https://move-book.com/reference)

---

## 1. Setup & First Steps

> Source: [Install Sui — The Move Book](https://move-book.com/before-we-begin/install-sui)

Move is a compiled language, so you need to install a compiler to be able to write and run Move programs. The compiler is included in the Sui binary, which can be installed using one of the methods below.

### Install via suiup (Recommended)

The best way to install Sui is by using [suiup](https://github.com/MystenLabs/suiup). It provides a simple way to install binaries and to manage different versions for different environments (e.g. testnet and mainnet).

```bash
# Install suiup first — see https://github.com/MystenLabs/suiup
# Then install Sui:
suiup install sui
```

### Download Binary

Download the latest Sui binary from the [releases page](https://github.com/MystenLabs/sui/releases). Available for macOS, Linux, and Windows. For education and development, use the **mainnet** version.

### Install Using Homebrew (macOS)

```bash
brew install sui
```

### Install Using Chocolatey (Windows)

```bash
choco install sui
```

### Build Using Cargo (macOS, Linux)

Requires [Rust](https://rustup.rs/).

```bash
cargo install --git https://github.com/MystenLabs/sui.git sui --branch mainnet
```

Change the branch target to `testnet` or `devnet` if targeting one of those. Make sure your system has the latest Rust version:

```bash
rustup update stable
```

### Troubleshooting

For troubleshooting the installation process, refer to the [Install Sui Guide](https://docs.sui.io/guides/developer/getting-started/sui-install).

### IDE Support

- **VSCode**: Install the [Move extension](https://marketplace.visualstudio.com/items?itemName=mysten.move) by Mysten Labs
- **IntelliJ-based IDEs**: Install the [Sui Move Plugin](https://plugins.jetbrains.com/plugin/20030-sui-move-language)

### Create a Package

```bash
sui move new my_package
```

```
my_package/
├── Move.toml        # Package manifest
├── sources/         # Published on-chain
│   └── my_module.move
└── tests/           # NOT published
    └── my_module_tests.move
```

### Move.toml (Package Manifest)

The `Move.toml` file describes the package and its dependencies.

```toml
[package]
name = "my_package"
version = "0.0.0"
edition = "2024"            # Move 2024 edition

[dependencies]
Sui = { git = "https://github.com/MystenLabs/sui.git", subdir = "crates/sui-framework/packages/sui-framework", rev = "framework/testnet" }

# Local dependency example:
# MyPackage = { local = "../my-package" }

# Override dependency version conflicts:
# Example = { override = true, git = "...", subdir = "...", rev = "..." }

[addresses]
my_package = "0x0"

# [dev-dependencies] — test/dev mode overrides
# [dev-addresses] — override addresses in test/dev mode only
```

> Sui CLI v1.45+ auto-adds system packages (`std`, `sui`, `system`, `bridge`, `deepbook`) if none explicitly listed.

**Package fields**:
- `name` — package name when imported as dependency
- `version` — for release management
- `edition` — Move edition; currently `2024`

### Build, Test, Publish

```bash
sui move build
sui move test
sui client publish
```

### Account & Faucet

```bash
sui client new-address ed25519
sui client active-address
sui client switch --env testnet
sui client faucet
```

---

## 2. Modules

> Source: [Modules](https://move-book.com/move-basics/module)

A module is the basic unit of code organization in Move. One module per file, file name matches module name.

```move
/// My module's documentation
module my_package::my_module;

use std::string::String;

const MAX: u64 = 100;
const ENotFound: u64 = 0;

public struct MyStruct has key, store { id: UID, name: String }

public fun new(name: String, ctx: &mut TxContext): MyStruct {
    MyStruct { id: object::new(ctx), name }
}
```

**Module structure order:**
1. Module declaration → 2. Imports (`use`) → 3. Error constants → 4. Constants → 5. Structs/Enums → 6. `init` → 7. Public functions → 8. Private functions

**Comments:**

```move
// Line comment

/* Block comment */

/// Documentation comment (used by tooling)
```

---

## 3. Primitive Types

| Type | Description | Abilities |
|------|-------------|-----------|
| `bool` | `true` / `false` | copy, drop, store |
| `u8` – `u256` | Unsigned integers (8/16/32/64/128/256-bit) | copy, drop, store |
| `address` | 32-byte identifier | copy, drop, store |
| `vector<T>` | Dynamic array | conditional on T |
| `&T`, `&mut T` | References (immutable / mutable) | copy, drop |

### Integer Literals & Operations

```move
let x = 42u64;
let y = 0xCAFE_u128;
let z = 1_000_000u256;
```

| Op | Description | Aborts on |
|----|-------------|-----------|
| `+` `-` `*` | Arithmetic | Overflow/underflow |
| `/` `%` | Division/modulo | Division by zero |
| `&` `\|` `^` | Bitwise | Never |
| `<<` `>>` | Shifts (RHS must be `u8`) | Shift ≥ bit width |
| `<` `>` `<=` `>=` | Comparison | Never |
| `as` | Cast: `(x as u128)` | Value out of range |

### Address Type

```move
// Addresses are 32-byte values used to identify packages, accounts, and objects
let addr: address = @0x1;
let named: address = @std;        // named address from Move.toml
let my_addr = @my_package;        // package named address
```

### Vector

```move
let v = vector[1, 2, 3];
v.push_back(4);
v.pop_back();
v.length();
v.is_empty();
let ref = &v[0];           // index syntax
v.remove(0);
v.contains(&val);
v.destroy_empty();          // aborts if non-empty
```

**Stdlib macros (Move 2024):**

```move
v.do!(|item| { /* consume */ });
v.do_ref!(|item| { /* borrow */ });
v.do_mut!(|item| { /* mut borrow */ });
let doubled = v.map!(|x| x * 2);
let filtered = v.filter!(|x| *x > 5);
let sum = v.fold!(0, |acc, x| acc + x);
let any = v.any!(|x| *x > 10);
let all = v.all!(|x| *x > 0);
let v = vector::tabulate!(10, |i| i * 2);
```

### References

```move
let ref: &u64 = &x;              // immutable borrow
let ref_mut: &mut u64 = &mut x;  // mutable borrow
let val = *ref;                   // dereference (requires copy)
*ref_mut = 20;                    // write (requires drop)
```

- No `&&` (references to references)
- Read requires `copy`, write requires `drop`
- `&mut T` is subtype of `&T` (auto-freezes)
- References cannot be stored

### Strings & Option

```move
use std::string::String;
let s: String = b"Hello".to_string();

use std::option::{Self, Option};
let some: Option<u64> = option::some(42);
let none: Option<u64> = option::none();
let val = some.extract();
```

---

## 4. Expressions & Scope

> Source: [Expressions](https://move-book.com/move-basics/expression)

Move is expression-based. Almost everything can return a value.

```move
// Block expression — last expression in block is its value
let result = {
    let x = 10;
    let y = 20;
    x + y  // no semicolon = return value
};

// Empty expression (with semicolon) returns unit ()
let unit_val = { 1 + 2; };  // unit, not 3
```

### Ownership & Scope

```move
fun example() {
    let x = MyStruct { value: 42 };
    let y = x;          // x is MOVED to y, x is no longer valid
    // let z = x;       // ERROR — x has been moved

    let a = 10u64;      // u64 has `copy`
    let b = a;          // a is COPIED
    let c = a;          // still valid, a has copy

    // Values without `drop` MUST be explicitly consumed
    let s = MyStruct { id: object::new(ctx), value: 0 };
    transfer::transfer(s, ctx.sender());  // consumed here
}
```

---

## 5. Structs

> Source: [Structs](https://move-book.com/move-basics/struct)

```move
// Named fields
public struct Record has key, store {
    id: UID,
    title: String,
    year: u16,
}

// Positional fields (Move 2024)
public struct Pair(u64, u64) has copy, drop;

// Empty / marker
public struct Marker has drop {}
```

- Fields are **private** — only accessible in defining module
- Creating/destroying structs restricted to defining module
- **No recursive structs**

```move
// Create
let r = Record { id: object::new(ctx), title: b"Hi".to_string(), year: 2024 };

// Destructure
let Record { id, title, year } = r;
let Record { id, title: _, year: _ } = r;  // ignore fields

// Field access & mutation (in defining module only)
let t = r.title;
r.year = 2025;
```

---

## 6. Enums (Move 2024)

> Source: [Enums and Match](https://move-book.com/move-basics/enum-and-match)

```move
public enum Shape has copy, drop {
    Circle(u64),
    Rectangle(u64, u64),
    Point,
}
```

- 1–100 variants, `PascalCase` names
- **Cannot** have `key` ability

```move
let s = Shape::Circle(10);

fun area(shape: &Shape): u64 {
    match (shape) {
        Shape::Circle(r) => 314 * r * r / 100,
        Shape::Rectangle(w, h) => w * h,
        Shape::Point => 0,
    }
}
```

---

## 7. Abilities

> Source: [Abilities](https://move-book.com/move-basics/abilities-introduction)

| Ability | Allows | Inner Requirement |
|---------|--------|-------------------|
| `copy` | Value duplication | All fields: `copy` |
| `drop` | Value discarding | All fields: `drop` |
| `store` | Storage inside `key` objects | All fields: `store` |
| `key` | Top-level storage object | All fields: `store` (asymmetric!) |

```move
public struct Flexible has copy, drop, store { value: u64 }
public struct Object has key, store { id: UID, data: u64 }
```

### Conditional Abilities on Generics

```move
public struct Cup<T> has copy, drop, store, key { item: T }
// Cup<T> has copy only if T has copy, etc.
// Cup<T> has key only if T has store
```

### No Abilities = Hot Potato

A struct with no abilities must be explicitly consumed — cannot be dropped, copied, or stored. Use cases: flash loans, forced function chaining.

---

## 8. Functions

> Source: [Functions](https://move-book.com/move-basics/function), [Visibility](https://move-book.com/move-basics/visibility)

```move
fun private_func() {}
public fun public_func() {}
public(package) fun package_func() {}
entry fun tx_entry(ctx: &mut TxContext) {}
```

| Modifier | Callable From |
|----------|---------------|
| `fun` | Same module only |
| `public fun` | Any module + transactions |
| `public(package) fun` | Same package only |
| `entry fun` | Transactions only |

```move
// Multiple returns
fun swap(a: u64, b: u64): (u64, u64) { (b, a) }
let (x, y) = swap(1, 2);

// Method syntax (first param is self)
public fun name(self: &Artist): &String { &self.name }
// Usage: artist.name()
```

### Struct Methods

```move
// Method aliases — make any function callable with dot syntax
use fun my_func as MyType.method;
public use fun my_func as MyType.method;  // visible externally
```

---

## 9. Generics

> Source: [Generics](https://move-book.com/move-basics/generics)

```move
public struct Container<T> has drop { value: T }
public fun new<T>(value: T): Container<T> { Container { value } }

// Type inference
let c = new(10u64);      // T inferred
let c = new<u64>(10);    // T explicit

// Constraints
public fun transfer<T: key + store>(obj: T, to: address) { /* ... */ }
```

### Phantom Type Parameters

```move
public struct Coin<phantom Currency> has store { value: u64 }
// Currency not in fields → phantom
// Coin<USD> and Coin<EUR> are incompatible types
```

---

## 10. Control Flow

> Source: [Control Flow](https://move-book.com/move-basics/control-flow)

```move
// if-else (expression)
let x = if (cond) 10 else 20;

// while
while (i < n) { i = i + 1; };

// loop + break (can return value)
let result = loop { if (done) break 42; };

// Labeled control flow
'outer: loop {
    'inner: loop {
        if (cond) break 'outer;
    };
};
```

### Pattern Matching

```move
match (expr) {
    Pattern1 => result1,
    Pattern2 if (guard) => result2,
    _ => default,
}
```

Supports: literals, enum variants, struct destructuring, OR patterns (`a | b`), guards, wildcard `_`. Must be **exhaustive**.

---

## 11. Macros & Lambdas (Move 2024)

> Source: [The Move Book](https://move-book.com/)

```move
macro fun map<$T, $U>($v: vector<$T>, $f: |$T| -> $U): vector<$U> {
    let mut v = $v;
    v.reverse();
    let mut result = vector[];
    while (!v.is_empty()) {
        result.push_back($f(v.pop_back()));
    };
    result
}

// Usage
let doubled = map!(v, |x| x * 2);
let doubled = v.map!(|x| x * 2);  // method syntax
```

- All params prefixed with `$` (lazy substitution)
- Lambda types: `|T1, T2| -> R`
- Called with `!` suffix
- Cannot store lambdas, only pass to macros

---

## 12. Constants & Errors

> Source: [Constants](https://move-book.com/move-basics/constants), [Aborting](https://move-book.com/move-basics/assert-and-abort)

```move
const MAX_SIZE: u64 = 100;          // SCREAMING_SNAKE_CASE
const ENotAuthorized: u64 = 0;      // Error: EPascalCase

assert!(condition, ENotAuthorized);
abort ENotAuthorized;
```

- Module-scoped only (no `public` constants)
- Limited to primitives and `vector<T>` of primitives

### Better Error Handling

```move
// Rule 1: Check before aborting
assert!(module_b::has_field(1), ENoField);
let field = module_b::get_field(1);

// Rule 2: Use different codes per scenario
const ENoFieldA: u64 = 0;
const ENoFieldB: u64 = 1;
const ENoFieldC: u64 = 2;

// Rule 3: Provide bool-returning check functions for callers
public fun has_item(name: String): bool { /* ... */ }
```

---

## 13. Imports

> Source: [Importing Modules](https://move-book.com/move-basics/importing-modules)

```move
use std::string::String;
use std::option::{Self, Option, some, none};

// Nested (Move 2024)
use std::{
    vector,
    option::{Self, Option},
};

// Method alias
use fun my_func as MyType.method;
public use fun my_func as MyType.method;  // visible externally
```

---

## 14. Type Reflection

> Source: [Type Reflection](https://move-book.com/move-basics/type-reflection)

Type reflection lets you inspect the type of a value at runtime, useful for storing type information or checking package origin.

```move
use std::type_name::{Self, TypeName};

let type_name: TypeName = type_name::with_defining_ids<T>();
let original: TypeName = type_name::with_original_ids<T>();

// Get string representation
let str: &String = type_name.as_string();
let module_name: String = type_name.module_string();
let address_str: String = type_name.address_string();

// Package ID shortcuts
let defining_pkg: address = type_name::defining_id<T>();
let original_pkg: address = type_name::original_id<T>();
```

**Defining vs Original IDs:**
- `original_id` — the ID when the package was first published
- `defining_id` — the ID of the package version that introduced the type (matters for upgraded packages)

---

## 15. Concepts: Transactions

> Source: [Transaction](https://move-book.com/concepts/what-is-a-transaction)

Every transaction explicitly specifies the objects it operates on. Structure:

- **Sender** — account that signs
- **Commands** — operations to execute (list/chain)
- **Inputs** — arguments: `pure` (numbers, strings, addresses) or `object` (on-chain objects)
- **Gas object** — Coin object for gas payment
- **Gas price & budget**

**Pure argument types**: `bool`, `u8`–`u256`, `address`, `String`, `ascii::String`, `vector<T>`, `Option<T>`, `ID`

**Object arguments**: shared objects, frozen objects, or objects owned by sender.

---

## 16. Object Model (Sui)

> Source: [Object Model](https://move-book.com/object/object-model), [Ownership](https://move-book.com/object/ownership)

Every Sui object has: **Type, Unique ID, Owner, Data, Version, Digest**.

### Ownership Types

| Type | Consensus? | Speed | Use Case |
|------|-----------|-------|----------|
| **Single Owner** | No (fast path) | Fastest | Personal assets |
| **Shared** | Yes | Slower | Multi-user (marketplaces, escrows) |
| **Immutable** | No (fast path) | Fast | Constants, reference data |
| **Object Owner** | Depends | Varies | Hierarchies (inventory items) |

### Defining Objects

```move
public struct MyObject has key {
    id: UID,       // REQUIRED first field
    value: u64,
}

public struct Transferable has key, store {
    id: UID,       // key + store = freely transferable
    data: String,
}
```

- Objects with `key` only: only the defining module can transfer/share/freeze
- Objects with `key + store`: anyone can use `public_*` functions

---

## 17. Storage Functions

> Source: [Storage Functions](https://move-book.com/storage/storage-functions)

### Internal Constraint

Functions without the `public_` prefix (e.g., `transfer::transfer`) can only be called within the module that defines the type. Functions with the `public_` prefix require `store` ability.

```move
// Single-owner transfer
transfer::transfer(obj, recipient);            // key only (internal)
transfer::public_transfer(obj, recipient);     // key + store (anyone)

// Freeze (immutable)
transfer::freeze_object(obj);                  // internal
transfer::public_freeze_object(obj);           // anyone

// Share
transfer::share_object(obj);                   // internal
transfer::public_share_object(obj);            // anyone
```

| Has `store`? | Can use `public_*` variants? |
|-------------|------------------------------|
| Yes (`key + store`) | ✅ Anyone can transfer/share/freeze |
| No (`key` only) | ❌ Only defining module |

### UID & ID

```move
let uid = object::new(ctx);           // create UID
let id: ID = object::uid_to_inner(&uid);
let addr = object::id_to_address(&id);
uid.delete();                          // required when destroying objects
```

### Receiving Objects (Transfer-to-Object)

Objects can be sent to other objects. The parent object's module can then receive them:

```move
use sui::transfer::Receiving;

// Receive T from parent — requires parent's UID
public fun receive<T: key>(parent: &mut UID, to_receive: Receiving<T>): T;

// For key+store types:
public fun public_receive<T: key + store>(parent: &mut UID, to_receive: Receiving<T>): T;
```

Use cases: inbox patterns, hierarchical object management.

---

## 18. Transaction Context

> Source: [Transaction Context](https://move-book.com/programmability/transaction-context)

```move
public fun my_func(ctx: &mut TxContext) {
    let sender = ctx.sender();
    let uid = object::new(ctx);
    let epoch = ctx.epoch();
    let ts = ctx.epoch_timestamp_ms();
}
```

---

## 19. Module Initializer

> Source: [Module Initializer](https://move-book.com/programmability/module-initializer)

```move
fun init(ctx: &mut TxContext) {
    transfer::transfer(AdminCap { id: object::new(ctx) }, ctx.sender());
}
```

- Runs **once** on publish
- Must be private, named `init`
- Last param: `&mut TxContext`
- Optional first param: One-Time Witness

---

## 20. Epoch & Time

> Source: [Epoch and Time](https://move-book.com/programmability/epoch-and-time)

```move
public fun check_time(ctx: &TxContext) {
    let epoch = ctx.epoch();                    // current epoch number
    let ts_ms = ctx.epoch_timestamp_ms();       // epoch start time in ms
}

// For precise timestamps, use sui::clock::Clock (shared object)
use sui::clock::Clock;

public fun get_time(clock: &Clock): u64 {
    clock.timestamp_ms()  // current network timestamp in ms
}
```

---

## 21. Patterns

### Capability Pattern

> Source: [Pattern: Capability](https://move-book.com/programmability/capability)

```move
public struct AdminCap has key, store { id: UID }

fun init(ctx: &mut TxContext) {
    transfer::transfer(AdminCap { id: object::new(ctx) }, ctx.sender());
}

public fun admin_action(_: &AdminCap, /* ... */) { /* ... */ }
```

### Witness Pattern

> Source: [Pattern: Witness](https://move-book.com/programmability/witness-pattern)

```move
public struct Instance<T> { t: T }
public fun new<T>(witness: T): Instance<T> { Instance { t: witness } }

// In another module:
public struct W {}
public fun create(): Instance<W> { new(W {}) }
```

### One-Time Witness (OTW)

> Source: [One-Time Witness](https://move-book.com/programmability/one-time-witness)

```move
public struct MY_MODULE has drop {}

fun init(witness: MY_MODULE, ctx: &mut TxContext) {
    let publisher = package::claim(witness, ctx);
    transfer::public_transfer(publisher, ctx.sender());
}
```

Must: be named after module (UPPERCASE), only `drop`, no fields, first param of `init`.

### Hot Potato Pattern

> Source: [Pattern: Hot Potato](https://move-book.com/programmability/hot-potato-pattern)

```move
public struct Request {}  // NO abilities

public fun new_request(): Request { Request {} }
public fun confirm(r: Request) { let Request {} = r; }
```

Use cases: borrowing guarantees, flash loans, forced function chaining.

### Wrapper Type Pattern

> Source: [Pattern: Wrapper Type](https://move-book.com/programmability/wrapper-type-pattern)

Wrap an existing type to restrict or extend its behavior:

```move
public struct Stack<T>(vector<T>) has copy, store, drop;

public fun new<T>(value: vector<T>): Stack<T> { Stack(value) }
public fun push_back<T>(v: &mut Stack<T>, el: T) { v.0.push_back(el); }
public fun pop_back<T>(v: &mut Stack<T>): Option<T> {
    if (v.0.length() == 0) option::none()
    else option::some(v.0.pop_back())
}

// Accessor pattern for wrapped type
public fun inner<T>(v: &Stack<T>): &vector<T> { &v.0 }
public fun into_inner<T>(v: Stack<T>): vector<T> { let Stack(inner) = v; inner }
```

---

## 22. Dynamic Fields

> Source: [Dynamic Fields](https://move-book.com/programmability/dynamic-fields), [Dynamic Object Fields](https://move-book.com/programmability/dynamic-object-fields)

```move
use sui::dynamic_field as df;

df::add(&mut obj.id, b"key", value);
let val: &T = df::borrow(&obj.id, b"key");
let val: &mut T = df::borrow_mut(&mut obj.id, b"key");
let val: T = df::remove(&mut obj.id, b"key");
let exists: bool = df::exists_(&obj.id, b"key");
```

**Dynamic Object Fields** (preserves object ID — object remains accessible by its ID):

```move
use sui::dynamic_object_field as dof;
dof::add(&mut obj.id, b"child", child_obj);
```

### Collections

> Source: [Collections](https://move-book.com/programmability/collections), [Dynamic Collections](https://move-book.com/programmability/dynamic-collections)

**VecSet** — set of unique items (vector-backed):

```move
use sui::vec_set::{Self, VecSet};

let mut set = vec_set::singleton(1u8);
set.insert(2);
set.contains(&1);  // true
set.length();
set.remove(&2);
// Fails on duplicate insert
```

**VecMap** — ordered key-value map (vector-backed):

```move
use sui::vec_map::{Self, VecMap};

let mut map = vec_map::empty();
map.insert(2, b"two".to_string());
map.contains(&2);  // true
map.remove(&2);
```

> **Limitation**: VecSet and VecMap are O(n) for lookups and limited to ~1000 entries. For larger datasets, use dynamic fields.

**Table** (homogeneous key-value, dynamic-field-backed):

```move
let mut t = table::new<address, u64>(ctx);
t.add(addr, 100);
let val = t[addr];
```

**Bag** (heterogeneous, dynamic-field-backed):

```move
let mut b = bag::new(ctx);
b.add(b"score", 100u64);
b.add(b"name", b"Alice".to_string());
```

---

## 23. Events

> Source: [Events](https://move-book.com/programmability/events)

```move
use sui::event;

public struct ItemPurchased has copy, drop {
    item: ID,
    price: u64,
}

event::emit(ItemPurchased { item: object::id(&obj), price: 100 });
```

- Must have `copy` + `drop`, must be module-internal
- Metadata auto-includes sender and timestamp

---

## 24. Object Display

> Source: [Object Display](https://move-book.com/programmability/display)

```move
use sui::display;

fun init(otw: MY_MODULE, ctx: &mut TxContext) {
    let publisher = package::claim(otw, ctx);
    let mut d = display::new<MyNFT>(&publisher, ctx);
    d.set(b"name".to_string(), b"{name}".to_string());
    d.set(b"image_url".to_string(), b"{image_url}".to_string());
    d.update_version();
    transfer::public_transfer(d, ctx.sender());
    transfer::public_transfer(publisher, ctx.sender());
}
```

---

## 25. Publisher Authority

> Source: [Publisher Authority](https://move-book.com/programmability/publisher)

The `Publisher` object proves that the holder published the given package. Created via OTW in `init`:

```move
use sui::package;

fun init(otw: MY_MODULE, ctx: &mut TxContext) {
    let publisher = package::claim(otw, ctx);
    // Publisher can be used to authorize Display, TransferPolicy, etc.
    transfer::public_transfer(publisher, ctx.sender());
}

// Check package ownership
public fun from_package<T>(publisher: &Publisher): bool;
public fun from_module<T>(publisher: &Publisher): bool;
```

---

## 26. BCS (Binary Canonical Serialization)

> Source: [BCS](https://move-book.com/programmability/bcs)

BCS is the standard binary format for serializing Move values. Not self-describing — you must know the type layout.

```move
use sui::bcs;

// Encoding
let bytes = bcs::to_bytes(&42u64);         // vector<u8>
let bool_bytes = bcs::to_bytes(&true);     // 0x01
let addr_bytes = bcs::to_bytes(&@sui);     // 32 bytes

// Decoding — requires wrapper
let mut prepared = bcs::new(bytes);
let value: u64 = prepared.peel_u64();
let addr: address = prepared.peel_address();
let vec: vector<u64> = prepared.peel_vec_u64();
let opt: Option<u64> = prepared.peel_option_u64();
```

Integers are little-endian. Sequences prefixed with ULEB128 length. Structs serialized field-by-field in order.

---

## 27. Index Syntax

```move
#[syntax(index)]
public fun borrow<T>(m: &Matrix<T>, i: u64, j: u64): &T { /* ... */ }

#[syntax(index)]
public fun borrow_mut<T>(m: &mut Matrix<T>, i: u64, j: u64): &mut T { /* ... */ }

// Usage: m[0, 1], &m[0, 1], &mut m[0, 1]
```

---

## 28. Testing

> Source: [Testing](https://move-book.com/move-basics/testing), [Testing Basics](https://move-book.com/testing/testing-basics), [Test Scenario](https://move-book.com/testing/test-scenario)

### Unit Tests

```move
#[test]
fun test_something() {
    assert!(1 + 1 == 2);
}

#[test, expected_failure(abort_code = ENotFound)]
fun test_not_found() { abort ENotFound }

#[test, expected_failure(arithmetic_error, location = my_module)]
fun test_overflow() { let _ = 255u8 + 1; }

#[test_only]
module my_package::test_helpers;

#[test_only]
fun setup_test(): MyStruct { /* ... */ }
```

### Test Commands

```bash
sui move test              # run all
sui move test filter_name  # filter by name
sui move test -v           # verbose
sui move test -s           # statistics
sui move test --coverage   # coverage report
```

### Test Scenario (Integration Tests)

For testing functions that interact with Sui storage:

```move
use sui::test_scenario;

#[test]
fun test_integration() {
    let admin = @0xAD;
    let user = @0xB0B;

    // Start scenario as admin
    let mut scenario = test_scenario::begin(admin);
    {
        // Call init or setup functions
        init(scenario.ctx());
    };

    // Next transaction as user
    scenario.next_tx(user);
    {
        let cap = scenario.take_from_sender<AdminCap>();
        // ... use cap ...
        scenario.return_to_sender(cap);
    };

    // Take shared objects
    scenario.next_tx(admin);
    {
        let mut shared = scenario.take_shared<SharedState>();
        // ... modify shared ...
        test_scenario::return_shared(shared);
    };

    scenario.end();
}
```

### Test Utilities

```move
use sui::test_utils;

// Create a UID for testing (no TxContext needed)
let uid = test_utils::create_one_time_witness<MY_MODULE>();

// Assert equality with helpful error output
use std::unit_test::assert_eq;
assert_eq!(actual, expected);
```

---

## 29. Upgradability

> Source: [Upgradability Practices](https://move-book.com/guides/upgradeability-practices)

### Version Pattern

```move
const EVersionMismatch: u64 = 0;
const VERSION: u8 = 1;

public struct SharedState has key {
    id: UID, version: u8,
}

public fun mutate(state: &mut SharedState) {
    assert!(state.version == VERSION, EVersionMismatch);
}

public fun migrate(state: &mut SharedState, _: &AdminCap) {
    state.version = VERSION;
}
```

### Anchor Pattern (Dynamic Config)

```move
public struct Config has key { id: UID, version: u16 }
public struct ConfigV1 has store { data: Bag, metadata: VecMap<String, String> }
// Config object stays same, ConfigV1 stored as dynamic field
// On upgrade: remove ConfigV1, add ConfigV2
```

### Upgrade Rules

- ✅ Add new functions, structs, change implementations
- ❌ Cannot remove/change public function signatures, struct fields, or abilities

---

## 30. CLI Transactions (PTB)

> Source: [Hello, Sui!](https://move-book.com/your-first-move/hello-sui)

```bash
PACKAGE=0x...
LIST=0x...

# Create and transfer
sui client ptb \
    --move-call $PACKAGE::todo_list::new \
    --assign list \
    --transfer-objects "[list]" @$(sui client active-address)

# Call with args
sui client ptb \
    --move-call $PACKAGE::todo_list::add @$LIST "'Buy groceries'"
```

### Chaining Commands

```bash
# Multiple commands in one PTB
sui client ptb \
    --move-call $PACKAGE::module::create \
    --assign obj \
    --move-call $PACKAGE::module::modify obj "'new value'" \
    --transfer-objects "[obj]" @$(sui client active-address)
```

### Passing Objects

- Owned objects: `@0x<OBJECT_ID>`
- Shared objects: automatically resolved
- Results from previous commands: use `--assign` and variable names

---

## 31. Naming Conventions

| Item | Convention | Example |
|------|-----------|---------||
| Modules | `snake_case` | `my_module` |
| Structs/Enums | `PascalCase` | `MyStruct` |
| Functions | `snake_case` | `do_something` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_VALUE` |
| Errors | `EPascalCase` | `ENotFound` |
| Type params | Single uppercase | `T`, `K`, `V` |
| Capabilities | `PascalCase` + `Cap` | `AdminCap` |

### Code Organization Order

1. Module declaration → 2. Imports → 3. Error constants → 4. Constants → 5. Structs/Enums → 6. `init` → 7. Public functions → 8. Private functions

---

## 32. Key Limits

> Source: [Building Against Limits](https://move-book.com/guides/building-against-limits)

| Limit | Value |
|-------|-------|
| Max transaction size | ~128 KB |
| Max object size | ~256 KB |
| Max single pure argument | ~16 KB |
| Max objects created per tx | ~2048 |
| Max dynamic fields created per tx | ~1000 |
| Max dynamic fields accessed per tx | ~1000 |
| Max function params | 128 |
| Max type params | 18 |
| Max module bytecode | ~64 KB |
| Max enum variants | 100 |

> To bypass the 16KB pure argument limit, vectors can be joined dynamically using `vector::append()`.

---

## 33. Standard Library Overview

> Source: [Standard Library](https://move-book.com/move-basics/standard-library)

The Move Standard Library (`std`) provides essential types and functions:

| Module | Provides |
|--------|----------|
| `std::string` | UTF-8 `String` type |
| `std::ascii` | ASCII `String` type |
| `std::option` | `Option<T>` (Some/None) |
| `std::vector` | Vector operations and macros |
| `std::type_name` | Runtime type reflection |
| `std::debug` | `print` and `print_stack_trace` (test only) |
| `std::unit_test` | `assert_eq!` for tests |

The Sui Framework (`sui`) extends this with blockchain-specific modules:

| Module | Provides |
|--------|----------|
| `sui::object` | `UID`, object creation |
| `sui::transfer` | Transfer, share, freeze objects |
| `sui::tx_context` | `TxContext` for transactions |
| `sui::event` | Event emission |
| `sui::clock` | On-chain timestamps |
| `sui::coin` | Fungible token standard |
| `sui::token` | Closed-loop token standard |
| `sui::display` | Object display templates |
| `sui::package` | Publisher authority |
| `sui::dynamic_field` | Dynamic fields (df) |
| `sui::dynamic_object_field` | Dynamic object fields (dof) |
| `sui::table` | Homogeneous key-value store |
| `sui::bag` | Heterogeneous key-value store |
| `sui::vec_set` | Unique-value set |
| `sui::vec_map` | Ordered key-value map |
| `sui::bcs` | Binary serialization |
| `sui::kiosk` | NFT trading infrastructure |
| `sui::random` | On-chain randomness |

---

## Quick Reference Links

- [The Move Book](https://move-book.com/)
- [Move Reference](https://move-book.com/reference)
- [Sui Framework Docs](https://docs.sui.io/references/framework)
- [Sui Coding Conventions](https://docs.sui.io/concepts/sui-move-concepts/conventions)
- [2024 Migration Guide](https://move-book.com/guides/2024-migration-guide)
- [Upgradability Practices](https://move-book.com/guides/upgradeability-practices)
- [Building Against Limits](https://move-book.com/guides/building-against-limits)
- [Better Error Handling](https://move-book.com/guides/better-error-handling)
- [Code Quality Checklist](https://move-book.com/guides/code-quality-checklist)
