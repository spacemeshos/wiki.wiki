This document explains how to integrate Spacemesh into existing infrastructure, including a block explorer, an exchange, and other types of applications.

# Node Management​

## Running a Private Node

See [[Running a Node|Smesher Guide#running-a-node]] in the [[Smesher Guide]]. Obviously a node backing an application does not need to smesh (mine), so you can ignore the steps related to PoST initialization and mining. We strongly encourage you to run multiple, redundant nodes so that you have a fallback in case one node has issues or falls out of sync. We also encourage you to take regular snapshots of the data directory of your nodes (ideally, after closing the node) so that you can restore your node more quickly in case of a problem, rather than needing to sync from scratch, which is time-consuming.

## Connecting to a Public Node

We don't currently operate public nodes, but we intend to in the future. This depends upon improving the existing node API. You may follow [this issue](https://github.com/spacemeshos/pm/issues/250) for updates. For now, if you plan to build an application on Spacemesh, you'll need to rely on running your own nodes.

# Node Interaction​

- API reference to interact with the node​
  - Tracking the Chain Head​
  - Fetching a Block​
  - Fetching the balance of an address​
  - Fetching a Transaction​
  - Estimate Transaction Fee​
  - Broadcast a Transaction​
- Backup public node
`grpcurl -plaintext -d '' public.smesh.cloud:9092 spacemesh.v1.NodeService.Status`

# Accounts​

- Address Format​
- Account creation algorithm (e.g. secp256k1)​
- Derivation Paths​

# Remote sign guide​

- A guide to transaction construction, signing, decoding, and serialization​

# Multisig guide

# Finality suggestion​

- Number of Block Confirmations to Finality​

# Explorer Website

https://explorer.spacemesh.io/overview