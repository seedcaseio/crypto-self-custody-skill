# Incident response

In an incident, speed matters and so does calm. Start with the one action that protects the funds, then explain.

## The seed phrase may have been exposed

Examples: typed on a website, photographed, saved unencrypted in a file or note on a connected device, pasted in a chat (including with an AI), seen by someone, a backup missing.

1. **Treat it as compromised.** There is no way to know if someone copied it.
2. **Create a new wallet with a new seed phrase**, on a trusted device. Do not reuse the old seed phrase with a new passphrase as a fix. Do not reset the device that holds the old wallet to make room for the new one, unless the old seed phrase, and the passphrase if any, are at hand and readable. Using another device is safer: until the funds have moved, that device may be the only access to them.
3. **Write down the new seed phrase before moving anything.** It takes a few minutes, and once the funds are on the new wallet, a device failure without a backup would lose them. Durable copies and a full test can follow once the funds are safe (`backups.md`, `lifecycle.md`).
4. **Move all funds to the new wallet**, the most valuable first. Take the destination address only from the new wallet itself, and check it in full on its screen, never from a message, email, web page or tool output, even one that looks official. On blockchains with tokens, always leave enough of the blockchain's own coin to pay the fees until every token has moved: fee money sent afterwards to an exposed wallet can be taken instantly. Think of every blockchain and every type of asset the old seed phrase controlled, and of positions that are locked (staking) and must be released.
5. If funds have already left, see "Funds stolen" below.

**No trusted device available now?** Do not wait for a delivery. Move the funds to the safest place available today:

- another wallet the user already controls, with a different seed phrase that was not exposed;
- a new phone wallet on a phone not involved in the incident, with its seed phrase written down;
- their own existing account on a regulated platform, only if the attacker cannot have reached that account or its email (if in doubt, first change both passwords and close open sessions from a clean device), and only for assets and networks the platform accepts, with the memo or tag if it asks for one.

This is temporary, even for savings: move them again once the new hardware wallet is set up and its backup tested.

**A suspicious program was run, or someone had remote access to the computer or phone?** Treat every software wallet and every unencrypted secret on it as exposed, even if no words were typed. If the user asks whether they are safe, the answer is no for any software wallet that holds its own keys on that machine: say it plainly, without softening it (not "not necessarily" or "possibly exposed").

- Disconnect that machine from the internet. Create the new wallet on another, clean device and write down its seed phrase.
- If the old software wallet can be restored on the clean device from its written backup, in its official app, move the funds from there.
- If there is no backup, do not erase the affected machine or remove the wallet. Reconnect it only for the time needed to send everything to the new wallet, comparing the full destination address with the one shown on the new device, then disconnect it again.
- From the clean device, change the passwords of email and exchange accounts and close open sessions.
- A hardware wallet's keys are not exposed by this alone, if its seed phrase was never typed or stored on that machine and nothing suspicious was approved. Use it only with a clean computer or phone from then on.

If the seed phrase was in a file, note or photo: deleting it does not remove copies already synced, backed up or indexed (cloud, phone backups, trash, other devices). Move the funds first, then delete. Deletion is never the fix by itself.

If the user just pasted the seed phrase in this conversation: do not repeat any word, do not check it, and guide them through these steps.

An encrypted digital copy (password manager, encrypted file) is not recommended, but it is not an incident by itself. See `backups.md`.

## Device lost, broken or stolen, seed phrase safe

- Restore the wallet on a new device from the seed phrase (and passphrase, if any).
- If the device was stolen, its PIN protects it for a while. Move the funds to a new seed phrase by default, written down before anything is moved, especially if the device has no secure element and no passphrase is used: keys can be extracted from such devices with physical access.

## Forgotten device PIN

