# Glossary

**Address.** Where funds are received. Public, can be shared, but reveals the funds it holds.

**Address poisoning.** Sending a tiny transaction from an address that looks like one the user often uses, hoping they copy it from their history. See `threats.md`.

**Air-gapped device.** A device that never connects by cable or radio, and exchanges data through QR codes or a memory card. Airplane mode does not make a phone air-gapped: radios can be switched back on.

**Anti-exfil.** A protocol that lets the computer contribute to the randomness of a device's signatures and check it, so that malicious firmware cannot leak the seed phrase through them.

**Approval (allowance).** On blockchains with smart contracts, a permission given to an application or address to spend some of the user's tokens. Stays valid until revoked. See `signing.md`.

**BIP39.** The standard behind most seed phrases: 12 to 24 words (most often 12 or 24) from a list of 2,048, the last word including a checksum.

**Blind signing.** Approving a transaction or message that the device cannot decode and only shows as an unreadable code.

**Block explorer.** A website that shows public blockchain data: transactions, addresses, balances. Looking up an address there reveals it to that site. It shows one address at a time, not a whole wallet.

**Bridge.** A service that moves a token from one blockchain to another, by locking the original and issuing a copy (a wrapped token). See `defi-basics.md`.

**Change address.** On Bitcoin and similar blockchains, a new address of the same wallet that receives what is left after a payment, like change from a banknote. See `everyday-use.md`.

**Channel backup (static channel backup).** On Lightning, a file that lets a restored wallet ask its peers to close their channels, so that the funds return on-chain. See `lightning.md`.

**Checksum.** A part of a seed phrase or share computed from the rest, so that most typing errors are detected.

**codex32.** A standard (BIP93) for splitting a master seed into shares that can be created and checked by hand.

**Cold storage.** Keeping keys on a device or medium that is never connected to the internet.

**Collateral.** Tokens deposited as security for a loan. Sold automatically, with a penalty, if their value falls too far or the borrowed token rises too much (liquidation). See `defi-basics.md`.

**Confirmation.** The inclusion of a transaction in a block. Each new block adds one confirmation. After a few, a transaction is final in practice and nobody can reverse it.

**Custodial.** Someone else (an exchange, an app) holds the keys on the user's behalf.

**DeFi (decentralised finance).** Lending, borrowing, exchanging or earning rewards through smart contracts instead of an intermediary. See `defi-basics.md`.

**Delegation (staking).** Letting a validator use one's coins to secure a proof-of-stake blockchain, usually without handing over the coins. Depending on the blockchain, the delegator can share the validator's penalties. See `defi-basics.md`.

**Delegation (account delegation).** On some blockchains, a signature that attaches code to an account (for example EIP-7702 on Ethereum). A malicious one gives full control of the account.

**Derivation path.** The rule that tells a wallet which keys to generate from a seed phrase, for which blockchain and account. Two wallets using different paths will show different addresses from the same seed phrase.

**Descriptor (wallet descriptor, output descriptor).** A text that fully describes a wallet's structure, essential to rebuild a multisig or timelocked wallet.

**Electrum seed format.** A seed format using the same English word list as BIP39 but a different scheme. Most other wallets cannot restore it.

**Extended public key (xpub, ypub, zpub...).** A public key from which every address of an account can be computed. Reveals balances and history, cannot move funds.

**Fee (network fee).** What a transaction pays to the network to be included in a block. It depends on how busy the network is. Wallets and exchanges may add their own fees on top.

**Genuineness check.** A check offered by some device makers during setup, to confirm the device's chip is genuine. It does not detect hardware added inside a genuine device.

**Guardian.** A person or place holding a share or a backup as part of a plan. In social recovery wallets, a person who can approve replacing a lost key.

**Hardware wallet.** A dedicated device that keeps keys and signs transactions, so keys never leave the device.

**Hot wallet.** A wallet on an internet-connected device: phone app, browser extension, desktop software.

**Lightning.** A payment network built on top of Bitcoin, where funds sit in channels between nodes. Backups need more than the seed phrase.

**Liquid staking.** Staking through a protocol that gives back a token representing the staked coins. See `defi-basics.md`.

**Liquidation.** The automatic sale of a borrower's collateral, with a penalty, when its value falls too far or the borrowed token rises too much. See `defi-basics.md`.

**Liquidity pool.** A contract holding two tokens that others use to exchange them, paying fees to those who deposited. See `defi-basics.md`.

**Memo (destination tag).** Also called a tag, payment ID or comment. On some blockchains, a note added to a transfer that tells an exchange which customer a deposit belongs to. Missing it often means the deposit is not credited automatically.

