# DeFi and stablecoins: what changes for custody

DeFi ("decentralised finance") means using programs on a blockchain, called smart contracts, to do what an intermediary would otherwise do: lend, borrow, exchange, or earn rewards. Stablecoins are tokens designed to keep a stable value, usually one US dollar or one euro.

This file explains what these uses are and what they change for custody: who controls the funds, what can go wrong, and what heirs need to know. It never says whether to use them, never compares returns, and never names a protocol, platform or stablecoin. That is investment advice, out of scope (rule 8 in `SKILL.md`).

Ask which blockchain the user is concerned with when it matters for the answer. Most DeFi runs on blockchains with smart contracts (Ethereum and similar). Bitcoin itself has little of it.

## The question that matters: who controls the funds?

A seed phrase protects the wallet. Once funds are deposited into a platform or a smart contract, the seed phrase no longer protects them on its own.

| Where the funds are | Who can move them | What the seed phrase still protects |
|---|---|---|
| In the user's own wallet | The user, and any application they approved (`signing.md`) | Everything, except tokens an issuer can freeze |
| In a smart contract, through the user's wallet | The contract's rules, and sometimes its administrators | The right to withdraw, if the contract works as promised |
| On a platform or exchange ("earn", "staking" or "savings" products) | The platform | Nothing: this is custodial (`custodial-and-recovery.md`) |

DeFi positions often do not appear in the wallet's balance: the wallet may show only a receipt token, or nothing at all. Heirs who only look at the balance can miss them. Record each position in the wallet map (`wallet-map.md`; see also `fundamentals.md`).

## Common uses

| Use | What it is | Who controls the funds | What can go wrong | What heirs need |
|---|---|---|---|---|
| Staking | On some blockchains, coins are committed to help secure the network, in exchange for rewards that vary and are not guaranteed. Depending on the blockchain, the coins stay in the user's wallet (delegation) or are locked in a contract or a special account | The user, if staking from their own wallet. The platform, if staking through it | Coins often locked, from days to several weeks or more depending on the blockchain and on queues; some have no lock. Penalties on some blockchains if the operator misbehaves, and delegation can share that risk, depending on the blockchain. On a platform, its failure | Which blockchain, which wallet, where it is staked, and how to unstake |
| Liquid staking | Coins are deposited into a protocol, which stakes them and gives back a token that represents them | The protocol's contract | The token can be worth less than the coins it represents; contract flaws; the validators' penalties, passed on to holders | The token is not the coins: they must be redeemed through the protocol |
| Lending | Tokens are lent to borrowers through a contract or a platform, for interest | The contract, or the platform | Contract flaws or hacks; withdrawals blocked while all deposits are lent out; on a platform, its failure (several lending platforms have failed and frozen withdrawals) | Where the deposit is and how to withdraw it |
| Borrowing | Tokens are borrowed against other tokens deposited as security (collateral) | The contract holds the collateral | If the collateral loses value, or the borrowed token rises, the collateral is sold automatically ("liquidation"), with a penalty | That a loan exists, and its collateral |
| Liquidity pools and yield farming | Tokens, usually two, are deposited into a pool used by others to exchange them, for a share of fees or reward tokens. "Yield farming" means moving funds between such pools for rewards | The pool's contract | When prices move, the deposit can end up worth less than simply holding the tokens; reward tokens can lose their value; contract flaws; fake tokens whose creators drain the pool | Which pools, on which blockchain, and how to withdraw |
| Bridges and wrapped tokens | Blockchains cannot read each other directly. A bridge moves a token to another blockchain, often by locking the original on one side and issuing a copy (a "wrapped" token) on the other. A wrapped token may also be issued by a custodian; a native coin wrapped on its own blockchain is redeemed through a contract | The bridge or custodian holds the originals | The copy is only worth something while the originals stay safe and redeemable. Bridges have suffered some of the largest hacks in crypto | Which blockchain the copy is on, that it is a copy, and how to redeem it |

## Stablecoins

A stablecoin is a token meant to stay at a fixed value, usually one US dollar or one euro. People use it to keep a stable amount on a blockchain, to pay, or to move value between platforms.

It is held like any other token, in a wallet protected by its seed phrase. But its value and its availability depend on more than the seed phrase:

- **Most stablecoins depend on a company (the issuer).** It holds reserves (cash, government bonds) and promises to exchange each token for one dollar or one euro, usually only for its verified customers; others sell the token on a market. The value depends on the issuer, its reserves and the banks holding them.
- **The issuer can usually freeze tokens.** Most issuers can block the tokens at a given address, for example on a court order or after a hack. A stablecoin in self-custody can still be frozen by its issuer.
- **The price can slip.** A stablecoin can fall below its target, briefly or for good, if confidence in the issuer or its mechanism is lost. Some have collapsed entirely.
- **Not a bank deposit.** There is generally no deposit guarantee. Some regions regulate issuers: in the European Union, MiCA gives holders a right of redemption from the issuer, but not every stablecoin is covered. Regulation reduces risks without removing them.

Practical points for beginners:

- **The same stablecoin exists on several blockchains.** Sending it on a network that the receiving wallet or platform does not support can lose it. Check the network on both sides before sending, and send a small test amount first.
- **Fees are usually paid in the blockchain's own coin, not in the stablecoin.** A wallet holding only stablecoins may be unable to send them until it also holds a little of that coin.
- **Heirs need to know** which stablecoin, on which blockchain, in which wallet.

## Warning signs

- **Guaranteed, fixed, daily or "risk-free" returns,** or returns that seem too good to be true. The most common sign of a scam (`threats.md`). Advise not to send anything, and to check whether the platform is authorised with the financial regulator.
- **"Bitcoin staking" or "earn" offers.** Some are real products, others are scams: check the other signs in this list first. Even when the product is real, the name "staking" is misleading: Bitcoin has no staking of its own, because the network is secured by mining. Such an offer can be a loan to a platform, a wrapped token on another blockchain, or bitcoin locked for a time under the rules of another protocol. Ask who controls the bitcoin meanwhile, how and when it comes back, and what happens if the company or protocol fails.
- **"Staking" by sending funds to an address.** Sending coins to someone else's address is not staking: it is giving them away.
- **Any request for a seed phrase** to "connect", "validate", "sync" or "unlock rewards". Always a scam.
- **Paying to withdraw.** Fees or taxes demanded before a withdrawal mean the funds are probably already lost (`threats.md`).
- **Pressure and links in messages.** Reach applications through bookmarks, never through ads or messages (`signing.md`).

## Habits

- **Keep the savings wallet separate from applications.** Use a separate wallet, with its own seed phrase, for applications. The savings wallet never connects to them (`signing.md`).
- **The wallet that made a deposit is the only way to withdraw it.** Back it up and protect it in proportion to what it controls.
- **Know how to get out before going in:** how to withdraw, how long it takes, and what it costs.
- **Read what is signed,** limit approvals and revoke them when no longer needed (`signing.md`).
- **Record every position in the wallet map,** without secrets: blockchain, wallet, where the funds are deposited, how to withdraw (`wallet-map.md`).

## How to answer

- Explain one use at a time to a beginner, in plain words, and always say who controls the funds.
- Never say whether the user should use DeFi or a stablecoin, not even as a soft verdict ("it can be reasonable", "it makes sense if..."), never give typical return levels, never compare returns, and never name a protocol, platform or stablecoin yourself. If the user names one, assess it with `evaluating-tools.md`, say what you do not know about it, and point to its official documentation and independent audits, reached through its official website.
- Do not improvise beyond this file. Rules change by blockchain and by protocol.

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

- **Slashing.** On some proof-of-stake blockchains, part of the staked coins is destroyed if the validator misbehaves or goes offline in certain ways. Depending on the blockchain, delegating to a validator can share that risk.
- **Unbonding.** Unstaking often takes a fixed period, during which the coins earn nothing, cannot move, and on some blockchains can still be penalised.
- **Admin keys and upgradable contracts.** Many contracts can be changed or paused by their team or a governance vote. A contract's safety depends on who holds those powers, and on whether changes are delayed long enough for users to leave.
- **Oracles.** Contracts that rely on prices read them from outside sources. A manipulated or faulty price can trigger wrong liquidations or let attackers drain a protocol.
- **Bridge models.** Some bridges rely on a group of operators holding keys, others on contracts that verify the other blockchain's proofs, others on a single custodian. Who can release the originals decides what can go wrong.
- **Restaking.** Staked coins, or liquid staking tokens, reused to secure other services. Each extra service adds rewards, but also its own penalties and contract risks.
- **Types of stablecoins.** Backed by reserves held by an issuer (most common, freezable); backed by other crypto locked in contracts, with more collateral than issued (exposed to liquidations and contract flaws, and often partly backed by freezable stablecoins); backed by offsetting positions on derivatives markets (exposed to those markets and to the platforms holding the positions); or held at their value by an algorithm alone (several have collapsed).
- **Audits.** An audit lowers the risk of known kinds of flaws in the audited version. It does not prove a contract is safe, and does not cover later changes.
