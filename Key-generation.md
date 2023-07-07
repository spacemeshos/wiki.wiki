# Intro

Each user-controlled Spacemesh account is associated with one or more keypairs. At genesis, all accounts are user-controlled, so all [[genesis accounts]] are associated with keypairs. (See [[Account Model]] for more information on different kinds of accounts.) Spacemesh uses [Ed25519](https://ed25519.cr.yp.to/) for accounts, and accounts can be single-sig or [multisig](https://www.coindesk.com/learn/what-is-a-multisig-wallet/). Multisig accounts can contain up to ten pubkeys. Note that a pubkey _is not the same thing as a Spacemesh account address._ An Ed25519 pubkey can be deterministically converted into a Spacemesh account address; and (in the case of multisig) a set of pubkeys can be deterministically converted into an account address.

# Generating keypairs

There are several ways of generating keypairs and addresses.

## `smcli`

We recommend generating keypairs and accounts using the [`smcli`](https://github.com/spacemeshos/smcli) command-line wallet tool. That repository's [README](https://github.com/spacemeshos/smcli#readme) contains more detailed instructions, but in brief, to accomplish this download the [latest release](https://github.com/spacemeshos/smcli/releases) (or [build from source](https://github.com/spacemeshos/smcli#building) if you prefer) and run `smcli wallet create`.

While this command can be run on any system (including Windows, macOS, and Linux), for accounts that need higher security, we recommend one of the following two methods.

### Airgapped key generation

Airgapping refers to a device that isn't connected to the Internet. Performing key generation on an airgapped system minimizes the likelihood of spyware or other forms of malware compromising the key generation or leaking sensitive data.

There are many methods of airgapped key generation, some rather straightforward and some [complex and bordering on paranoid](https://spectrum.ieee.org/the-crazy-security-behind-the-birth-of-zcash). The full details are beyond the scope of this document but, for most users, we recommend the use of [TailsOS](https://tails.boum.org/) as follows:

1. Acquire a trusted computer, ideally a brand new, off-the-shelf system.
1. On the trusted computer, download and install TailsOS on a USB flash drive (again, ideally a brand new device).
1. Download the Linux version of `smcli` onto the same flash drive.
1. Reboot the trusted computer to TailsOS using the flash drive.
1. Create a persistent, encrypted volume on your USB flash drive.
1. Run `smcli wallet create` to create a new wallet file with a single, random keypair. It will create a new, encrypted wallet file in JSON format with a filename like `$HOME/.spacemesh/wallet_2023–03–29T09–27–45.074Z.json`. It will also output a new, random mnemonic.
1. **Store your mnemonic safely. It's the only way to restore access to your account if you lose the wallet file and the private key that it contains. If you lose this information, there's nothing that Spacemesh or anyone else can do to help you access your funds later.**
1. Run `smcli wallet read <filename>` to read the pubkey from the wallet file. Write down the pubkey that it generates. It should look something like this: `"publicKey”:"a02a48fabc8b3c818702ca2968be3acf2deecad5341386bea83bd1695ce7ade5"`.
1. Move the wallet file to the encrypted volume you created.
1. Once again, **securely back up your wallet file and save your mnemonic!**

Note that it's possible to accomplish more or less the same thing with, e.g., a Ubuntu Live USB. For more information see:

- https://agstakingco.gitbook.io/eth-2-0-key-generation-ubuntu-live-usb/
- https://danten.io/gnupg-master-key-on-airgapped-tails-os/

### Hardware wallet

Spacemesh also supports use of a [Ledger hardware wallet](https://www.ledger.com/) to generate keys. However, the Spacemesh [Ledger wallet app](https://github.com/spacemeshos/app-spacemesh) isn't yet available in the Ledger Live app store. Therefore, generating keys using a Ledger device today requires a fairly technical process to "sideload" the app onto a device manually.

If you'd strongly prefer to use a Ledger device for key generation, please contact us for details. Please note that **sideloading only works on the Ledger Nano S and Nano S+ devices (and not on the Nano X device).**

## Smapp

It's possible to use the Smapp application to generate addresses, but Smapp doesn't currently allow export of the account public key. Since we require the public key for the genesis ledger (see next item, below), we don't recommend using Smapp for key generation. (The genesis version of Smapp will be available three days prior to genesis.)

# FAQ

## Why do you need my public key? Why not just a wallet address?

There are actually multiple accounts associated with [[vesting vaults]]: the vault itself, which contains the coins, and a single-sig or multi-sig wallet that's used to access it. In order to generate _both_ of these, we need the public key(s) you'd like associated with your vault.