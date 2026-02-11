---
name: Accessing Data on Sui
description: Guide to querying and indexing Sui blockchain data using GraphQL, gRPC, events, custom indexers, and archival storage. Covers real-time streaming, historical queries, and building production-grade data pipelines.
---

# Accessing Data on Sui

This skill covers all methods for reading, querying, and indexing data from the Sui blockchain.

## Using Events

Move code can emit events to track on-chain activity. Emitting events consists of 3 steps:

1. Define an event struct with `copy` and `drop` abilities
2. Use `sui::event::emit` to emit events when actions occur
3. Process events using a custom indexer or by polling

### Defining Event Structs

```move
public struct TestEvent has copy, drop {
    value: u64,
    sender: address,
}
```

### Emitting Events

```move
use sui::event;

public fun do_something(ctx: &mut TxContext) {
    // ... logic ...
    event::emit(TestEvent {
        value: 42,
        sender: tx_context::sender(ctx),
    });
}
```

### Event Object Structure

Each event object contains:
- `id`: JSON object with transaction digest ID and event sequence
- `packageId`: Object ID of the emitting package
- `transactionModule`: Module performing the transaction
- `sender`: Address that triggered the event
- `type`: Event type being emitted
- `parsedJson`: JSON describing the event
- `bcs`: Binary canonical serialization value
- `timestampMs`: Unix epoch timestamp in milliseconds

### Processing Events

**Custom Indexer:** Stream checkpoints and filter events continuously for real-time processing.

**Polling:** Query the Sui network periodically using RPC or GraphQL.

### Querying Events with RPC

```sh
curl -X POST https://fullnode.mainnet.sui.io:443 \
-H "Content-Type: application/json" \
-d '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "suix_queryEvents",
  "params": [
    {
      "MoveModule": {
        "package": "<PACKAGE_ID>",
        "module": "my_module"
      }
    },
    null,
    10,
    false
  ]
}'
```

### Event Filter Options (RPC)

| Filter | Description | Example |
|--------|-------------|---------|
| `All` | All events | `{"All": []}` |
| `Transaction` | Events from a specific transaction | `{"Transaction":"<DIGEST>"}` |
| `MoveModule` | Events from a specific Move module | `{"MoveModule":{"package":"<ID>", "module":"nft"}}` |
| `MoveEventType` | Events by Move struct name | `{"MoveEventType":"::nft::MintNFTEvent"}` |
| `Sender` | Events by sender address | `{"Sender":"0x..."}` |
| `TimeRange` | Events in a time interval | `{"TimeRange":{"startTime":1669039504014, "endTime":1669039604014}}` |

### Querying Events with GraphQL

```graphql
{
  events(
    filter: {
      eventType: "0x...::Market::ChangePriceEvent<0x2::sui::SUI>"
    }
  ) {
    nodes {
      sender { address }
      timestamp
      contents { type { repr } json }
    }
  }
}
```

### Querying Events with TypeScript SDK

```ts
import { SuiGrpcClient } from '@mysten/sui/grpc';

const client = new SuiGrpcClient({
  baseUrl: 'https://fullnode.mainnet.sui.io:443',
  network: 'mainnet',
});

async function getEventsForTransaction(digest: string) {
  const result = await client.getTransaction({
    digest,
    include: { events: true },
  });
  if (result.$kind === 'Transaction') {
    return result.Transaction.events ?? [];
  }
  return [];
}
```

### Querying Events in Rust

```rust
use sui_sdk::{rpc_types::EventFilter, types::Identifier, SuiClientBuilder};

#[tokio::main]
async fn main() -> Result<(), anyhow::Error> {
    let sui = SuiClientBuilder::default()
        .build("https://fullnode.mainnet.sui.io:443")
        .await?;

    let events = sui.event_api().query_events(
        EventFilter::MoveModule {
            package: "<PACKAGE_ID>".parse()?,
            module: Identifier::new("my_module")?,
        },
        None, None, false,
    ).await?;

    for event in events.data {
        println!("Event: {:?}", event.parsed_json);
    }
    Ok(())
}
```

## Querying Sui RPC with GraphQL

GraphQL provides a typed, flexible query interface for the Sui network.

### Endpoints

- **Mainnet:** https://graphql.mainnet.sui.io/graphql
- **Testnet:** https://graphql.testnet.sui.io/graphql
- **Devnet:** https://graphql.devnet.sui.io/graphql

### Common GraphQL Queries

**Find reference gas price:**
```graphql
query {
  epoch {
    referenceGasPrice
  }
}
```

**Find a transaction by digest:**
```graphql
query {
  transaction(digest: "FdK...qK2") {
    gasInput {
      gasSponsor { address }
      gasPrice
      gasBudget
    }
    effects {
      status
      timestamp
      checkpoint { sequenceNumber }
    }
  }
}
```

**Find transactions that touched an object:**
```graphql
query ($objectID: SuiAddress!) {
  transactions(filter: {affectedObject: $objectID}) {
    nodes {
      sender { address }
      digest
      effects {
        objectChanges { nodes { address } }
      }
    }
  }
}
```

**Filter transactions by function:**
```graphql
{
  transactions(
    last: 10,
    filter: { function: "0x2::transfer::public_transfer" }
  ) {
    nodes { digest }
  }
}
```

**Fetch dynamic fields on an object:**
```graphql
query ($id: SuiAddress!) {
  address(address: $id) {
    dynamicFields {
      nodes {
        name { type { repr } json }
        value {
          __typename
          ... on MoveValue { type { repr } json }
          ... on MoveObject { contents { type { repr } json } }
        }
      }
    }
  }
}
```

**Paginate checkpoints:**
```graphql
query ($after: String) {
  checkpoints(first: 5, after: $after) {
    pageInfo { hasNextPage endCursor }
    nodes { digest timestamp }
  }
}
```

