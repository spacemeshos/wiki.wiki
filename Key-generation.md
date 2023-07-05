# Intro

Each user-controlled Spacemesh account is associated with one or more keypairs. At genesis, all accounts are user-controlled, so all [[genesis accounts]] are associated with keypairs. (See [[Account Model]] for more information on different kinds of accounts.) Spacemesh uses [Ed25519](https://ed25519.cr.yp.to/) for accounts, and accounts can be single-sig or [multisig](https://www.coindesk.com/learn/what-is-a-multisig-wallet/). Multisig accounts can contain up to ten pubkeys. Note that a pubkey _is not the same thing as a Spacemesh account address._ An Ed25519 pubkey can be deterministically converted into a Spacemesh account address; and (in the case of multisig) a set of pubkeys can be deterministically converted into an account address.

# Generating keypairs

There are currently three supported ways of generating keypairs and addresses.

## Smapp

The simplest and fastest way to generate a new Spacemesh account is using [Smapp](https://github.com/spacemeshos/smapp/), the Spacemesh frontend and wallet app. When you run Smapp for the first time it'll create a new wallet with a random mnemonic. The [[wallet file]] is a JSON file encrypted using a password that you'll have to enter every time you open or unlock Smapp.

On the WALLET screen in Smapp, you should see a "Main Account" with an address that begins `stest1...` (on the testnet) or `sm1...` (on mainnet). Click the "copy" icon next to this address to copy your full account address.

While Smapp doesn't currently allow you to directly export your pubkey, you can access it by first exporting your [[wallet file]] (under "BACKUP YOUR WALLET") or mnemonic ("12 WORDS BACKUP"), then opening the same wallet or mnemonic using `smcli` (see next section).

NOTE: Mainnet accounts and testnet accounts are interchangeable. The same mnemonic or Ed25519 keypair will produce the same account on either network, although the HRP (human-readable portion) at the beginning of the address (`sm1`/`stest1`) will differ. **(LANE: I need to double check this.)**

## `smcli`

Advanced users also have the option of generating keypairs and accounts using the [`smcli`](https://github.com/spacemeshos/smcli) command-line wallet tool. That repository's [README](https://github.com/spacemeshos/smcli#readme) contains more detailed instructions, but in brief, to accomplish this download the [latest release](https://github.com/spacemeshos/smcli/releases) (or [build from source](https://github.com/spacemeshos/smcli#building) if you prefer) and run `smcli wallet create`.

While this command can be run on any system (including Windows, macOS, and Linux), for accounts that need higher security, we recommend one of the following two methods.

### Airgapped key generation



### Hardware wallet