# Fundamentals

Only what is needed to make good custody decisions. This is not a general course on crypto.

## What a seed phrase is

A seed phrase (also called recovery phrase or mnemonic) is a list of words, most often 12 or 24 (the standard also allows 15, 18 and 21), taken from a standard list of 2,048 words (BIP39). It is a human-readable form of a large random number. The last word includes a checksum, so a wallet can detect most typing errors.

From this single secret, the wallet derives every private key and every address it will ever use. Whoever has the seed phrase has full control of the funds, on any compatible wallet, anywhere in the world.

## What it is not

- **It is not a password.** A password can be reset. A seed phrase cannot. The only way to "change" it is to create a new wallet with a new seed phrase and move the funds to it.
- **It is not where the coins are.** Funds are recorded on the blockchain. The seed phrase only controls them.
- **The hardware wallet is not the coins either.** Losing the device while the seed phrase is safe means no loss: restore on a new device. Losing the seed phrase while the device works means you are one failure away from losing everything.

## Keys and addresses

- **Private key:** signs transactions. Secret. Derived from the seed phrase.
- **Address:** where funds are received. Public, can be shared.
- **Extended public key (xpub and similar):** lets software see every address and balance of an account. It cannot move funds, but it reveals your holdings and history. Share it only when there is a reason, such as an inventory for inheritance (see `wallet-map.md`).

## One seed phrase, several blockchains

The same seed phrase can control funds on several blockchains, through derivation paths: standard rules that tell the wallet which keys to generate for which chain and account.

Practical consequences:

- Restoring a seed phrase in another wallet may show an empty balance if that wallet uses a different derivation path. The funds are not lost, they are just not displayed. Always record which wallet was used.
- A balance shows only what sits in the wallet. Staked, lent or deposited funds may not appear in it (`defi-basics.md`).
- Not every wallet uses BIP39. Some have their own format (for example the Electrum seed format, or 25-word seed phrases on some blockchains). A seed phrase from one of these cannot be restored everywhere.

## What a wallet can hold

Several kinds of assets are recorded on blockchains. In a self-custody wallet, the same keys, and so the same seed phrase, control all of them: guarding the seed phrase protects them all, and losing it loses them all. But they do not behave the same way. This is about custody only, never about their value or whether to hold them (rule 8 in `SKILL.md`).

| Type | What it is | What it changes for custody |
|---|---|---|
| Coins | The asset of a blockchain itself: bitcoin on Bitcoin, ether on Ethereum, and others on their own blockchains | Each blockchain has its own addresses: sending a coin on the wrong network can lose it (`everyday-use.md`). Fees are paid in the coin. Bitcoin has no approvals that let an application spend funds later; on Ethereum and similar blockchains, approvals and signatures matter (`signing.md`) |
| Tokens | Assets created by a smart contract on a blockchain such as Ethereum: project tokens, receipt tokens from DeFi, wrapped tokens and others | Sending them needs a little of the blockchain's coin for fees. They may need to be added to the wallet's display. Anyone can create a token with any name: look-alike copies and tokens that appear on their own are common lures (`signing.md`). The same token can exist on several networks |
| Stablecoins | Tokens meant to keep a fixed value, usually one US dollar or one euro | Their value depends on an issuer, which can usually freeze them (`defi-basics.md`) |
| NFTs (non-fungible tokens) | Unique tokens, each one different, often standing for an image, a ticket, a membership or a game item | The token is on the blockchain, but the image or content it points to is often stored elsewhere and can disappear. One approval can give an application a whole collection (`signing.md`). Free NFTs that appear on their own are often lures to a draining site. Wallets do not always show them in the balance, so heirs need to know they exist (`wallet-map.md`) |

A hardware wallet protects tokens and NFTs as well as coins, as long as what is signed is read on its own screen.

## The optional passphrase

Some wallets allow an extra word or phrase on top of the seed phrase. It creates a completely different wallet: same 24 words, different passphrase, different funds. It protects against someone finding the seed phrase, but if the passphrase is forgotten, the funds are gone. Details in `passphrase.md`.

## No undo, no support line

- A confirmed transaction cannot be cancelled.
- There is no customer service that can recover a lost seed phrase. Anyone claiming they can is almost always a scam (see `incident-response.md`).
- Whoever holds the seed phrase controls the funds, whatever any contract or will says.

## Self-custody and custodial holding

- **Self-custody:** you hold the seed phrase. You carry the risks of loss and theft, and you need a plan for inheritance.
- **Custodial:** an exchange or app holds the keys. You carry the platform's risks (failure, freeze, hack), and heirs go through the platform's estate procedure.
- **ETFs and similar products:** you hold a financial security, not crypto. There is no seed phrase at all. Inheritance follows the rules for ordinary investments.

None of these is right for everyone. See the ladder in `SKILL.md`.

## Common misconceptions

| Misconception | Reality |
|---|---|
| "My crypto is on my hardware wallet." | It is on the blockchain. The device holds keys. |
| "If I lose my device, I lose my crypto." | Not if the seed phrase is safe. |
| "I can reset my seed phrase." | You can only create a new wallet and move funds. |
| "Cutting my 24 words into two halves is a safe way to split them." | It weakens security and loses everything if one half disappears. See `backups.md`. |
| "Wallet support asked for my seed phrase to fix a problem." | Always a scam. |
| "A photo on my phone is offline." | Phones sync photos to the cloud. |
| "Restoring showed zero balance, my funds are gone." | Often a different derivation path or a missing passphrase. |
