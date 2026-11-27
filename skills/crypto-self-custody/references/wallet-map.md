# Wallet map

The seed phrase alone is often not enough for heirs, or for the holder years later. The wallet map is a document that describes what exists and how it fits together, without containing any secret.

## What it contains

- **Wallets used:** the name of each wallet app or hardware wallet, and which seed phrase belongs to which wallet.
- **Format and derivation:** the backup format (BIP39 with 12 or 24 words, SLIP39, Electrum seed format...), the derivation path or account type if it is not the wallet's default, and, for blockchains that need it, the creation date or restore height (`backups.md`, `fundamentals.md`).
- **Blockchains and types of assets:** in general terms, including NFTs, which may not show in the balance. Amounts are not needed and can be left out.
- **Passphrase:** whether one is used. Never the passphrase itself, and not where it is kept: that goes in a separate note, or is known only to the professional. A single document showing where both the seed phrase and the passphrase are undoes the protection of the passphrase.
- **Splitting:** the standard or tool used, the threshold, how many shares, and in general terms where they are ("one abroad, one with a professional"). Names and exact places are given in person, or kept by the professional.
- **Multisig:** the threshold, the cosigners, and where the configuration file is backed up.
- **Exchange and app accounts:** the platform names, so heirs know where to make a claim. Never the passwords or two-factor codes.
- **Locked positions:** staking, lending, liquidity pools, or other places where funds are not simply sitting in a wallet, with how to withdraw. They often do not appear in the wallet balance (`defi-basics.md`).
- **Tokens depending on an issuer or a bridge:** stablecoins and wrapped tokens, with which blockchain they are on (`defi-basics.md`).
- **Lightning:** the wallet or node software, where the channel backup is, and the service provider involved (`lightning.md`).
- **Timelocks:** the policy in plain words, where the descriptor is, and the next refresh date (`multisig.md`).
- **Seedless wallets:** how recovery works, and what heirs need (`custodial-and-recovery.md`). For MPC wallets: which key pieces exist and where they are in general terms, which software is needed, and the provider's export or recovery procedure (`multisig.md`).
- **Contacts:** the professional involved, the people who can help.
- **Date of last update.**

## What it never contains

- Seed phrases, shares, passphrases, private keys, passwords, PINs, two-factor recovery codes.

## Public keys for inventory: a trade-off

Adding the extended public keys (xpub and similar) or a few addresses lets a professional or an heir see what the wallets hold without being able to move anything. Useful for inventory and estate declarations.

The cost is privacy: whoever reads the map can see every balance and transaction. Present both sides and let the user decide. If included, the map deserves the same discretion as a bank statement.

## Where to keep it

- Separately from the secrets.
- Sealed, preferably with the professional. The instruction letter may say where the map is, in general terms; keep the two physically apart, unless the professional holds both, so that finding one does not give the other. Not inside an ordinary will, which may be read aloud or become public (`inheritance.md`).
- Locations stay general. No single document should show where the seed phrase, the shares and the passphrase all are, unless the professional holds it.
- Updated when something changes (see `lifecycle.md`).

## Simple template

```
Wallet map - last updated: [date]

1. [Wallet / device name]
   - Blockchains: [general]
   - Format: [BIP39 12 or 24 words / SLIP39 / other]
   - Derivation path or account type, if not the default: [optional]
   - Creation date or restore height, if the blockchain needs it:
     [optional]
   - Backup: [metal plate / shares 2 of 3 / ...], located: [general description]
   - Passphrase: yes / no. If yes, its location is recorded: [separate
     note / with the professional]
   - Multisig: [threshold, cosigners, where the configuration
     (descriptor) is backed up]
   - First receiving address (public, to check a restore): [optional]

2. Exchange accounts: [platform names]

3. Other positions: [staking, Lightning, timelocked or seedless wallets,
   in general terms, with where their backups or procedures are]

4. Who to contact: [professional, trusted person]

5. Instructions: see [instruction letter location]
```