**Mempool.** The waiting area of transactions not yet confirmed. A transaction with a low fee can wait there a long time when the network is busy.

**MiCA.** The European Union regulation on crypto-asset markets, under which platforms and stablecoin issuers must be authorised.

**Miniscript.** A structured way of writing Bitcoin scripts, such as "2 of 3 keys, or 1 key after a year", that wallets can analyse and sign.

**MPC (multi-party computation).** In wallets, a technique where several parties, each holding a piece of a key, sign together without the full key ever existing in one place. The blockchain sees a normal single signature. See `multisig.md`.

**Multisig.** A wallet that needs several independent keys to sign, for example 2 of 3.

**Nonce.** On Ethereum and similar blockchains, the number of each transaction of an account. A pending transaction blocks those with higher numbers until it is confirmed or replaced.

**Passkey.** A credential stored on a device and often synced through the device maker's account. Some wallets use it instead of a seed phrase.

**Passphrase (25th word).** An optional extra word or phrase combined with the seed phrase to create a different wallet.

**Permit.** An off-chain signed message that allows an application or address to spend tokens. Leaves no trace on the blockchain until it is used.

**PIN.** The code that unlocks a device. Not a backup, not a passphrase.

**Polyseed.** A 16-word seed format used by some Monero wallets, which includes the wallet's creation date. Not BIP39.

**Private key.** The secret that signs transactions. Derived from the seed phrase.

**PSBT (partially signed Bitcoin transaction).** A standard format (BIP174) for passing an unsigned or partly signed transaction between software and signing devices.

**Reproducible build.** A release that anyone can rebuild from the published source code and compare. Not an audit, and valid for one version only.

**Restore height.** On some blockchains (such as Monero), the block or date when a wallet was created, which helps a restored wallet find its funds.

**Secure element.** A chip designed to resist physical extraction of keys.

**Seed phrase (recovery phrase, mnemonic).** The list of words from which a wallet's keys are derived. Whoever has it controls the funds.

**Seed XOR.** A scheme that splits a BIP39 seed phrase into parts that must all be combined. Each part is itself a valid BIP39 phrase.

**Seedless wallet.** A wallet with no seed phrase for the user to write down, recovered through a passkey, a provider or guardians. See `custodial-and-recovery.md`.

**Self-custody.** Holding one's own keys, without an intermediary.

**Shamir's Secret Sharing.** A method to split a secret into shares, with a threshold of shares needed to rebuild it. Fewer shares than the threshold reveal nothing about the secret.

**Share (fragment).** One piece of a split secret.

**Signing device without memory (stateless).** A device that keeps nothing: the seed phrase is loaded at each use, often from a QR code.

**Slashing.** On some proof-of-stake blockchains, the destruction of part of the staked coins when a validator misbehaves. See `defi-basics.md`.

**SLIP39.** A standard for Shamir's Secret Sharing applied to wallet secrets, with shares of 20 or 33 words from its own list of 1,024 words.

**Smart contract wallet.** A wallet whose rules are a program on a blockchain, which can allow multisig, spending limits or social recovery.

**Social recovery.** A way to recover a smart contract wallet with the approval of designated guardians.

**SSKR.** A standard for sharded secret key recovery from the Blockchain Commons community, with shares as byte words or QR codes.

**Stablecoin.** A token designed to keep a fixed value, usually one US dollar or one euro, most often backed by reserves held by an issuer that can freeze tokens. See `defi-basics.md`.

**Staking.** Committing coins to help secure a proof-of-stake blockchain, in exchange for rewards. See `defi-basics.md`.

**Threshold.** The number of shares (or keys, in multisig, or key pieces, in MPC) required, written M of N.

**Threshold signature (TSS).** The main MPC technique used by wallets: any M of N key pieces produce one ordinary signature. See `multisig.md`.

**Timelock.** A condition that makes coins or a key usable only after a delay or a date. Used for timelocked recovery and inheritance.

**Watchtower.** On Lightning, a service that watches the blockchain and reacts if a peer tries to close a channel with an old state while the user's node is offline.

**Wallet map.** A document describing a person's wallets, backups and procedures, without any secret. See `wallet-map.md`.

**Watch-only wallet.** Software that shows balances and addresses from public keys, without being able to move funds.

**Wrapped token.** A token that stands for another one, issued by a bridge, a custodian or, for a native coin wrapped on its own blockchain, a contract. Worth something only while the original stays safe and redeemable. See `defi-basics.md`.

**Yield farming.** Moving funds between DeFi contracts, such as liquidity pools, to collect rewards. See `defi-basics.md`.
