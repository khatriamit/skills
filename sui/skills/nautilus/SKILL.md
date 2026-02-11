---
name: Nautilus — Off-Chain Compute for Sui
description: Guide to Nautilus, a framework for running trusted off-chain computation with on-chain verification on Sui. Build Trusted Execution Environment (TEE) applications that bridge off-chain data and computation to Sui smart contracts.
---

# Nautilus — Off-Chain Compute for Sui

Nautilus enables trusted off-chain computation with on-chain verification using Trusted Execution Environments (TEEs).

## What is Nautilus?

Nautilus is a framework that allows you to:
- Run computations off-chain in a secure TEE (like Intel SGX or AMD SEV)
- Prove the computation was executed correctly
- Verify the proof on-chain in Move smart contracts
- Bridge off-chain data to on-chain state securely

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Client App  │────▶│   Nautilus    │────▶│  Sui Network │
│              │     │  TEE Worker  │     │  Smart Contract│
│  Submit job  │     │  Execute +   │     │  Verify +     │
│              │     │  Attest      │     │  Update State │
└──────────────┘     └──────────────┘     └──────────────┘
```

### Key Components

1. **Nautilus Worker:** Runs in a TEE, executes your custom logic
2. **Attestation:** Cryptographic proof that code ran in a genuine TEE
3. **On-Chain Verifier:** Move module that verifies TEE attestations
4. **Client SDK:** Submit jobs and receive results

## Use Cases

### Price Oracles

Fetch real-time prices from APIs in a TEE, attest the result, and submit on-chain:

```move
public struct PriceAttestation has key {
    id: UID,
    asset: String,
    price: u64,    // price in smallest unit
    timestamp: u64,
    attested_by: vector<u8>, // TEE attestation
}
```

### Private Computation

Run computations on sensitive data without revealing inputs:
- Credit scoring without exposing financial data
- Sealed-bid auctions with private bids
- KYC verification without exposing personal information

### Cross-Chain Bridges

Verify state from other chains in a trusted environment:
- Read Ethereum state in a TEE
- Attest to the result
- Submit proof to Sui

### AI/ML Inference

Run ML models off-chain and verify results on-chain:
- Image classification for NFT metadata
- Fraud detection for DeFi
- Natural language processing for governance

## Using Nautilus

### Setup

```sh
# Install Nautilus CLI
cargo install nautilus-cli

# Initialize a new Nautilus project
nautilus init my_project
```

### Writing a Nautilus Worker

```rust
use nautilus_sdk::{entrypoint, NautilusContext};

#[entrypoint]
async fn main(ctx: NautilusContext) -> Result<Vec<u8>, Box<dyn std::error::Error>> {
    // Read input from the client
    let input = ctx.input();

    // Perform off-chain computation
    let result = compute(input)?;

    // Return result (will be attested by TEE)
    Ok(result)
}
```

### On-Chain Verification

```move
module my_app::verifier {
    use nautilus::attestation;

    public fun verify_and_use(
        attestation_bytes: vector<u8>,
        expected_measurement: vector<u8>,
    ): vector<u8> {
        // Verify the TEE attestation
        let result = attestation::verify(
            attestation_bytes,
            expected_measurement,
        );
        assert!(attestation::is_valid(&result), EInvalidAttestation);

        // Extract the computation result
        attestation::get_output(&result)
    }
}
```

## Customizing Nautilus

### Custom Configuration

Configure TEE type, resource limits, and networking:

```toml
[nautilus]
tee_type = "sgx"          # or "sev", "nitro"
memory_limit = "512mb"
network_access = true
timeout_ms = 30000
```

### Testing

```sh
# Run in simulation mode (no TEE required)
nautilus test --simulate

# Run with real TEE
nautilus test --tee
```

## Key Takeaways

1. **Nautilus** bridges off-chain computation to on-chain verification
2. **TEE attestation** proves computation integrity cryptographically
3. Use for **oracles**, **private computation**, **AI inference**
4. Test in **simulation mode** before deploying to real TEEs
5. On-chain verification happens in Move smart contracts
