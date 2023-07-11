On this page you'll find miscellaneous tech- and security-related bulletins.

# SM-0001: smcli: Intermediate whitespace in mnemonic (2023-07-11)

In versions of the [`smcli`](https://github.com/spacemeshos/smcli) command line wallet tool prior to v1.0.8, a user could input a previously-generated BIP39-compatible mnemonic with intermediate whitespace, e.g., an extra space character or newline between two of the words. `smcli` would accept this mnemonic as valid and **create a wallet with different keys** than it would if the same mnemonic had been properly entered, i.e., without intermediate whitespace. This issue was fixed in [release v1.0.8](https://github.com/spacemeshos/smcli/releases/tag/v1.0.8) and `smcli` now prints an error if such an invalid mnemonic is entered.

**For users who generated keys using an older version of `smcli`**: please re-generate your wallet using `smcli` >= v1.0.8 to ensure that there are no whitespace issues. Download the latest version of `smcli` from the [releases page](https://github.com/spacemeshos/smcli/releases). Rerun `smcli wallet create`, re-enter your mnemonic, and then run `smcli wallet read <newfile.json>` to ensure that the output public key matches what's contained in the old wallet file.

Users who let `smcli` generate a random mnemonic for them, or who used a Ledger hardware wallet to generate their wallet, are not affected by this issue.