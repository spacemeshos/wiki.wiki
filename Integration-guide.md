This document explains how to integrate Spacemesh into existing infrastructure, including a block explorer, an exchange, and other types of applications.

# Node Management​

## Running a Private Node

See [[Running a Node|Smesher Guide#running-a-node]] in the [[Smesher Guide]]. Obviously a node backing an application does not need to smesh (mine), so you can ignore the steps related to PoST initialization and mining. We strongly encourage you to run multiple, redundant nodes so that you have a fallback in case one node has issues or falls out of sync. We also encourage you to take regular snapshots of the data directory of your nodes (ideally, after closing the node) so that you can restore your node more quickly in case of a problem, rather than needing to sync from scratch, which is time-consuming.

## Connecting to a Public Node

We don't currently operate public nodes, but we intend to in the future. This depends upon improving the existing node API. You may follow [this issue](https://github.com/spacemeshos/pm/issues/250) for updates. For now, if you plan to build an application on Spacemesh, you'll need to rely on running your own nodes.

# Node Interaction​

The Spacemesh node implements a gRPC API that can be used to perform basic queries. See [[API|Smesher Guide#api]] for more information. Note that this API has certain limitations at the moment, including:

- inability to query individual miner rewards
- some queries aren't implemented cleanly and can cause [memory and CPU issues](https://github.com/spacemeshos/go-spacemesh/issues/5006)
- [finality isn't perfectly captured](https://github.com/spacemeshos/pm/issues/256)
- some queries (e.g., account data) cannot be performed on a layer range
- some data (e.g., rewards) are only available as a stream; there's no way to query them directly

Improving the API and/or building [a new API from scratch](https://github.com/spacemeshos/pm/issues/269) is a high priority task and should happen soon.

Here's how to perform some common integration tasks using the API. Note that examples here will use the [`grpcurl` tool](https://github.com/fullstorydev/grpcurl), but the gRPC API can easily be integrated into an application using the [`github.com/spacemeshos/api/release/go`](https://github.com/spacemeshos/api/tree/master/release/go) published Golang module or compiled [from source](https://github.com/spacemeshos/api/tree/master/spacemesh/v1).

## Current Epoch and Layer

Query the current epoch and layer using `MeshService.CurrentEpoch` and `MeshService.CurrentLayer`:

```bash
> grpcurl -plaintext localhost:9092 spacemesh.v1.MeshService.CurrentEpoch
{
  "epochnum": {
    "number": 5
  }
}
> grpcurl -plaintext localhost:9092 spacemesh.v1.MeshService.CurrentLayer
{
  "layernum": {
    "number": 21474
  }
}
```

Note: unlike a proof of work chain like Bitcoin where blocks arrive after random intervals, layer time in Spacemesh is based on wall clock time and is totally deterministic and predictable. Mainnet genesis occurred at `2023-07-14T08:00:00Z` and it's always possible to tell the current layer by counting the number of five minute intervals since that moment. Epochs are two weeks long, or 4032 layers. The code that converts from time to layer and epoch number can be found in [`github.com/spacemeshos/go-spacemesh/timesync`](https://github.com/spacemeshos/go-spacemesh/tree/develop/timesync).

## Chain Head

You can query a node's opinion of the current chain head (latest layer and layer hash) using `GlobalStateService.GlobalStateStream`:

```bash
> grpcurl -d '{"global_state_data_flags":8}' -plaintext localhost:9092 spacemesh.v1.GlobalStateService.GlobalStateStream
{
  "datum": {
    "globalState": {
      "rootHash": "SdfLSxfDq9FNAYo4T/QuMkeJwInAkF7p/ot1Q0MpalQ=",
      "layer": {
        "number": 21474
      }
    }
  }
}
{
  "datum": {
    "globalState": {
      "rootHash": "eq5jkO9L/G6hu0wUUGko/eqTLuHX+RnfGvhCCqgNRQg=",
      "layer": {
        "number": 21475
      }
    }
  }
}
{
  "datum": {
    "globalState": {
      "rootHash": "k1qGcy1S7HiLpxS0N1Oq9PZNDq8bs3vUw9BpvFs+mfM=",
      "layer": {
        "number": 21476
      }
    }
  }
}
```

## Fetching a Block​
## Fetching the balance of an address​
## Fetching a Transaction​
## Estimate Transaction Fee​
## Broadcast a Transaction​

# Accounts​

- Address Format​
- Account creation algorithm (e.g. secp256k1)​
- Derivation Paths​

# Transactions

- A guide to transaction construction, signing, decoding, and serialization​

# Multisig guide

# Finality

- Number of Block Confirmations to Finality​

# Explorer Website

https://explorer.spacemesh.io/overview