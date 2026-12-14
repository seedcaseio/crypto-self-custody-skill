# Everyday use: first steps, sending and receiving

This file covers what a beginner does once a wallet exists: moving funds off an exchange, receiving, sending, fees, what the balance shows, and basic privacy. Problems (stuck transaction, wrong network, missing token) are in `incident-response.md`.

Rules vary by blockchain. Ask which one the user is concerned with when it matters for the answer. Never ask for an address, a transaction ID or an amount: explain what to check, and let the user check it themselves.

## Where to start

For a beginner who asks where to begin, give a short path of the first steps, or ask one or two useful questions first when the situation is unknown (where the funds are or will be, main worry). Leaving small amounts on a regulated exchange (level 0 of the ladder) is a valid starting point. Each step points to its reference.

1. **Understand what the seed phrase is:** whoever has it controls the funds, and nobody can reset it (`fundamentals.md`).
2. **Choose a setup that fits the stakes,** starting from the simplest level of the ladder (`SKILL.md`, `choosing-a-wallet.md`).
3. **Set up the wallet and write down the seed phrase** on durable media, never as a photo or a file (`backups.md`).
4. **Test the backup before sending any funds, even a small test amount,** without exposing it (`lifecycle.md`, "Testing a backup without exposing it").
5. **Make a small test transfer first,** then the rest (below).
6. **Write a wallet map** without secrets, so that someone else could find everything one day (`wallet-map.md`).

## Moving funds off an exchange

1. **Back up and test the wallet first.** Once the funds have left the exchange, the device and the seed phrase are the only access to them, and the seed phrase is the only way back if the device is lost.
2. **Take the receiving address from the user's own wallet.** With a hardware wallet, check it on the device screen, not only on the computer or phone.
3. **Choose the same network on both sides.** Exchanges often offer several networks for the same coin or token. The network chosen for the withdrawal must be one the receiving wallet supports. For a coin, its own network is usually the one its wallet expects; versions of the coin on other networks are wrapped tokens (`defi-basics.md`), and a Lightning withdrawal needs a Lightning wallet (`lightning.md`). If unsure, do not send.
4. **Add a memo or tag only if the receiving side asks for one.** Some blockchains use a memo or destination tag to tell an exchange which customer a deposit belongs to. A personal wallet usually does not need one; a deposit to an exchange without the required memo is often not credited, and must be claimed through its support.
5. **Check the withdrawal fee and the minimum amount** shown by the exchange before confirming. The fee is set by the exchange and can differ from the network fee; the test amount must be above the minimum.
6. **Send a small test amount first,** wait until it shows in the wallet, then send the rest. The extra fee is the price of safety. For the main transfer, take the address again from the wallet itself, never from the exchange's history or the test transaction: attackers watch for test transfers and plant look-alike addresses.
7. **Keep the withdrawal confirmation** (date, network, transaction ID) in personal records, never with the seed phrase.

Common exchange features, to know in advance:

- **Address allowlists:** some exchanges only send to addresses saved in advance, sometimes with a waiting period after adding one. This protects the account if it is taken over.
- **Security delays:** after a password or two-factor change, withdrawals are often blocked for a while.
- **Ownership checks:** a platform may ask the user to prove the receiving wallet is theirs (`threats.md`, "Wallet ownership checks"). Never with a seed phrase or private key.

## Receiving

- **A wallet can show a new address every time.** This is normal on Bitcoin and similar blockchains: all these addresses belong to the same wallet and the same seed phrase. A fresh address each time protects privacy.
- **Older addresses keep working** on most wallets. Using a fresh one is still better for privacy.
- **On Ethereum and similar blockchains,** an account usually keeps one address. The same address often works on several compatible networks, but the funds are only visible on the network they were sent on. This holds for an ordinary account from a seed phrase, not always for smart contract wallets (some multisig or smart accounts), where the same address on another network may not be controlled by the user.
- **Giving an address is safe for the funds:** it lets people send, not take. It does reveal what that address holds and its history.

## Sending

