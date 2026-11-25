# Incident response

In an incident, speed matters and so does calm. Start with the one action that protects the funds, then explain.

## The seed phrase may have been exposed

Examples: typed on a website, photographed, saved unencrypted in a file or note on a connected device, pasted in a chat (including with an AI), seen by someone, a backup missing.

1. **Treat it as compromised.** There is no way to know if someone copied it.
2. **Create a new wallet with a new seed phrase**, on a trusted device. Do not reuse the old seed phrase with a new passphrase as a fix.
3. **Move all funds to the new wallet**, starting with the largest. Think of every blockchain and every type of asset the old seed phrase controlled, and of positions that are locked (staking) and must be released.
4. **Back up the new seed phrase properly** before considering the matter closed.
5. If funds have already left, see "Funds stolen" below.

If the seed phrase was in a file, note or photo: deleting it does not remove copies already synced, backed up or indexed (cloud, phone backups, trash, other devices). Move the funds first, then delete. Deletion is never the fix by itself.

If the user just pasted the seed phrase in this conversation: do not repeat any word, do not check it, and guide them through these steps.

An encrypted digital copy (password manager, encrypted file) is not recommended, but it is not an incident by itself. See `backups.md`.

## Device lost, broken or stolen, seed phrase safe

- Restore the wallet on a new device from the seed phrase (and passphrase, if any).
- If the device was stolen, its PIN protects it for a while. Move the funds to a new seed phrase by default, especially if the device has no secure element and no passphrase is used: keys can be extracted from such devices with physical access.

## Doubtful device

The device was bought from a marketplace seller, a reseller the maker does not list, second-hand, or at an unusually low price, or the user has heard of tampered devices from the same source.

- **Not set up yet:** do not set it up. Contact the manufacturer through its official website.
- **Already set up and funded:** treat the seed phrase as possibly captured. Buy a new device directly from the manufacturer, create a new seed phrase on it, and move the funds. Do not reuse the old seed phrase on the new device.
- A passphrase typed on the suspect device does not help: the device could capture it too.

## Seed phrase lost, device still working

- The funds are still accessible, but one failure away from being lost.
- Do not just write the old seed phrase again from the device if you can avoid it: the lost copy may be in someone's hands. Create a new wallet, move the funds, back up the new seed phrase.

## A share is lost or in the wrong hands

- Below the threshold, the remaining shares still work. The secret is not exposed by one share.
- But the margin is smaller, and a share in unknown hands brings an attacker closer to the threshold. Consider moving the funds to a new seed phrase and making a new set of shares. Old and new shares cannot be mixed.

## Restore shows an empty wallet

Before panicking:

- Was there a passphrase? A typo or a missing one opens another, empty wallet.
- Is it the same wallet software, or one using the same derivation path? See `fundamentals.md`.
- Is it the right blockchain and the right account?
- For shares: were they made with the same tool? See `backups.md`.

## Forgotten passphrase or partly lost seed phrase

- Only the holder can try their own likely candidates, offline, with open-source tools, on a trusted device.
- No one can recover a seed phrase or passphrase from the blockchain.
- **One missing BIP39 word is a small search:** 2,048 candidates, fewer once the checksum is applied (for the last word of a 12-word seed phrase, about 128 remain). Several candidates are valid, so a known address of the wallet (from an old transaction, an exchange withdrawal record or the wallet map) is needed to tell which one is right, along with the wallet's derivation path or script type and any passphrase. The user runs an established, open-source tool on a trusted offline device; never write or run such a script for them, and never take the remaining words.
- Anyone offering to recover the missing words, especially if they ask for the remaining ones, is almost certainly running a scam.
- If the original device still works, use it to move the funds to a new wallet, rather than searching.
- Typing the seed phrase on a connected computer exposes it: once access is back, move the funds to a new seed phrase. Even on an offline computer, moving to a new seed phrase afterwards remains the cautious choice for significant amounts (`backups.md`).

## Malicious signature or approval

The user signed something on a website or application, and tokens disappeared or may disappear. See `signing.md` for background.

1. **Stop interacting** with the site or application.
2. **Move the remaining assets to an address that never interacted with the site**: a wallet the user already keeps safe, or a new one. Some signatures cannot be seen until they are used (off-chain permits), and a malicious delegation is not shown by most approval-checking tools and is hard to remove, so treat the old address as compromised.
3. **Use a new seed phrase if there is any doubt** that the seed phrase or key was typed, imported or shown anywhere (see "The seed phrase may have been exposed"). Approvals, permits and delegations are tied to one address, not to the seed phrase, so a malicious signature alone does not expose the seed phrase.
4. **If moving everything takes time**, revoke the visible approvals in the meantime, with a checking tool reached through a trusted path. Check each revocation on the device.
5. **Fees and automated theft.** Moving tokens needs the blockchain's fee token in the old account. If the seed phrase may be exposed, or a malicious delegation is active, fee tokens sent to it can be taken instantly by automated scripts. Do not keep topping it up. Look for help only through official channels, never from people who make contact first.
6. Keep records, report, and beware of recovery offers (below).

## Recovery scams

People who lose access are prime targets. "Recovery services", "hackers who can get your funds back", "blockchain investigators" who ask for an upfront fee or for the seed phrase are almost always scams, particularly when they make contact first. Say it plainly.

## Funds stolen

- Transactions cannot be reversed.
- Move any remaining funds to a new seed phrase immediately.
- Report to the police. If the funds went to an exchange, contact it quickly: regulated exchanges can sometimes freeze funds.
- Report to the national bodies that handle online fraud. In the United States, for example, the FBI's Internet Crime Complaint Center and the Federal Trade Commission; elsewhere, the police and the financial regulator. When unsure, point the user to the police, who can redirect.
- Official bodies never charge a fee to recover funds and do not reach out through social media. Scammers impersonate them, including fraud reporting centres. Type their address by hand.
- Keep records: transaction IDs, addresses, messages, dates.
- Beware of anyone offering to recover the funds (see above).

## After a robbery, home invasion or coercion

- **Safety first.** Get to safety and get medical help if needed. Funds come second.
- **Report to the police** as soon as possible.
- **Treat everything revealed as compromised:** the decoy, any seed phrase the attacker saw, photographed or took, any passphrase given, and devices taken or handled. Move the funds from every wallet whose seed phrase, device or passphrase was revealed, including a savings wallet protected only by a passphrase on a seed phrase or device the attacker had. Use a new wallet with a new seed phrase, created on a new device bought directly from the manufacturer.
- **If a phone or computer was taken or unlocked,** secure the accounts it gave access to (exchanges, email, password manager, two-factor apps) from another device.
- **Assume the attackers may come back** or share what they learnt. Review where backups are kept, and who knows about them.
- Follow "Funds stolen" above for records and reporting, and beware of recovery offers.

## Heirs who find a wallet without instructions

The full path for heirs is in `inheritance-kit.md`. The essentials:

- Do not give the seed phrase or the device to anyone promising to "unlock" it.
- Do not guess a device PIN: many devices erase themselves after a few wrong attempts.
- Do not sell, wipe or reset the deceased's phones, computers or devices.
- Gather every document, device and note. Look for a wallet map, an instruction letter, contacts.
- Involve the notary or estate professional, and if needed a digital-asset security specialist found through them (see "Choosing a specialist" in `inheritance-kit.md`).
