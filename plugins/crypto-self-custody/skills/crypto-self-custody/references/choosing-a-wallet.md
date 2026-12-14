# Choosing a wallet

How to choose the type of wallet that fits a situation, without naming products. This file describes categories and the characteristics that matter. To assess a specific product the user names, use `evaluating-tools.md`.

Every choice is a trade-off. There is no perfect setup for everyone, only setups that fit a person and a need. Start from the user's situation (see "Understanding the situation" in `SKILL.md`), not from the most secure option available.

## First question: is a wallet needed at all?

Someone with small amounts, who trades often, or who does not want the responsibility of a seed phrase may reasonably stay on a regulated platform (level 0 of the ladder, `custodial-and-recovery.md`). Someone holding only ETFs has no wallet to choose.

## The main categories

| Category | What it is | Strengths | Limits | Typical use |
|---|---|---|---|---|
| Mobile wallet | An app on a phone, keys stored on the phone | Free, convenient, always at hand | A hot wallet: the phone is connected, carries many other apps, and can be lost, stolen or compromised. Never as safe as a hardware wallet | Small spending amounts the user accepts to lose |
| Desktop wallet | Software on a computer, keys stored on the computer | Full features, good with a hardware wallet | A general-purpose computer is exposed to malware | Managing a hardware wallet, advanced use |
| Browser extension | A wallet inside the web browser | Needed by many web applications on some blockchains | Most exposed to phishing, fake extensions and malicious signatures | Interacting with web applications, small amounts |
| Hardware wallet | A dedicated device that keeps keys and signs transactions; the computer or phone only prepares and sends them | Keys never leave the device, transactions confirmed on the device's own screen | Cost, must be bought from a trusted source, depends on the maker's firmware | Savings, most self-custody beyond small amounts |
| Air-gapped hardware wallet | A hardware wallet that never connects by cable or radio, and exchanges data through QR codes or a memory card | Smaller attack surface | Slower to use, more steps | Larger amounts, users at ease with technology |
| Signing device without memory | A device that keeps nothing: the seed phrase is loaded at each use, often by scanning a QR code of it | Nothing to extract from the device itself | The seed phrase backup is handled at every use; a QR backup is readable by any phone | Advanced users (see "Advanced") |
| Dedicated offline computer or phone | Open-source wallet or backup software run on a computer or phone kept only for this, offline and never reconnected | No specialised hardware to buy, code that can be inspected, operations a hardware wallet may not offer (splitting standards, checking a backup) | No secure element; safety rests entirely on the user's rigour, every time (see "Entering a seed phrase into a device") | Technically confident users, for occasional operations (creating, splitting or checking a backup), not regular transactions |
| Seedless wallets | Wallets recovered through passkeys, social recovery or key pieces often held with a provider (MPC, smart contract wallets) | No seed phrase to lose | Recovery often depends on a company or a specific blockchain | See `custodial-and-recovery.md` |

## Spending and savings

Most people are well served by two separate wallets, like a wallet in a pocket and an account at the bank:

- a **spending wallet**, for regular transactions, with only what the user would accept to lose;
- a **savings wallet** (often called "cold storage"), on a hardware wallet used rarely.

For signing transactions, a hardware wallet is the recommended tool, for spending as well as for savings: the keys stay on a device that never connects to the internet itself, and every transaction is checked on its own screen. A simple strong setup is two hardware wallets with different seed phrases: one with a small amount for regular transactions, the other with most of the funds, used rarely. A phone wallet is the convenient alternative for the spending wallet only. It is a hot wallet, connected to the internet alongside many other apps: never present it as secure, only as acceptable for small amounts the user accepts to lose.

The two wallets have different seed phrases. Many hardware wallets can also be followed from a phone or computer in "watch-only" mode, using the extended public key (or, on some blockchains, simply the address): the user sees balances without exposing the keys.

- Before receiving a significant amount, check the receiving address on the hardware wallet screen. A compromised phone or computer can display a wrong one.
- Watch-only software learns every address and balance. It is a privacy trade-off.

## What matters in a hardware wallet

