# Multisig

Multisig ("multi-signature") means funds can only move when several independent keys sign, for example 2 of 3. Each key has its own seed phrase, ideally on its own device, in its own place.

## Multisig vs splitting

They are often confused. They solve related problems in different ways.

| | Splitting (Shamir) | Multisig |
|---|---|---|
| What is shared out | Pieces of one seed phrase | Several complete, independent keys |
| Where the rule lives | In the backup only | On the blockchain itself |
| Full secret ever exists in one place | Yes, at reconstruction | No, never |
| Everyday use | Like a normal wallet | Several devices to sign each transaction |
| Recovery needs | Enough shares | Enough keys AND the wallet configuration |
| Availability | Any chain the seed phrase works on | Depends on the blockchain and the wallet software |

Splitting protects the backup. Multisig protects the funds themselves, including during everyday use.

## The configuration file: the forgotten piece

A multisig wallet is defined by its configuration (often called a wallet descriptor or output descriptor): the threshold, the public keys of every cosigner, and technical details. Without it, even with enough seed phrases, rebuilding the wallet can be very difficult.

- Back up the configuration, in several places. It is not a secret that moves funds, but it reveals the wallet's addresses and balance, so keep it private.
- Each seed phrase backup should be stored with a copy of the configuration, or with a note on where to find it.

## Different blockchains, different models

- On Bitcoin, multisig is built into the protocol and widely supported by wallet software and hardware wallets.
- On Ethereum and similar chains, multisig usually means a smart contract wallet: the rule lives in a contract deployed on one specific chain. It works differently, and moving between chains is not automatic.

Ask which blockchain the user is concerned with before going into details.

## Collaborative custody

Some services hold one key of a multisig (for example 2 of 3, with the user holding two). The user stays in control, and the service can help with recovery or inheritance. The trade-off: dependence on a company, identity checks, fees, and the service's jurisdiction. Present it as one option among others, never as the default.

## Inheritance features

Some setups can add a time condition: a recovery key becomes usable only after the coins have not been moved for a long period, or after a fixed date. Opening the wallet does not count: only moving the coins does. Useful for inheritance, but technically demanding, and the heirs must understand how to use it. Details in "Advanced".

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

### Smart contract multisig

On blockchains with smart contracts, a multisig is a contract deployed on one chain. Its rules can sometimes be changed by its owners, its security depends on the contract code, and the same address on another chain is not automatically the same wallet. Each signer must check what they sign on their own device (`signing.md`).
