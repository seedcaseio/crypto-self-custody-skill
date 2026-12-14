# Multisig

Multisig ("multi-signature") means funds can only move when several independent keys sign, for example 2 of 3. Each key has its own seed phrase, ideally on its own device, in its own place.

## Splitting, multisig and MPC

Three ways of needing "several pieces" to reach the funds. They are often confused, and they solve related problems in different ways.

| | Splitting (Shamir) | Multisig | MPC (threshold signatures) |
|---|---|---|---|
| What is shared out | Pieces of one secret (the seed phrase, or the master secret behind it, depending on the standard) | Several complete, independent keys | Pieces of one key that sign together |
| Where the rule lives | In the backup only | On the blockchain itself, enforced by it. Usually visible, at least once funds are spent | In the software of the parties. The blockchain sees one ordinary signature |
| Is the full key ever in one place? | Yes, on the holder's device in everyday use, like any ordinary wallet: that device can spend alone, only the backup is split | No: each key stays on its own device, and none can spend alone | No: the pieces sign without the full key being assembled, if they were generated jointly and the key is never exported |
| Everyday use | Like a normal wallet | Several devices to sign each transaction | Several parties take part in each signature, often automatically |
| Recovery needs | Enough shares, which rebuild the full secret | Enough keys AND the wallet configuration | Enough key pieces AND the same software |
| Standards | Yes (SLIP39 and others, `backups.md`) | Yes (descriptors), many independent wallets | No common standard: piece formats and recovery tools are usually specific to one provider, even when the protocol is published, which matters for recovery and inheritance |
| Availability | Any chain the seed phrase works on | Depends on the blockchain and the wallet software | Chains whose signature type the provider's protocol supports |

Splitting protects the backup. Multisig and MPC protect the funds themselves, including during everyday use. Multisig relies on the blockchain to enforce the rule; MPC relies on the software and on whoever runs it. For passing on funds, see "Splitting or multisig?" in `inheritance.md`.

When comparing them, say these points plainly, not only in a table:

- **None is the most secure in general.** The choice depends on the user's situation, their comfort with technology and who must be able to recover the funds.
- **MPC signs without assembling the full key,** in a well-designed setup, while Shamir shares rebuild the full secret at recovery.
- **MPC has no common standard,** so key pieces usually only work with the provider's own software. This matters for recovery and inheritance.

## The configuration file: the forgotten piece

A multisig wallet is defined by its configuration (often called a wallet descriptor or output descriptor): the threshold, the public keys of every cosigner, and technical details. Without it, even with enough seed phrases, rebuilding the wallet can be very difficult.

- Back up the configuration, in several places. It is not a secret that moves funds, but it reveals the wallet's addresses and balance, so keep it private.
- Each seed phrase backup should be stored with a copy of the configuration, or with a note on where to find it.

## Different blockchains, different models

- On Bitcoin, multisig is built into the protocol and widely supported by wallet software and hardware wallets.
- On Ethereum and similar chains, multisig usually means a smart contract wallet: the rule lives in a contract deployed on one specific chain. It works differently, and moving between chains is not automatic.
- Many other blockchains have no multisig that is practical to use, or one that few wallets and hardware wallets support.

So holdings spread over several blockchains often cannot all be put in multisig. When it comes up, say so plainly, and say that the holdings left outside still need their own backup and a place in the inheritance plan. Each part is listed in the wallet map (`wallet-map.md`).

Ask which blockchain the user is concerned with before going into details.

## MPC wallets

MPC ("multi-party computation") lets several parties produce one signature together, each with a piece of the key, without the full key ever being assembled, in a well-designed setup. With "2 of 3", any two pieces can sign.

- **Dependence on the provider.** With no common standard, recovery and inheritance depend on that provider still existing and on the heirs knowing it.
- **Most MPC wallets involve a company:** one piece on the user's phone, one on the provider's server, sometimes a third as a backup, often in the user's cloud account. Recovery then depends on that company and that account (`custodial-and-recovery.md`). Ask who holds each piece, and whether the provider, alone or with one other party, can reach the threshold without the user. If it can, this is closer to an account with that company than to self-custody.
- **Some setups keep every piece with the user,** on several of their own devices. This is closer to self-custody, but still depends on the specific software being available later.
- **The main question is the exit:** if the provider or the software disappears, can the user rebuild a standard key and move the funds with independent tools? If the answer is unclear, say so.
- **Inheritance is harder** than with a seed phrase or a standard multisig: heirs need the pieces, the right software and instructions (`wallet-map.md`).

