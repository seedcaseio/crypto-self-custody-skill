# Passphrase

Also called "25th word", "13th word" or "BIP39 passphrase". Not the same thing as the device PIN.

## What it does

The passphrase is combined with the seed phrase to produce the wallet. Same seed phrase, different passphrase, completely different wallet with different addresses. There is no "wrong" passphrase: every passphrase opens a valid wallet, empty or not.

## What it protects against

- Someone who finds or steals the seed phrase alone cannot reach the funds, if the passphrase is long and random.
- With a passphrase, the seed phrase without passphrase can hold some funds as a decoy wallet, for situations of coercion. This is harm reduction, not protection. An empty or implausibly small decoy may not convince an attacker, especially one who knows, from public posts, leaked customer data or exchange records, roughly what the holder owns. Personal safety always comes before funds. A separate decoy wallet is the simpler alternative: see "Decoy wallet" in `threats.md`.

## What it does not protect against

- A weak passphrase. Whoever has the seed phrase can try passphrases offline, as many as they want: a single word, a name, a date or a known quote can be found.
- A stolen or exposed seed phrase, for good. Even a strong passphrase only buys time: move the funds to a new seed phrase (`incident-response.md`).
- Malware or a compromised device at the moment the passphrase is typed.
- Someone who finds both the seed phrase and the passphrase together.

## The main risk: forgetting it

- There is no checksum. A typo, a missing space or a different capital letter opens another, empty wallet, with no error message.
- If the passphrase is lost, the funds are lost. No one can recover it.
- Heirs need it. A passphrase known only to the holder makes inheritance impossible.

## Good practice

- **Back it up, separately from the seed phrase.** Not in the same envelope, not in the same place. Otherwise it adds nothing.
- **Write it exactly**, with capitals, spaces and special characters as typed.
- **Choose something long rather than complex.** At least six random words, picked by the user themselves (for example with dice and a word list), are easier to write down correctly than a short string of symbols. Never suggest passphrase words: rule 2 of `SKILL.md` applies. Avoid personal information (birthdays, names, addresses).
- **Note its existence in the wallet map** (`wallet-map.md`), without the passphrase itself and without where it is kept: that goes in a separate note, or is known only to the professional.
- **Test it**: after setting it up, check that the expected wallet (with its known first receiving address) opens with the written copy.
- **Check wallet support.** Most hardware wallets and many software wallets support it, but not all, and not always in the same way.

## When to suggest it

Level 2b of the ladder in `SKILL.md`: for someone at ease with technology, with a single holder, who wants protection against theft of the backup without splitting it. Not suitable for someone who already struggles to keep track of one backup.