- **The seed phrase is the way back.** A forgotten PIN is not a loss of funds if the backup is safe: reset the device, or take a new one, and restore from the seed phrase (and the passphrase, if any). Many hardware wallets erase themselves after a few wrong attempts, which is harmless in that case.
- **Find the backup before trying more codes.** If it is not at hand or not certain, stop guessing.
- **Without a backup,** the remaining attempts are the only chance: try only codes the user may really have chosen, and stop before the last one to think. On some devices, specialists can extract keys with physical access: look for help only through a trusted path (`inheritance-kit.md`, "Choosing a specialist").
- **Always say both, backup or not:** the maker can neither reset the PIN nor read the keys, and most people offering to "unlock" a device are scammers, especially if they make contact first.
- **Phone wallet:** the app's PIN or password is not the phone's. If it is forgotten, restoring the seed phrase in a fresh install of the same app, from its official source, usually resets it. Do not remove the app until the seed phrase is in hand. Check the app's official documentation first.

## Doubtful device

The device was bought from a marketplace seller, a reseller the maker does not list, second-hand, or at an unusually low price, or the user has heard of tampered devices from the same source.

- **Not set up yet:** do not set it up. Contact the manufacturer through its official website.
- **Already set up and funded:** treat the seed phrase as possibly captured. Buy a new device directly from the manufacturer, create a new seed phrase on it, write it down, then move the funds. Do not reuse the old seed phrase on the new device. While waiting for the delivery, move the funds to a temporary place ("No trusted device available now?" above).
- A passphrase typed on the suspect device does not help: the device could capture it too.

## Seed phrase lost, device still working

- The funds are still accessible, but one failure away from being lost.
- Do not just write the old seed phrase again from the device if you can avoid it: the lost copy may be in someone's hands. Create a new wallet on **another** device, write down its seed phrase, then move the funds.
- **Never reset the working device, or remove the app, before that:** it holds the only copy of the keys. Reset it only once every blockchain and account has been emptied.

## A share is lost or in the wrong hands

- If the remaining shares still reach the threshold, they still work. With a Shamir standard, any number of shares below the threshold does not expose the secret.
- But the margin is smaller, and a share in unknown hands brings an attacker closer to the threshold. Consider making a new seed phrase, writing it down, moving the funds to it and making a new set of shares. Old and new shares cannot be mixed.
- **A word list cut by hand is different:** each piece reveals part of the seed phrase. Treat it as exposed (above).
- **If the remaining shares no longer reach the threshold,** the working device is the only access left: follow "Seed phrase lost, device still working". If the missing shares could be in someone else's hands and are enough to reach the threshold, treat the seed phrase as exposed and move the funds now (first section).
- **For a multisig,** one lost or exposed key cannot move the funds alone, but set up a new multisig and move the funds while enough keys remain (`multisig.md`).

## Restore shows an empty wallet

Before panicking:

- Was there a passphrase? A typo or a missing one opens another, empty wallet.
- Is it the same wallet software, or one using the same derivation path? See `fundamentals.md`.
- Is it the right blockchain and the right account?
- For shares: were they made with the same tool? See `backups.md`.
- Were funds received on addresses far beyond the last used one? See the gap limit in `everyday-use.md`, Advanced.

## Forgotten passphrase or partly lost seed phrase

- Only the holder can try their own likely candidates, offline, with open-source tools, on a trusted device.
- No one can recover a seed phrase or passphrase from the blockchain.
- **One missing BIP39 word is a small search:** 2,048 candidates, fewer once the checksum is applied (for the last word of a 12-word seed phrase, about 128 remain). Several candidates are valid, so a known address of the wallet (from an old transaction, an exchange withdrawal record or the wallet map) is needed to tell which one is right, along with the wallet's derivation path or script type and any passphrase. The user runs an established, open-source tool on a trusted offline device; never write or run such a script for them, and never take the remaining words.
- Anyone asking for the remaining words is running a scam. Anyone else offering to recover them, especially after making contact first or for an upfront fee, almost certainly is.
- If the original device still works, use it to move the funds to a new wallet, rather than searching.
- **An old wallet file with a forgotten password:** keep the file and every copy of it. Never upload it to a website or send it to anyone offering to crack it. Only the holder tries their own candidates, offline, with an established open-source tool. If the seed phrase of that wallet is found, the file is no longer needed.
- Typing the seed phrase on a connected computer exposes it: once access is back, move the funds to a new seed phrase. Even on an offline computer, moving to a new seed phrase afterwards remains the cautious choice for significant amounts (`backups.md`).

