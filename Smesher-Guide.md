This guide is a hands on, practical guide to smeshing (mining) on the Spacemesh network. It contains all the information you need to initialize and run one or more smeshers, including local and cloud GPU initialization, serial and in parallel, resource requirements, forecasting rewards, etc. Note that this guide doesn't cover simple smeshing with a single identity using Smapp, since that process is straightforward and [documented elsewhere](https://youtu.be/xwsg7FzuBE0?si=Eing6i_KY7VSE7W4).

# What is Smeshing?

In short, smeshing is mining, i.e., as in Bitcoin and other permissionless, public blockchains, it's the process of dedicating scarce resources to the Spacemesh network in exchange for eligibility to produce proposals and earn rewards. At a high level mining in Spacemesh works like it does in other blockchains: smeshers provably spend scarce resources in order to obtain eligibilities to participate in block production at certain points in time, are rewarded with coins for following the rules of the protocol and contributing to block production, and are punished for violating these rules.

Unlike in other blockchains, however, the scarce resource committed to the protocol is _spacetime_ (as opposed to hashpower, as in proof of work, or staked capital and time value of money, as in proof of stake), and multiple miners participate in the creation of each block.

## Collaborative block production

While the details of block production in Spacemesh are beyond the scope of this document, a high level understanding is helpful for smeshers since it's closely related to details like when your node has to be online, and how eligibilities and rewards are calculated. Please also note that what follows is a simplified explanation of how consensus works in Spacemesh; further documentation is forthcoming.

### Hare

Every five minutes the Spacemesh network fires a _layer tick._ The timing of this event is calculated locally, which is why it's critical that all Spacemesh nodes have clocks that are synchronized. After the layer tick event, there's a short delay, and then the [[Hare]] consensus process kicks off for the layer that just ticked. The [[active set]] (i.e., the set of all valid ATXs targeting the current epoch that a node is aware of) is sampled and a random committee of eligible, active smeshers is chosen to participate in the next Hare round. This sampling occurs relative to each smesher's **weight** in the current epoch, such that nodes with a greater weight are chosen more often. These nodes broadcast messages containing their opinion, or view, of the valid, ordered set of transactions to be included in this layer, and through several rounds of exchanging messages they eventually reach consensus on the canonical set of transactions for this layer. At the end of a successful Hare instance, all honest participants agree on the set of transactions to be included in the layer, and all honest nodes that observed Hare (but didn't themselves participate) also agree on the same. As a result, all nodes are able to independently construct a block containing these transactions in the canonical order.

Note that **there are currently no rewards for participating in Hare,** but we intend to change this soon.

### Tortoise

Finally, a _different_ set of eligible, active smeshers votes on the outcome of the Hare and the canonical state of the layer. This voting also happens on the basis of the active set and each smesher's weight relative to the total weight of all eligible smeshers in the epoch, i.e., the **total epoch weight.** A smesher with 2x the weight will receive 2x the eligibilities in a given epoch. These votes are encoded into messages known as **proposals**, and smeshers receive rewards for successfully submitting valid proposals in their eligible slots.

At the beginning of each epoch, each smesher can calculate which layers in the epoch it's eligible to submit a proposal based on its smesher identity, the epoch number, and its weight in that epoch. The node prints this message in the logs every time it's started and fully synced:

```
2023-08-11T13:45:00.622-0400    INFO    abcde.proposalBuilder   proposal eligibility for an epoch       {"node_id": "abcde", "module": "proposalBuilder", "epoch_id": 2, "beacon": "e3e3389e", "weight": 141435, "min activeset weight": 5000000, "total weight": 305096691, "total num slots": 93, "num layers eligible": 93, "layers to num proposals": [{"layer": 8091, "slots": 1}, {"layer": 8179, "slots": 1}, {"layer": 8212, "slots": 1}, {"layer": 8215, "slots": 1}, {"layer": 8248, "slots": 1}, {"layer": 8306, "slots": 1}, {"layer": 8382, "slots": 1}, {"layer": 8389, "slots": 1}, {"layer": 8411, "slots": 1}, {"layer": 8432, "slots": 1}, {"layer": 8454, "slots": 1}...], "name": "proposalBuilder"}
```

In Smapp the same thing looks like this:

![image](https://github.com/spacemeshos/wiki/assets/3316532/be77ccd8-ab5f-4763-8a98-8c37f606241e)

When the layer where it's eligible arrives, after the Hare has finished, the node generates and broadcasts a proposal based on the Hare output. Assuming the proposal was constructed correctly and honestly (e.g., without equivocation), and the node includes a valid eligibility proof and broadcasts the proposal on time, then it (or, more precisely, its coinbase account) will receive a reward when the layer is confirmed and processed.

## Spacetime

As mentioned above, the scarce resource that miners commit to Spacemesh in order to become eligible to create proposals and earn rewards is _spacetime._ As the name implies, spacetime is a two-dimensional resource and its constitution is fairly self-explanatory: it consists of a certain amount of storage _space_ committed for a certain period of time. For instance, 64 GiB committed for one month is 64 GiB-months of spacetime.

### Units

We use several terms to describe units of spacetime in Spacemesh. The most important is a "storage unit", or SU. For mainnet, one SU is set to 64 GiB. Please note that we use [**base-2 units**](https://kb.wisc.edu/researchdata/page.php?id=101840) (MiB, GiB, TiB, etc.), rather than the more familiar base-10 units (MB, GB, TB, etc.) where one GiB = 2^30 bytes = 1,073,741,824 bytes. Therefore one SU = 64 GiB = 68,719,476,736 bytes.

Every smesher must commit a minimum of 4 SU, i.e., 4 x 64 GiB = 256 GiB, and storage can only be created in units of SU, i.e., it's possible to allocate exactly 256 GiB (4 SU) or 320 GiB (5 SU) but not 300 GiB.

## Proofs of Spacetime

## ATXs and Weight

## Rewards

## Punishment

# Requirements

# Getting Started

# PoST Initialization

# PoET

# Rewards

# Advanced Topics

## Identity Management

## Moving PoST files

## Cloud GPU

## Parallel Initialization

## Networking