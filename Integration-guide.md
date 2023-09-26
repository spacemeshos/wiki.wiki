This document explains how to integrate Spacemesh into existing infrastructure, including a block explorer, an exchange, and other types of applications.

# Node Management​

## Running a Private Node

See [[Running a Node|Smesher Guide#running-a-node]] in the [[Smesher Guide]]. Obviously a node backing an application does not need to smesh (mine), so you can ignore the steps related to PoST initialization and mining.

## Connecting to a Public Node

We don't currently operate public nodes, but we intend to in the future. This depends upon improving the existing node API. You may follow [this issue](https://github.com/spacemeshos/pm/issues/250) for updates.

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