## The wallet maker announces a flaw or a data leak

- **Check the news through official channels only:** the maker's website typed by hand, or its official app. Fake "security alerts" by email, message or post are a common phishing pattern, especially right after a real leak. A real alert never asks for the seed phrase.
- **A security flaw in devices or software:** follow the maker's official instructions, usually an update through the official app. If the maker or independent researchers say that keys or seed phrases may be weak or extractable on the affected devices, create a new seed phrase on a device that is not affected, write it down, then move the funds.
- **A leak of customer data** (names, emails, postal addresses): the seed phrase is not in such databases, and the funds are not exposed by it. Expect targeted phishing, fake devices or letters sent by post, and in rare cases physical threats. Do not answer messages about it, and review discretion (`threats.md`, "Physical threats").
- **A wallet or app discontinued:** not an emergency. Keep the device and the backup. While the device works, the simplest path is to create a new wallet (on another hardware wallet for savings), test its backup, then move the funds. Never type a hardware wallet's seed phrase into a website or a connected phone or computer to check it.

## Malicious signature or approval

The user signed something on a website or application, and tokens disappeared or may disappear. See `signing.md` for background.

1. **Stop interacting** with the site or application.
2. **Move the remaining assets to an address that never interacted with the site**: a wallet the user already keeps safe, or a new one. Some signatures cannot be seen until they are used (off-chain permits), and a malicious delegation is not shown by most approval-checking tools and can only be cleared by a new authorization signed with the key, often raced by automated scripts, so treat the old address as compromised.
3. **Use a new seed phrase if there is any doubt** that the seed phrase or key was typed, imported or shown anywhere (see "The seed phrase may have been exposed"). Approvals, permits and delegations are tied to one address, not to the seed phrase, so a malicious signature alone does not expose the seed phrase.
4. **If moving everything takes time**, revoke the visible approvals in the meantime, with a checking tool reached through a trusted path. Check each revocation on the device. This does not help against an active malicious delegation: moving the assets comes first.
5. **Fees and automated theft.** Moving tokens needs the blockchain's fee token in the old account. If the seed phrase may be exposed, or a malicious delegation is active, fee tokens sent to it can be taken instantly by automated scripts. Do not keep topping it up. Look for help only through official channels, never from people who make contact first.
6. Keep records, report, and beware of recovery offers (below).

## Transaction pending for a long time

Usually not lost. A pending transaction is waiting because its fee is low compared with others, or the network is busy.

- **Waiting is often enough.** Do not send the same payment again: both could end up confirmed.
- **Speeding it up** is possible if the wallet offers it ("bump fee", "speed up"). See `everyday-use.md`, Advanced.
- **If it is never confirmed,** nodes may eventually drop it and the funds show again in the wallet. It is not cancelled: the same transaction can still be broadcast and confirmed later. Only a confirmed replacement that spends the same funds cancels it for sure. Check the wallet's official documentation before sending again.
- **A withdrawal shown as pending or processing on an exchange** may not have been sent yet: there is no transaction on the blockchain. Check its status in the official app, and contact support only from there.
- **Anyone offering to "unblock" a transaction** for a fee, or asking for the seed phrase, is a scammer. Never import the seed phrase into a "tool" to fix it.

## Sent on the wrong network or to a wrong address

Stay calm, and do not send more to "test" or to "push" it. What can be done depends on where the funds went:

- **To an address the user controls, on another network:** on Ethereum and similar blockchains, the same seed phrase often controls the same address on compatible networks. Adding that network in the same wallet usually shows the funds. Add the network only from the wallet's built-in list or its official documentation, never from a link or a website that offers to add it. For a smart contract wallet (some multisig or smart accounts), the address on another network may not belong to the user: check the wallet's official documentation before doing anything.
- **To a platform, on a network it does not support, or without the required memo or tag:** only the platform can help, and not always. Contact its support only through its official app or website, never through a contact found in a search, a comment or a message received. Some platforms charge their own fee for this, inside their official app or website. A fee demanded by anyone else, or through a message, is a scam.
- **To someone else's address, a mistyped or look-alike one:** the transfer cannot be reversed. If the address belongs to a platform, its support may sometimes be able to help. A look-alike address planted in the history (address poisoning) is theft: see "Funds stolen" for reporting.
- **Never promise recovery.** "Recovery services" that make contact first or ask for a fee upfront are a common scam (below).
- **Always end with the habit for next time,** once the immediate steps are given: check the network on both sides before sending, and send a small test amount first (`everyday-use.md`).

## Received token does not appear

- **Is the wallet on the right network?** The token is only visible on the network it was sent on.
- **Is it confirmed?** It may still be pending.
- **Does the token need to be added** to the display? Add it only with details from an official source, never from a link received.
- **Unknown tokens that appear on their own** are often a lure: do not interact with them (`signing.md`).
- **Ask the sender** which network and which address they used.
- **Beware of fake proofs of payment:** screenshots, or tokens shown as "pending", sent by someone who claims to have paid.
- Do not import the seed phrase into another wallet to "find" the token. With a hardware wallet, do not type its seed phrase into an app on a connected phone or computer: connect the device to another established app instead. For a phone wallet, ask first on the wallet's official support pages; if another wallet is ever needed, use only an established one from its official source.

## Withdrawal refused or delayed by a platform

- **Normal reasons:** identity or ownership checks (`threats.md`, "Wallet ownership checks"), a security delay after a password or two-factor change, an address not yet on the allowlist, maintenance of a network. The platform explains them in its official app or website.
- **Warning signs:** fees, "taxes" or a deposit demanded before a withdrawal, pressure, contact through messages. The funds are probably already lost: do not pay (`threats.md`).
- A platform that freezes all withdrawals for a long time may be in difficulty: follow official announcements and the regulator's communications only.

## Recovery scams

People who lose access are prime targets. "Recovery services", "hackers who can get your funds back", "blockchain investigators": any of them who asks for the seed phrase is a scammer, always. Those who ask for an upfront fee are almost always scams too, particularly when they make contact first. Say it plainly.

## Funds stolen

- Transactions cannot be reversed.
- Move any remaining funds immediately: to a new seed phrase if it may be exposed or the cause is unknown. After a malicious signature alone, an address that never interacted with the site can be enough (see "Malicious signature or approval").
- Report to the police. If the funds went to an exchange, contact it quickly: regulated exchanges can sometimes freeze funds.
- Report to the national bodies that handle online fraud. In the United States, for example, the FBI's Internet Crime Complaint Center and the Federal Trade Commission; elsewhere, the police and the financial regulator. When unsure, point the user to the police, who can redirect.
- Official bodies never charge a fee to recover funds and do not reach out through social media. Scammers impersonate them, including fraud reporting centres. Type their address by hand.
- Keep records: transaction IDs, addresses, messages, dates.
- Beware of anyone offering to recover the funds (see above).

## After a robbery, home invasion or coercion

- **Safety first.** Get to safety and get medical help if needed. Funds come second.
- **Report to the police** as soon as possible.
- **Treat everything revealed as compromised:** the decoy, any seed phrase the attacker saw, photographed or took, any passphrase given, and devices taken or handled. Move the funds from every wallet whose seed phrase, device or passphrase was revealed, including a savings wallet protected only by a passphrase on a seed phrase or device the attacker had. Use a new wallet with a new seed phrase, created on a new device bought directly from the manufacturer (if it is not available now, see "No trusted device available now?" above), and write the new seed phrase down before moving anything.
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
