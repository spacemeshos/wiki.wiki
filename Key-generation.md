# Intro

Each user-controlled Spacemesh account is associated with one or more keypairs. At genesis, all accounts are user-controlled, so all [[genesis accounts]] are associated with keypairs. (See [[Account Model]] for more information on different kinds of accounts.) Spacemesh uses [Ed25519](https://ed25519.cr.yp.to/) for accounts, and accounts can be single-sig or [multisig](https://www.coindesk.com/learn/what-is-a-multisig-wallet/). Multisig accounts can contain up to ten pubkeys. Note that a pubkey _is not the same thing as a Spacemesh account address._ An Ed25519 pubkey can be deterministically converted into a Spacemesh account address; and (in the case of multisig) a set of pubkeys can be deterministically converted into an account address.

# Generating keypairs

There are currently three supported ways of generating keypairs and addresses.

# Smapp