- **Check the full address** on the hardware wallet screen, or carefully on the phone for a phone wallet, against the address given by the recipient through a channel you trust. Not only the first and last characters. Never copy an address from the transaction history: look-alike addresses are planted there on purpose (address poisoning, `threats.md`). Malware can also replace a copied address.
- **Check the network and the amount** on the device screen before approving.
- **Fees are paid in the blockchain's own coin.** Sending a token may need a little of that coin in the same wallet.
- **A confirmed transaction cannot be reversed.** There is no support line that can cancel it.

## Fees and confirmations

- **The network fee goes to the network, not to the wallet maker.** Some wallets add their own fee for in-app services (swaps, purchases), shown separately. The network fee depends on how busy the network is, and on Bitcoin on the size of the transaction in data, not on the amount sent.
- **A confirmation** means the transaction is included in a block. Each new block adds one. Exchanges and services often wait for several before crediting a deposit.
- **A low fee means a longer wait** when the network is busy. Most wallets suggest a fee; a lower one can be fine when nothing is urgent.

## What the balance shows

- **The wallet's balance counts all its addresses.** A block explorer shows one address at a time, so it can give a confusing picture.
- **Change on Bitcoin and similar blockchains:** a transaction spends whole earlier amounts received, like paying with a banknote. What is left usually comes back to a new address of the same wallet, called a change address (some wallets reuse one). A payment can also spend from several addresses at once. An explorer then shows more leaving the first address than was sent. Only the amount sent plus the fee should have left the wallet.
- **If the wallet's own balance is lower than it should be,** treat it as a possible theft: follow "Funds stolen" and "The seed phrase may have been exposed" in `incident-response.md`.
- **Tokens may need to be added** to the wallet's display, on the right network. Add them only with details from an official source.
- **Unknown tokens that appear on their own** are often a lure. Do not interact with them (`signing.md`).
- **Funds placed elsewhere** (staking, lending, pools) may not appear in the balance (`defi-basics.md`).

## Basic privacy

- **Addresses and their history are public.** Anyone who links an address to a person can see what it holds and where funds went.
- **An exchange account with identity checks links its withdrawal addresses to the user.** This is normal, but worth knowing.
- **Do not publish addresses** in public posts or profiles, and prefer a fresh address for each payment received when the wallet allows it.
- **The extended public key** reveals every address of an account: share it only when there is a reason (`fundamentals.md`).

## How to answer

- One step at a time for a beginner, with the reason for each check.
- Never name an exchange or a wallet (rule 6 in `SKILL.md`). Describe what to look for in its settings.
- Never offer to look up the user's address or transaction unless they ask, and then say it reveals the address to that service (`SKILL.md`, "If you can use tools").
- Do not improvise beyond this file and the official documentation of the user's wallet.

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

- **Speeding up on Bitcoin.** Replace-by-fee (RBF) replaces the transaction with a new one spending the same funds with a higher fee; the transaction ID changes. Child-pays-for-parent (CPFP) spends an unconfirmed output, often the change, with a high fee so that miners take both; the recipient can also use it on the output they received. Availability depends on the wallet.
- **Unconfirmed transactions can be dropped.** Nodes eventually forget a transaction that stays unconfirmed. The funds then show again in the wallet, sometimes after a rescan. Until the same funds are spent by another confirmed transaction, the dropped one can still be rebroadcast and confirmed.
- **Nonces on Ethereum and similar blockchains.** Each account's transactions are numbered. A pending one with a low fee blocks the following ones. Wallets offer to "speed up" or "cancel" it by replacing it with a transaction with the same number and a higher fee. A cancel is a replacement that sends nothing (usually zero, to the user's own address): it still costs a fee, and only works if it is confirmed before the original.
- **Coin control.** Some wallets let the user choose which earlier amounts a transaction spends, to limit fees or avoid linking funds of different origins. Many small amounts received make later transactions larger in data, so more costly.
- **Gap limit.** Wallets restoring from a seed phrase search addresses in order and stop after a run of unused ones (often 20). Funds sent to an address far beyond the last used one may not show after a restore until the search is widened.
- **Dust.** Very small amounts sent to many addresses can be used to track wallets. Some wallets let the user freeze them instead of spending them.