**Execute a transaction via GraphQL:**
```graphql
mutation ($tx: String!, $sigs: [String!]!) {
  executeTransaction(transactionDataBcs: $tx, signatures: $sigs) {
    errors
    effects {
      status
      epoch { startTimestamp }
      gasEffects { gasSummary { computationCost } }
    }
  }
}
```

### Using TypeScript SDK with GraphQL

```ts
import { SuiGraphQLClient } from '@mysten/sui/graphql';
import { graphql } from '@mysten/sui/graphql/schema';

const gqlClient = new SuiGraphQLClient({
  url: 'https://graphql.mainnet.sui.io/graphql',
  network: 'mainnet',
});

const queryEvents = graphql(`
  query EventsByType($eventType: String!, $first: Int) {
    events(filter: { eventType: $eventType }, first: $first) {
      nodes {
        sendingModule { name package { address } }
        type { repr }
        sender { address }
        contents { json }
        timestamp
      }
      pageInfo { hasNextPage endCursor }
    }
  }
`);

async function getEvents(eventType: string, first = 10) {
  const result = await gqlClient.query({
    query: queryEvents,
    variables: { eventType, first },
  });
  return result.data?.events?.nodes ?? [];
}
```

## Using gRPC

gRPC provides high-performance, typed access to Sui data with streaming support.

### Available gRPC Services

```
sui.rpc.v2.LedgerService
sui.rpc.v2.MovePackageService
sui.rpc.v2.NameService
sui.rpc.v2.SignatureVerificationService
sui.rpc.v2.StateService
sui.rpc.v2.SubscriptionService
sui.rpc.v2.TransactionExecutionService
```

### LedgerService APIs

```
BatchGetObjects, BatchGetTransactions, GetCheckpoint,
GetEpoch, GetObject, GetServiceInfo, GetTransaction
```

### Common gRPC Commands (grpcurl)

```sh
# List services
grpcurl <full_node_URL:port> list

# Get transaction details
grpcurl -d '{ "digest": "<TX_DIGEST>" }' <URL:port> sui.rpc.v2.LedgerService/GetTransaction

# Get checkpoint transactions
grpcurl -d '{ "sequence_number": "164329987", "read_mask": { "paths": ["transactions"]} }' <URL:port> sui.rpc.v2.LedgerService/GetCheckpoint

# Get coin info
grpcurl -d '{ "coin_type": "0x2::sui::SUI" }' <URL:port> sui.rpc.v2.StateService/GetCoinInfo

# List objects owned by address
grpcurl -d '{ "owner": "0x..." }' <URL:port> sui.rpc.v2.StateService/ListOwnedObjects
```

### Streaming with Buf CLI

```sh
buf curl --protocol grpc https://<URL>/sui.rpc.v2.SubscriptionService/SubscribeCheckpoints \
  -d '{ "readMask": "sequenceNumber,digest,summary.timestamp" }' --timeout 1m
```

### TypeScript gRPC Client

```ts
import * as grpc from '@grpc/grpc-js';
import * as protoLoader from '@grpc/proto-loader';
import * as path from 'path';

const PROTO_PATH = path.join(__dirname, 'protos/sui/rpc/v2/ledger_service.proto');

const packageDefinition = protoLoader.loadSync(PROTO_PATH, {
  keepCase: true, longs: String, enums: String,
  defaults: true, oneofs: true,
  includeDirs: [path.join(__dirname, 'protos')],
});

const suiProto = grpc.loadPackageDefinition(packageDefinition) as any;
const LedgerService = suiProto.sui.rpc.v2.LedgerService;

const client = new LedgerService('<URL>:443', grpc.credentials.createSsl());

client.GetTransaction({
  digest: '<TX_DIGEST>',
  read_mask: { paths: ['events', 'effects'] },
}, (err: any, response: any) => {
  if (err) console.error('Error:', err);
  else console.log('Response:', JSON.stringify(response, null, 2));
});
```

## Custom Indexing Framework

The `sui-indexer-alt-framework` is a Rust framework for building high-performance custom indexers.

### Architecture

- **Ingestion layer:** Polls for new checkpoints from a remote store
- **Broadcaster:** Distributes checkpoint data to processing pipelines
- **Processor:** Your custom logic transforms checkpoint data
- **Committer:** Writes processed data to your database
- **Watermark system:** Tracks processing progress for recovery

### Pipeline Types

| Feature | Sequential | Concurrent |
|---------|-----------|------------|
| Commit order | In-order | Out-of-order |
| Throughput | Lower | Higher |
| Complexity | Simple | Complex |
| Reads | Direct queries | Watermark-aware queries |
| Pruning | Not supported | Supported |

**Start with sequential pipelines** for most use cases. Switch to concurrent only if sequential cannot keep up with data volume.

### Watermark Types

| Watermark | Purpose |
|-----------|---------|
| `checkpoint_hi_inclusive` | Highest checkpoint with all data committed (no gaps) |
| `reader_lo` | Lowest checkpoint guaranteed available for queries |
| `pruner_hi` | Highest checkpoint that has been pruned |

## Archival Store and Service (Beta)

The Archival Store provides access to historical Sui network data beyond what live full nodes store. This is useful for:

- Historical analytics and reporting
- Compliance and audit requirements
- Building data warehouses
- Backfilling indexer data

## Key Takeaways

1. **Events** are the primary mechanism for tracking on-chain activity
2. **GraphQL** provides the most flexible query interface
3. **gRPC** offers highest performance with streaming support
4. **Custom indexers** are best for production data pipelines
5. Always use **pagination** for large result sets
6. Choose **sequential pipelines** first, upgrade to concurrent only when needed
