# Lightning

Lightning is a payment network built on top of Bitcoin, for fast and cheap payments. Its backups work differently from an ordinary wallet: **the seed phrase alone may not recover the funds**.

Ask first which kind of Lightning wallet the user has.

## Three kinds of Lightning wallets

| Kind | Who holds the keys | What the backup is |
|---|---|---|
| Custodial Lightning wallet | A company | No seed phrase for the user. Same trade-offs as an exchange (`custodial-and-recovery.md`) |
| Self-custodial mobile wallet | The user, with a service provider that opens and manages channels | A seed phrase, plus channel information that many such wallets back up automatically in encrypted form, to the phone's cloud account or the provider's server |
| Own Lightning node | The user | A seed phrase (sometimes in a format that is not BIP39, see `backups.md`), plus a channel backup file to update when channels change |

## Why the seed phrase is not enough

Funds on Lightning sit in channels: shared Bitcoin outputs between the user and other nodes. The seed phrase recreates the keys, but not the current state of each channel.

- **A channel backup file** (often called a static channel backup) lets a restored wallet ask each peer to close its channel. The user's share then returns to an ordinary Bitcoin address the seed phrase controls, after a delay.
- **This depends on the peers**: they must still exist, be online, and cooperate. Funds in a channel whose peer never comes back may stay locked for a long time, or be lost.
- **Never restore an old copy of a node's full channel database.** Old channel states are treated as an attempt to cheat, and the peer can take all the funds in that channel. Only the dedicated channel backup file is safe to use for recovery.

## Good practice

- **Keep savings on-chain.** Lightning is best for spending amounts. Large amounts belong in an ordinary wallet with a durable backup.
- **Know where the channel backup lives.** For mobile wallets, often the cloud account linked to the phone or the provider's server; restore in the same app with access to the same account; for a node, a file to copy off the machine after every channel change.
- **Record it in the wallet map**: which Lightning wallet or node software, where the channel backup is, and which service provider is involved (`wallet-map.md`).
- **For inheritance**, a Lightning balance is fragile: it depends on software, peers and a backup that heirs may not find. Keep it small, or plan for the holder to move it on-chain regularly.

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

- After a recovery through the channel backup, funds return on-chain only once each peer has closed the channel, which can take from hours to days, or longer if a peer is offline. Closing costs on-chain fees, so small balances shrink.
- Channel backup files are usually encrypted with a key derived from the seed phrase. They are private, but not secrets in the sense of the seed phrase: losing one is less severe than exposing the seed phrase.
- Before migrating node software or hardware, close channels cooperatively when possible, rather than relying on a backup.
- Watchtowers are services that watch the blockchain on the user's behalf and react if a peer tries to close a channel with an old state while the user's node is offline.