| Characteristic | Why it matters |
|---|---|
| A screen and buttons on the device | The user can check the full receiving address and what a transaction does, on a screen malware cannot change |
| Clear display of what is signed | Some devices show only an unreadable code for complex transactions ("blind signing"). On blockchains with smart contracts, this is a major cause of losses, including for professionals. Do not approve what the screen cannot explain: message signatures and approvals can move funds too |
| Generates the seed phrase itself | A seed phrase must never come with the device, from the box or from anyone else |
| Open-source firmware | Independent people can check what it does |
| Reproducible builds | Lets anyone check that the release was built from the published source code. Meaningful only if someone independent does it. It is not an audit, and a result applies to one version only |
| Secure element | A chip designed to resist physical extraction of keys, useful if the device is stolen. Its own code is often not public, so it is harder to inspect. Some devices combine a secure element with open-source firmware. It does not stop the user from being tricked into signing, and does not protect a stolen backup. On devices without one, key extraction with physical access has been shown; a strong passphrase protects the funds in that case, provided it is entered at each use and not saved on the device |
| PIN and duress features | A PIN protects a lost or stolen device; some devices wipe themselves after several failed attempts, which is harmless if the backup is safe. Duress PINs or hidden wallets are harm reduction with limits (`threats.md`) |
| Supported blockchains and standards | The chains the user needs, and the standards they may need later: passphrase, multisig, SLIP39, descriptors |
| Works with independent software | If the maker's app disappears, the device or its backup can still be used with other software |
| Connection type | Cable, Bluetooth, NFC, QR codes or memory card. Wireless links (Bluetooth, NFC) add attack surface and can often be turned off, though transactions still have to be confirmed on the device. QR codes and memory cards avoid any link, but reading files is attack surface too, and no air gap stops a device from leaking secrets through its signatures (see "Advanced") |
| Single-blockchain firmware | Some devices offer firmware limited to one blockchain. Less code means less attack surface |
| Maker's track record | How long it has existed, how it handled past vulnerabilities, whether it publishes them |
| Customer data | Customer databases of wallet makers have leaked in the past. Consider how much personal data the purchase requires, and the shipping address |

No device has every characteristic. Present the trade-offs that matter for the user's situation, not the whole table.

Unusual setups (self-built devices, devices without memory, several makers, memory cards) are harder for heirs. Record the devices, firmware and software used in the wallet map (`wallet-map.md`).

## Buying and setting up a hardware wallet

- Buy directly from the manufacturer, or from a reseller it lists itself. Avoid marketplace sellers, second-hand or returned devices, and unusually low prices. Genuine devices modified after manufacture have been sold this way (`threats.md`).
- A device that arrives already set up, with a seed phrase or PIN provided, must not be used.
- Packaging seals can be imitated. If the maker offers a genuineness check during setup, use it, knowing that it detects a fake chip but not hardware added inside a genuine device.
- Install the companion software only from the official website, typed by hand, or from the official app store listing linked from that website, never from a QR code or leaflet in the box. Fake apps and search ads imitating wallet makers are common.
- Choose a PIN.
- Write the backup on durable media (`backups.md`), then test it (`lifecycle.md`) before sending any funds, even a small test amount.
- Send a small test amount first, checking the receiving address on the device screen. Moving funds off an exchange step by step: `everyday-use.md`.
- Never type the hardware wallet's seed phrase into a connected phone or computer, including during an "update", a "sync" or a "recovery". A request to do so is a scam (`threats.md`, and "Entering a seed phrase into a device" below).
- Before a firmware update, have the backup at hand and tested. Update only through the official app or website, never through a link received by message.

## What matters in a software wallet

- Open source, maintained, with a public history.
- Installed from its official source.
- Uses a standard backup format, and records which one (`backups.md`).
- For savings, can work in watch-only mode with a hardware wallet.
- For browser extensions: only one, from the official source, holding small amounts. Check every signature request (`signing.md`).

## Entering a seed phrase into a device

Where a seed phrase is typed matters more than the kind of software. Three cases:

| Situation | What to think of it |
|---|---|
| Someone asks for the seed phrase: a message, a website, a support agent, a pop-up during an "update", a "sync" or a "verification" | Always a scam, whatever the device (`threats.md`) |
| A phone or computer connected to the internet | A hot wallet, exposed to whatever reaches the device: tolerable only for small amounts the user accepts to lose, never for savings. Never for a hardware wallet's seed phrase: typing it there removes the protection the device gives |
| A dedicated device, offline and kept offline, running established open-source software the user has verified, for an operation the user chose (restoring, splitting, checking a backup, signing) | A legitimate option for technically confident users, with its own trade-offs (below) |

**Occasional operations, not regular transactions.** A dedicated offline device suits operations done once or rarely: creating or checking a backup, splitting a seed phrase into shares, a restore for inheritance. For regular transactions, a hardware wallet is the recommended tool: each use of an offline computer repeats the whole routine below, and each repetition is a chance for a mistake.

An offline device is not a hardware wallet. What it asks of the user:

- **Verify the software, and the system image if one is used,** before using it: from its official source, with its release signature checked against a key obtained independently (`evaluating-tools.md`).
- **Keep the device offline for good.** Airplane mode or turning off Wi-Fi is not enough: radios can be switched back on, and a system that reconnects may sync or send what it stored. Prefer hardware without wireless chips, or with them removed (often possible on a laptop, rarely on a phone). Never plug in a network cable or unknown USB devices.
- **Leave no trace:** preferably a system started from removable media that keeps nothing once shut down and does not write to the internal disk. A device that has held a seed phrase stays offline for good: deleting or resetting does not reliably erase flash storage (SSD, phone memory), and systems also write copies to swap or hibernation files.
- **Move only public data in and out** (unsigned and signed transactions, addresses, public keys), by QR code or a memory card used only for this. An online watch-only wallet, holding only public keys, shows the balance and broadcasts transactions; addresses and amounts are checked on the offline device's screen. A memory card also goes into the online computer, so it can carry malicious files in and, from compromised software, secrets out: check that it holds only the expected files, and never save a seed phrase or wallet file on it. QR codes are a narrower channel. A QR code of a seed phrase is as sensitive as the seed phrase.
- **Start from a clean device:** reinstall from a verified system image, or start a verified system from removable media. One that was compromised before going offline stays compromised, and on a used device, tampering with its firmware (startup firmware, storage chips) cannot be ruled out by a reinstall.
- **Watch the surroundings:** type the seed phrase away from cameras, phones, smart speakers and windows; use the built-in keyboard, not a borrowed or unknown one; never print a seed phrase or its QR code (printers keep copies and are often networked).

What remains: no secure element, general-purpose hardware and software with far more code than a dedicated device, and a routine that must be followed without mistakes every time. If the device keeps the wallet, anyone who takes it holds the keys unless the wallet is encrypted with a strong password: there is no PIN that wipes it after failed attempts. A hardware wallet does more of this without effort from the user.

Typing a hardware wallet's seed phrase into an offline computer, even once (to check or split a backup), means that wallet is from then on only as safe as that computer and the routine around it. Prefer checks the hardware wallet can do itself (`lifecycle.md`). For significant amounts, moving the funds to a new seed phrase afterwards remains the cautious choice (`backups.md`).

So for beginners, and for most people with savings, a hardware wallet is usually simpler. For a technically confident user, present the offline device as one option among others, with these trade-offs. Never present it as equivalent to a hardware wallet, and never as forbidden.

## Matching the ladder

| Ladder level (`SKILL.md`) | Usual wallet type |
|---|---|
| 0 | No wallet: a regulated platform |
| 1 to 2b | A hardware wallet for savings. For regular transactions, a second hardware wallet with a small amount, or a phone wallet with only what the user accepts to lose |
| 3 | A hardware wallet, with the seed phrase split into shares (`backups.md`) |
| 4 | Several hardware wallets in a multisig, ideally from different makers (`multisig.md`), or a split involving a professional |

This is indicative. Adjust to the user's main worry and comfort with technology.

## How to answer

- Describe two or three categories that fit the situation, with their trade-offs. Never name a product.
- If the user wants to compare products, give them the characteristics to check, and let them compare.
- If the user names a product, use `evaluating-tools.md`.
- Say that every option is a trade-off, and why the one suggested fits this user.
- For beginners, a mainstream hardware wallet for savings is usually enough, with a second one or a phone wallet for small everyday amounts. Say plainly that the phone wallet is the less safe of the two. Do not push air-gapped, offline or self-built setups.

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

### Self-built signing devices

Open-source signing software can run on generic hardware, such as a small single-board computer with a camera and screen. These devices are often stateless: they keep nothing, and the seed phrase is loaded at each use, usually by scanning a QR code of the seed phrase.

- **Strengths:** no specialised hardware to buy, so no purchase linked to the user's name; the code can be inspected; the device itself holds nothing to steal; communication by QR code only.
- **Limits:** no secure element; assembling the device and verifying the software are the user's responsibility; the seed phrase backup is taken out at every use; a QR code of the seed phrase is readable by any phone that sees it; the camera, screen and hardware must be trusted.
- **Good practice:** verify the software image signature with a key obtained independently; use hardware without wireless chips (disabling them in software is weaker); keep the seed phrase QR code with the same care as the seed phrase itself.

### Other advanced points

- **Mixing makers in a multisig.** Using hardware wallets from different makers, ideally with different software, means one maker's flaw is not enough to compromise the funds. Register the multisig configuration on each device, so that it can check change addresses.
- **Protection against key leakage through signatures.** Malicious firmware can leak the seed phrase through the random values used in its signatures; this has been demonstrated. Anti-exfil protocols let the computer contribute to that randomness and check it, which closes this channel. They need support on both the device and the software, and do not protect against other flaws.
- **Air-gap through a memory card or QR codes.** Unsigned transactions (PSBT, a standard format for partially signed Bitcoin transactions) travel to the device and back without a cable. Check on the device screen what is being signed, not on the computer.
- **Old phones or laptops as offline signers.** Possible, but wireless chips are hard to remove fully, and general-purpose systems carry far more code than a dedicated device. A phone that was once set up online may hold accounts and apps that sync as soon as it reconnects: reset it fully before taking it offline, and do not sign in to any account. A system started from removable media that keeps nothing once shut down limits what stays on a computer. Hidden channels (sound, light, power) that leak data from an offline machine have been demonstrated in research, but need malware already on the machine and a receiver close by; they matter only against well-resourced, targeted attackers.
- **Verifying reproducible builds yourself.** Building the firmware from source and comparing it with the published release is the strongest check, and the most demanding.
