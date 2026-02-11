---
name: Sui Cryptography
description: Guide to cryptographic operations on Sui including hashing, on-chain signature verification, multisig authentication, zkLogin integration, Groth16 zero-knowledge proofs, and Elliptic Curve VRF (ECVRF).
---

# Sui Cryptography

This skill covers all cryptographic primitives and patterns available on the Sui blockchain.

## Hashing

Sui supports multiple hash functions natively in Move:

### SHA2-256

```move
use sui::hash;

public fun hash_data(data: vector<u8>): vector<u8> {
    hash::sha2_256(data)
}
```

### SHA3-256

```move
public fun hash_sha3(data: vector<u8>): vector<u8> {
    hash::sha3_256(data)
}
```

### Blake2b-256

```move
public fun hash_blake2b(data: vector<u8>): vector<u8> {
    hash::blake2b256(data)
}
```

### Keccak-256

```move
public fun hash_keccak(data: vector<u8>): vector<u8> {
    hash::keccak256(data)
}
```

### Use Cases
- **Commitment schemes:** Hash-reveal patterns for auctions/games
- **Content addressing:** Verify off-chain data integrity
- **Deterministic IDs:** Generate predictable identifiers

## On-Chain Signatures Verification

Verify cryptographic signatures within Move smart contracts.

### Supported Signature Schemes

| Scheme | Module | Use Case |
|--------|--------|----------|
| Ed25519 | `sui::ed25519` | Fast, general purpose |
| Secp256k1 | `sui::ecdsa_k1` | Bitcoin/Ethereum compatible |
| Secp256r1 | `sui::ecdsa_r1` | WebAuthn/Passkey compatible |
| BLS12-381 | `sui::bls12381` | Aggregate signatures, threshold |

### Ed25519 Verification

```move
use sui::ed25519;

public fun verify_ed25519(
    signature: vector<u8>,
    public_key: vector<u8>,
    message: vector<u8>,
): bool {
    ed25519::ed25519_verify(&signature, &public_key, &message)
}
```

### Secp256k1 Verification (Ethereum Compatible)

```move
use sui::ecdsa_k1;

public fun verify_secp256k1(
    signature: vector<u8>,
    public_key: vector<u8>,
    message: vector<u8>,
): bool {
    ecdsa_k1::secp256k1_verify(
        &signature, &public_key, &message, 1 // 1 = SHA256 hash
    )
}

// Recover public key from signature
public fun ecrecover(
    signature: vector<u8>,
    message: vector<u8>,
): vector<u8> {
    ecdsa_k1::secp256k1_ecrecover(&signature, &message, 1)
}
```

### Secp256r1 / WebAuthn (Passkey) Verification

```move
use sui::ecdsa_r1;

public fun verify_passkey(
    signature: vector<u8>,
    public_key: vector<u8>,
    message: vector<u8>,
): bool {
    ecdsa_r1::secp256r1_verify(
        &signature, &public_key, &message, 1
    )
}
```

## Multisig Authentication

Combine multiple signatures into a single multisig address with configurable thresholds.

### Concepts

- **Multisig address:** Derived from constituent public keys and threshold
- **Threshold:** Minimum total weight of signatures required
- **Weight:** Each key has a weight (1-255)
- Supports mixing different key schemes (Ed25519, Secp256k1, Secp256r1)

### Creating a Multisig Address (CLI)

```sh
# Create multi-sig address with threshold 2
sui keytool multi-sig-address \
    --pks <PK1> <PK2> <PK3> \
    --weights 1 1 1 \
    --threshold 2
```

### Signing with Multisig (CLI)

```sh
# Step 1: Each signer signs individually
sui keytool sign --address <SIGNER1_ADDR> --data <TX_BYTES>
sui keytool sign --address <SIGNER2_ADDR> --data <TX_BYTES>

# Step 2: Combine signatures
sui keytool multi-sig-combine-partial-sig \
    --pks <PK1> <PK2> <PK3> \
    --weights 1 1 1 \
    --threshold 2 \
    --sigs <SIG1> <SIG2>

# Step 3: Execute with combined multisig
sui client execute-signed-tx \
    --tx-bytes <TX_BYTES> \
    --signatures <MULTISIG>
```