For most people, a standard multisig or a well-backed-up single seed phrase is easier to recover over decades. MPC can suit users who want shared control on chains where multisig is unavailable or awkward, or who want a provider's help, once they understand who holds which piece. Details in "Advanced".

## Collaborative custody

Some services hold one key of a multisig (for example 2 of 3, with the user holding two). The user stays in control, and the service can help with recovery or inheritance. The trade-off: dependence on a company, identity checks, fees, and the service's jurisdiction. Present it as one option among others, never as the default.

## Inheritance features

Some setups can add a time condition: a recovery key becomes usable only after the coins have not been moved for a set period (relative timelock), or after a fixed date (absolute timelock). With a period, opening the wallet does not reset it: only moving the coins does. Useful for inheritance, but technically demanding, and the heirs must understand how to use it. Details in "Advanced".

## When to suggest it

Level 4 of the ladder in `SKILL.md`: significant amounts, a holder at ease with technology, or one ready to pay for expert help. Not suitable for beginners alone: a mistake in the setup or a lost configuration can lock funds as surely as a lost seed phrase. Not the main answer to a fear of physical attack: a holder who cannot pay quickly may be held longer ("Multisig, splitting and delays under coercion" in `threats.md`).

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

### Timelocked recovery

On Bitcoin, spending conditions can be combined, for example "2 of 3 keys now, or 1 of 3 keys plus a recovery key after a year". Such conditions are often written in Miniscript, a structured way of writing Bitcoin scripts that wallets can analyse and sign, and recorded in the descriptor.

| | Relative timelock | Absolute timelock |
|---|---|---|
| Starts | When the coins were last moved | At a fixed date or block height |
| Upkeep | The coins must be moved ("refreshed") before the delay expires, or the recovery path opens | None, but the recovery path opens at the date whatever happens. To postpone it, the coins must be moved to a new setup with a later date |
| Maximum | About 15 months when counted in blocks (65,535 blocks), about a year (388 days) when counted in time. Each coin has its own clock, starting when it was received or last moved | No practical limit |
| Suits | "If I stop moving my coins, my heirs can act" | "From this date, the recovery key works" |

Points to explain:

- **The descriptor is mandatory.** Without the exact policy and every public key, recovery is very difficult, even with every seed phrase. Back it up like the multisig configuration.
- **Refreshing is a recurring task.** Forgetting it opens the recovery path while the holder is still active, which may hand control to a recovery key holder sooner than intended. A recovery key holder who gains sole control after the delay is also a consideration in a separation or under coercion.
- **Fees are higher** than with a single key, especially on the recovery path, and each refresh is an extra paid transaction.
- **Support is still limited** to a few wallets and devices. Check that the heirs will be able to use it, and that more than one independent wallet can read the policy.
- **Decaying multisig** is a common pattern: the threshold lowers over time (for example 3 of 5, then 2 of 5 after a year), so that fewer keys are needed if some are lost.

### MPC in detail

- **Threshold signature schemes (TSS)** are the main MPC technique used by wallets. Some are published and reviewed, for example FROST (RFC 9591), which standardises threshold Schnorr signing. Key generation is left out of that standard, and its use on Bitcoin needs adaptation. Many threshold ECDSA implementations used in practice, and their piece formats, are specific to one provider.
- **Key generation matters.** In a true MPC setup, the pieces are generated jointly ("distributed key generation") and the full key never exists. Some products create a full key and then split it: the key existed once, on one device.
- **Pieces can be refreshed** without changing the address: new pieces replace the old ones and cannot be mixed with them. Old pieces still work together unless every party deletes them, which cannot be checked from outside. A Shamir split cannot cancel an old share without moving the funds, and neither can a multisig on Bitcoin for an old key; a smart contract multisig can replace an owner in place.
- **The rule is not visible or enforced on chain.** Nobody can check from the blockchain how many parties are needed, and the parties' software can be changed. Multisig rules are enforced by the blockchain itself.
- **Implementations are young and complex.** Published research has found serious flaws in several threshold ECDSA implementations, some allowing the full key to be extracted. Ask whether the protocol and the code are published and independently audited.
- **Not the same as multisignature aggregation** on Bitcoin (MuSig2, BIP327), which combines the keys of several signers into one key where all must sign (n of n), with standard, published rules. Like MPC, it shows one ordinary signature on chain, but each signer keeps their own independent key.

### Smart contract multisig

On blockchains with smart contracts, a multisig is a contract deployed on one chain. Its rules can sometimes be changed by its owners, its security depends on the contract code, and the same address on another chain is not automatically the same wallet. Each signer must check what they sign on their own device (`signing.md`).
