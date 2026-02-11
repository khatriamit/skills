---
name: Sui Packages
description: Guide to Move package management on Sui including publishing, upgrading packages, automated address management, custom upgrade policies, and package versioning. Essential for deploying and maintaining smart contracts.
---

# Sui Packages

This skill covers the full lifecycle of Move packages on Sui — publishing, upgrading, and managing.

## Package Basics

A Move package is the unit of publishing on Sui. After publishing, it becomes an immutable object that can never be changed — upgrades create new package objects.

### Package Structure

```
my_package/
├── Move.toml          # Package manifest
├── Move.lock          # Dependency lock file
└── sources/
    ├── module_a.move
    └── module_b.move
```

### Move.toml Manifest

```toml
[package]
name = "my_package"
edition = "2024.beta"

[dependencies]
Sui = { git = "https://github.com/MystenLabs/sui.git", subdir = "crates/sui-framework/packages/sui-framework", rev = "framework/testnet" }

[addresses]
my_package = "0x0"
```

### Publishing a Package

```sh
# Publish to the network
sui client publish --gas-budget 100000000

# Publish and get the package ID
sui client publish --gas-budget 100000000 --json
```

## Upgrading Packages

Package upgrades create a new on-chain package. The old package remains available.

### Upgrade Capability

When you publish a package, you receive an `UpgradeCap` — this is the authorization to upgrade.

### Upgrade Policies

| Policy | What Can Change | What Cannot Change |
|--------|----------------|-------------------|
| `compatible` (default) | Add new functions/modules, change function bodies | Remove functions, change public signatures |
| `additive` | Add new modules only | Modify existing modules |
| `dep_only` | Change dependencies only | Modify any modules |
| `immutable` | Nothing | Everything (permanently locked) |

### Performing an Upgrade

```sh
# Upgrade with default compatible policy
sui client upgrade --gas-budget 100000000

# Make package immutable (no more upgrades)
sui client upgrade --policy immutable --gas-budget 100000000
```

### Upgrade in Move

```move
use sui::package;

public fun authorize_upgrade(
    cap: &mut UpgradeCap,
    policy: u8,
    digest: vector<u8>,
): UpgradeTicket {
    package::authorize_upgrade(cap, policy, digest)
}

public fun commit_upgrade(
    cap: &mut UpgradeCap,
    receipt: UpgradeReceipt,
) {
    package::commit_upgrade(cap, receipt);
}
```

### Making a Package Immutable

```move
public fun make_immutable(cap: UpgradeCap) {
    package::make_immutable(cap);
}
```

## Custom Upgrade Policies

Create custom rules that must be satisfied before upgrades.

### Time-Locked Upgrades

```move
/// Require a waiting period before upgrades
public struct TimeLock has key {
    id: UID,
    upgrade_cap: UpgradeCap,
    unlock_time: u64,
}

public fun request_upgrade(
    lock: &mut TimeLock,
    clock: &Clock,
) {
    assert!(clock::timestamp_ms(clock) >= lock.unlock_time, ETooEarly);
    // Proceed with upgrade...
}
```

### Governance-Gated Upgrades

```move
/// Require DAO vote before upgrades
public struct GovernedUpgrade has key {
    id: UID,
    upgrade_cap: UpgradeCap,
    required_votes: u64,
    current_votes: u64,
}
```

## Move Package Management

### Managing Dependencies

```toml
[dependencies]
# Git dependency
SomePackage = { git = "https://github.com/org/repo.git", subdir = "packages/pkg", rev = "main" }

# Local dependency (development only)
LocalPkg = { local = "../local-package" }
```

### Move.lock

The `Move.lock` file locks dependency versions for reproducible builds. It is auto-generated and should be committed to version control.

### Resolving Address Conflicts

When multiple packages use the same named address, use `[addresses]` to override:

```toml
[addresses]
my_package = "0x0"  # Unpublished (auto-filled on publish)
```

After publishing:
```toml
[addresses]
my_package = "0x1234...abcd"  # Published address
```

## Automated Address Management

Manage published package addresses automatically across environments.

### Address Management File

Create a JSON file tracking deployed addresses:

```json
{
  "testnet": {
    "my_package": "0xabc123...",
    "published_at": "0xabc123...",
    "upgrade_cap": "0xdef456..."
  },
  "mainnet": {
    "my_package": "0x789xyz...",
    "published_at": "0x789xyz...",
    "upgrade_cap": "0xuvw012..."
  }
}
```

### Environment-Specific Builds

```sh
# Build for testnet
sui move build --default-move-flavor sui --default-move-edition 2024.beta

# Build with specific addresses
sui move build
```

## Package Versioning

### How Versioning Works

- Every published package gets a **version 1**
- Each upgrade increments the version
- Old versions remain accessible on-chain
- Type origin table tracks which version introduced each type
- Linkage table maps dependencies to specific versions

### Version-Aware Code

```move
// Users can interact with any version of a package
// But types are specific to their originating version
// The runtime handles version resolution automatically
```

## Key Takeaways

1. **Packages are immutable** — upgrades create new package objects
2. **UpgradeCap** is the authorization to upgrade — protect it carefully
3. **4 upgrade policies** from most flexible (compatible) to locked (immutable)
4. Custom policies enable **time-locks**, **governance**, or **multisig** gates
5. **Move.lock** ensures reproducible builds across environments
6. Old package versions remain accessible forever
7. Consider making packages **immutable** once stable for user trust
