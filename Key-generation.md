# Intro

Each user-controlled Spacemesh account is associated with one or more keypairs. At genesis, all accounts are user-controlled, so all [[genesis accounts]] are associated with keypairs. (See [[Account Model]] for more information on different kinds of accounts.) Spacemesh uses [Ed25519](https://ed25519.cr.yp.to/) for accounts, and accounts can be single-sig or [multisig](https://www.coindesk.com/learn/what-is-a-multisig-wallet/). Multisig accounts can contain up to ten pubkeys. Note that a pubkey _is not the same thing as a Spacemesh account address._ An Ed25519 pubkey can be deterministically converted into a Spacemesh account address; and (in the case of multisig) a set of pubkeys can be deterministically converted into an account address.

# Generating keypairs

There are currently three supported ways of generating keypairs and addresses.

## Smapp

The simplest and fastest way to generate a new Spacemesh account is using [Smapp](https://github.com/spacemeshos/smapp/), the Spacemesh frontend and wallet app. When you run Smapp for the first time it'll create a new wallet with a random mnemonic. The [[wallet file]] is a JSON file encrypted using a password that you'll have to enter every time you open or unlock Smapp.

On the WALLET screen in Smapp, you should see a "Main Account" with an address that begins `stest1...` (on the testnet) or `sm1...` (on mainnet). Click the "copy" icon next to this address to copy your full account address.

While Smapp doesn't currently allow you to directly export your pubkey, you can access it by first exporting your [[wallet file]] (under "BACKUP YOUR WALLET") or mnemonic ("12 WORDS BACKUP"), then opening the same wallet or mnemonic using `smcli` (see next section). Note that, for vesting vaults, we need the public key, not just the wallet address (see FAQ section, below).

NOTE: Mainnet accounts and testnet accounts are interchangeable. The same mnemonic or Ed25519 keypair will produce the same account on either network, although the HRP (human-readable portion) at the beginning of the address (`sm1`/`stest1`) will differ.

## `smcli`

Advanced users also have the option of generating keypairs and accounts using the [`smcli`](https://github.com/spacemeshos/smcli) command-line wallet tool. That repository's [README](https://github.com/spacemeshos/smcli#readme) contains more detailed instructions, but in brief, to accomplish this download the [latest release](https://github.com/spacemeshos/smcli/releases) (or [build from source](https://github.com/spacemeshos/smcli#building) if you prefer) and run `smcli wallet create`.

While this command can be run on any system (including Windows, macOS, and Linux), for accounts that need higher security, we recommend one of the following two methods.

### Airgapped key generation

Airgapping refers to a device that has no Internet connection, and has never had an Internet connection. Performing key generation on an airgapped system minimizes the likelihood of spyware or other forms of malware compromising the key generation or leaking sensitive data.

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

Spacemesh also supports use of a [Ledger hardware wallet](https://www.ledger.com/) to generate keys. The Ledger wallet is itself an airgapped device and your private keys never leave the device (signing occurs on the device itself), so for most users this will be the simplest and most secure option. Follow these steps to generate a pubkey using a Ledger device.

Note that the Spacemesh Ledger app has not yet been approved by Ledger or added to the Ledger app store (Ledger Live); there's an [ongoing effort](https://github.com/spacemeshos/pm/issues/231) to this effect. As a result the only way to do this today is through a process known as sideloading where you manually load the app onto your Ledger device, bypassing Ledger Live. Please note that sideloading is completely safe: a sideloaded app can still only access the built-in device functions that Ledger makes available, and private keys can still never leave the device. However, to be safe we do recommend using a separate Ledger device for this process, to minimize the chance of disrupting other apps or keys on the device.

Sideloading is a rather technical process that requires running a few commands from the command line. Anyone can do it, but if you don't feel comfortable with this process then we recommend generating your account using Smapp instead, as outlined above.

Note that, unlike the process outlined above, _this process does not need to be performed on an airgapped system_ since, as mentioned, the private key data never leave the Ledger device.

Here are the steps:

1. Acquire a Ledger Nano S or NanoS+ device. The Ledger Nano X doesn't allow sideloading. Please make sure that you acquire the device from a known, trusted source to avoid [supply chain attacks](https://docs.keys.casa/wealth-security-protocol/threat-overview/supply-chain-attack) (these can and do [actually happen](https://www.kaspersky.com/blog/fake-trezor-hardware-crypto-wallet/48155/)).
1. **Don't use a Ledger device that has existing keys or accounts on it.** We recommend using a separate device for the sideloading process. If you have multiple Ledger devices, physically mark the device you'll use for this process to prevent mixups. You may use an existing Ledger device if necessary but **ensure that your mnemonic is backed up** so that you can always restore it if necessary.
1. Plug in the device and unlock it. Use the Ledger Live software to update the device firmware if necessary.
1. Follow [these instructions](https://github.com/spacemeshos/app-spacemesh#load) in the `app-spacemesh` repository to build and sideload the app onto your device.
1. Ensure that you can open the Spacemesh app on the device and do so.
1. Download or build `smcli` as outlined above.
1. Run `smcli wallet create --ledger`. This will use the Ledger device to generate the keypair. See the [`smcli` README](https://github.com/spacemeshos/smcli#hardware-wallet-support) for more information on this process.

# FAQ

## Why do you need my public key? Why not just a wallet address?

There are actually multiple accounts associated with [[vesting vaults]]: the vault itself, which contains the coins, and a single-sig or multi-sig wallet that's used to access it. In order to generate _both_ of these, we need the public key(s) you'd like associated with your vault.