### TypeScript Multisig

```ts
import { MultiSigPublicKey } from '@mysten/sui/multisig';

const multiSigPublicKey = MultiSigPublicKey.fromPublicKeys({
    threshold: 2,
    publicKeys: [
        { publicKey: pk1, weight: 1 },
        { publicKey: pk2, weight: 1 },
        { publicKey: pk3, weight: 1 },
    ],
});

const address = multiSigPublicKey.toSuiAddress();

// Combine partial signatures
const combinedSig = multiSigPublicKey.combinePartialSignatures([sig1, sig2]);
```

## zkLogin Integration

Allow users to authenticate with OAuth providers (Google, Facebook, Apple, Twitch, etc.) without managing private keys.

### zkLogin Flow

1. **User authenticates** with OAuth provider → receives JWT
2. **Generate ephemeral keypair** (short-lived, client-side)
3. **Get salt** from a salt service (deterministic per user)
4. **Compute zkLogin address** from JWT claims + salt
5. **Generate zero-knowledge proof** linking JWT to ephemeral key
6. **Sign transaction** with ephemeral key + ZK proof

### Supported OAuth Providers

Google, Facebook, Apple, Twitch, Microsoft, Slack, KakaoTalk, and any OpenID Connect provider.

### Key Concepts

- **Ephemeral keypair:** Short-lived key that signs transactions
- **Salt:** Deterministic value that links OAuth identity to Sui address
- **ZK Proof:** Proves JWT ownership without revealing the JWT
- **Max epoch:** Ephemeral key expiry (prevents replay)
- **JWK:** JSON Web Key from the OAuth provider for verification

### Security Considerations

- Ephemeral keys should have short expiry (1-24 hours)
- Salt service should be reliable and deterministic
- ZK proof generation can be offloaded to a proving service
- Same OAuth identity always maps to the same Sui address

## Groth16 Zero-Knowledge Proofs

Verify Groth16 proofs on-chain for privacy-preserving verification.

### On-Chain Verification

```move
use sui::groth16;

public fun verify_proof(
    vk: vector<u8>,       // verification key
    public_inputs: vector<u8>,
    proof: vector<u8>,
): bool {
    let pvk = groth16::prepare_verifying_key(
        &groth16::bn254(),  // or bls12381()
        &vk
    );
    let public_inputs = groth16::public_proof_inputs_from_bytes(public_inputs);
    let proof = groth16::proof_points_from_bytes(proof);
    groth16::verify_groth16_proof(
        &groth16::bn254(),
        &pvk,
        &public_inputs,
        &proof,
    )
}
```

### Supported Curves

- **BN254:** Used by Ethereum/Circom (most common)
- **BLS12-381:** Higher security level

### Use Cases

- Private voting
- Proof of reserves
- Identity verification without revealing data
- Private transactions

## Elliptic Curve VRF (ECVRF)

Verifiable Random Function — generate provably random outputs.

### On-Chain Verification

```move
use sui::ecvrf;

public fun verify_vrf_output(
    output: vector<u8>,
    alpha: vector<u8>,       // input/seed
    public_key: vector<u8>,
    proof: vector<u8>,
): bool {
    ecvrf::ecvrf_verify(&output, &alpha, &public_key, &proof)
}
```

### Use Cases

- **Lottery/raffle systems:** Provably fair random selection
- **NFT trait generation:** Verifiable random attributes
- **Game mechanics:** Transparent randomness

## Key Takeaways

1. Sui supports **4 hash functions** natively: SHA2-256, SHA3-256, Blake2b-256, Keccak-256
2. **4 signature schemes** for on-chain verification: Ed25519, Secp256k1, Secp256r1, BLS12-381
3. **Multisig** supports mixed key schemes with weighted thresholds
4. **zkLogin** enables Web2 auth (Google, etc.) for Sui accounts
5. **Groth16** enables privacy-preserving ZK proof verification on-chain
6. **ECVRF** provides verifiable randomness for fair systems
