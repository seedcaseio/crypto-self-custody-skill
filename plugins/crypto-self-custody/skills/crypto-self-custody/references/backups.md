# Backups

Everything about the backup itself: what to back up, in which format, how to split it, on what medium, where to keep it, and how to test it. The goal is a backup that survives time, fire and water, that the right people can use, and that a stranger finding it could not use.

No backup method does all of this perfectly. Each one protects better against some risks and less against others, so the choice is a compromise based on the user's needs: who must be able to recover the funds, and what they worry about most. A good check for any option: on the day it is needed, could the user, or the person they chose, really recover the funds with it?

Contents:

1. What to back up
2. Never digital
3. Which format is it?
4. Splitting a seed phrase
5. Physical media
6. Where to keep it
7. Number of copies
8. Practical points and labelling
9. Testing
10. Advanced

## 1. What to back up

The seed phrase is the main secret, but it is often not enough on its own. A complete backup can include:

| Item | Secret? | Why it matters |
|---|---|---|
| Seed phrase, or the shares of a split seed phrase | Yes | Controls the funds |
| Passphrase, if one is used | Yes | Without it, the seed phrase opens a different, empty wallet (`passphrase.md`) |
| Which wallet created it, and which blockchains | No | A restore in another wallet may show zero (`fundamentals.md`) |
| Multisig configuration (descriptor) | No, but private | Without it, enough keys may still not rebuild the wallet (`multisig.md`) |
| For some blockchains, the wallet's creation date or "restore height" | No | Speeds up or allows a correct restore |
| For Lightning, the channel backup file kept by the wallet | No, but private | The seed phrase alone may not recover funds in channels (`lightning.md`) |

Secrets go on durable physical media, separated as described below. The non-secret items go in the wallet map (`wallet-map.md`).

## 2. Never digital

Do not keep a seed phrase as a photo, a screenshot, a text file, a note in an app, an email, a message, or in cloud storage. Phones and computers sync, back up and get compromised. A seed phrase that has been stored unencrypted on, or typed into, a connected device is exposed to whatever reaches that device. For a phone or computer wallet, that is simply how a hot wallet works: acceptable only for small amounts the user accepts to lose. For savings, or for a hardware wallet's seed phrase, treat it as compromised and move the funds (`incident-response.md`). Encrypted copies are discussed below. Where a seed phrase may be typed is covered in `choosing-a-wallet.md`, "Entering a seed phrase into a device". Even a dedicated offline environment that never reconnects (see "Advanced") carries some risk, so moving the funds to a new seed phrase afterwards remains the cautious choice for significant amounts.

Encrypted digital copies (in a password manager or an encrypted file) are debated among specialists. Do not present them as a primary backup. If the user raises it, explain the trade-off: convenient, but one more place where the secret exists, protected only by software and a password.

Some phone wallets offer an encrypted backup to the phone maker's cloud account. Do not recommend it. If the user already uses it or asks, explain the trade-off: for a small spending wallet the loss is limited, but recovery depends on that account and its password or device, and it does not replace a written backup. Savings belong on a hardware wallet (`choosing-a-wallet.md`).

## 3. Which format is it?

Most wallets use BIP39: 12 or 24 words (the standard also allows 15, 18 and 21) from a list of 2,048. But not all. The same number of words does not mean the same standard, and a seed phrase in another format may be rejected, or show an empty wallet, in a wallet that does not support it.

- **12 or 24 words:** most often BIP39. Some wallets use their own format with the same words (for example the Electrum seed format), which cannot be told apart by eye.
- **20 or 33 words:** SLIP39, even when the backup is not split.
- **Other counts, such as 16 or 25 words:** formats specific to some blockchains or wallets.

When a user is unsure which format they have, the wallet that created it is the reference. Record the format in the wallet map (`wallet-map.md`). Details of each format are in "Advanced".

## 4. Splitting a seed phrase

Splitting means turning one secret into several pieces, so that no single piece gives access, while a defined set of pieces can rebuild it.

### Manual cutting: why not

The most common approach is to cut the word list into parts: 12 words here, 12 words there, or 24 words in four groups of six. It looks like splitting. It is not.

- **Each part reveals real information.** Every piece is a portion of the actual seed phrase. Whoever holds some pieces needs to guess less. Half of a 12-word seed phrase leaves far less than the intended security margin, and a holder missing only two or three words can find them with an ordinary computer.
- **Every part is required.** Lose one part and the seed phrase is gone. This is worse than a single backup: more places where loss can happen.
- **Overlapping parts** (each holder gets two thirds of the words, for example) reduce the risk of loss but make guessing even easier.

When a user describes manual cutting, explain this clearly and without judgement. It is still widely taught.

### Shamir's Secret Sharing

The cryptographic answer, published by Adi Shamir in 1979. The secret is turned into N shares, with a threshold M: any M shares rebuild the secret, and fewer than M shares reveal nothing about the secret itself, mathematically, not just "very little", provided the implementation is correct. They can still show details such as the threshold or the length of the secret.

- **2 of 3:** three shares, any two are enough. Losing one share is fine, stealing one is useless. The most common choice.
- **3 of 5:** more people or places, more tolerance to loss, more coordination.
- **Groups:** some standards allow groups with their own thresholds, for example "2 of 3 family members AND 2 of 3 professionals".

What Shamir does not do:

- It does not protect the wallet in use: only the backup is split, and the device that signs still works with the full secret.
- It does not let shares from two different splits be mixed. Each split is a separate set.
- It is only as good as its implementation and its randomness. Shamir is easy to get subtly wrong.

### Choosing the threshold

- **Too low:** a few holders together could reach the funds without the owner, including before death. Think about who could collude.
- **Too high:** too many shares must survive and be found. Think about decades, not months.
- **Count the places, not only the people.** Two shares in the same house are one fire away from being lost together.

### Combining shares safely

Combining shares gives back the full secret, which is their purpose. The risk is where and how it is done: often in a hurry, sometimes by heirs who have never done it, on an unsafe device or with the "help" of a scammer.

- Combine on the hardware wallet that supports the standard, or on a dedicated offline device (`choosing-a-wallet.md`, "Entering a seed phrase into a device"). Never on a phone or computer connected to the internet, never on a website.
- After reconstruction for a real need (inheritance, lost device), consider moving the funds to a new wallet and making a new set of shares.

### Splitting and other approaches

Splitting is one way out of the loss versus theft trade-off, not the only one. A passphrase backed up separately (`passphrase.md`) or multisig (`multisig.md`) are alternatives with their own costs. Present them side by side.

### Choosing a splitting standard

Use a published standard, implemented by more than one independent tool. A home-made scheme, or code that cannot be inspected, deserves strong caution whatever its claims. SLIP39 is the most widespread on hardware wallets; other standards exist for specific needs (see "Advanced").

- **Same standard does not mean compatible tools.** Two tools can use the same share format but split different things, and shares from one may rebuild a valid-looking but empty wallet in the other. Never tell a user that shares made with one tool can be read by another unless both tools' documentation states it explicitly (`evaluating-tools.md`).
- **For a horizon of decades,** check that an independent, open-source tool can read the shares, in case the device or its maker disappears.
- **When SLIP39 comes up, say these three things:**
  - Its shares are not BIP39 words: they use their own word list, so they cannot be entered as an ordinary seed phrase.
  - Only a few hardware wallets support it natively, and an existing BIP39 wallet does not "become" SLIP39: it takes a new wallet and moving the funds to it.
  - Before choosing it, check that an independent, open-source tool can read the shares, not only the device that made them.
- **Never split or combine shares on a website,** with a real seed phrase.

## 5. Physical media

| Medium | Lifespan | Survives fire / water | Readable by anyone who finds it | Notes |
|---|---|---|---|---|
| Paper | Years to decades if kept dry and dark | No / no | Yes | Ink fades, paper burns, gets thrown away by mistake. Use a pencil or archival ink |
| Laminated paper | Similar | No / partly | Yes | Lamination can trap moisture and melts in a fire |
| Stamped metal plate | Decades | Mostly / yes | Yes | Letters punched with a hammer and letter stamps. Noisy, needs a firm surface and care |
| Engraved or etched metal plate | Decades | Mostly / yes | Yes | Shallow engraving can become hard to read after heat or corrosion |
| Punched or drilled plate (dot or hole patterns) | Decades | Mostly / yes | Yes, once the encoding is recognised. It is not encryption | Each word encoded as a pattern of holes. Compact, but encoding errors are easy to make |
| Stamped washers on a bolt | Decades | Mostly / yes | Yes | Cheap and robust. The order must be clear and the stack must not come apart |
| Metal letter tiles in a frame or capsule | Decades | Mostly / yes | Yes | Tiles can fall out or be rearranged if the frame is opened, damaged or overheated |
| Printed QR code | Like the paper it is printed on | No / no | Yes, with any phone | The secret in clear, just less readable to a human. Printers can keep copies in memory |
| NFC card or tag | Data retention often around 10 to 20 years, depending on the chip | Variable | Yes, with a compatible reader | Never a seed phrase in clear on an ordinary tag: the phone that writes or reads it is exposed to the words, and anyone with a phone can read it. Only as redundancy, with a dedicated product whose documentation says how the content is protected. Never the only archive for a long horizon such as inheritance |
| Memory alone | Unreliable | Not applicable | No | Memory fails, and dies with its holder. Never the only backup |

About metal:

- **The metal matters.** A house fire can exceed the melting points of aluminium (about 660 °C) and brass (about 900 to 940 °C). Stainless steel (about 1,400 to 1,500 °C) and titanium (about 1,670 °C) hold far better.
- **Check independent tests**, not only the manufacturer's claims. No product is fireproof in every case: letters can deform, tiles can fuse, frames can open.
- **Store the plate away from direct crushing** and from corrosive products.

Never use a "brain wallet": a wallet created from a sentence the user invents. Human-chosen phrases are guessed by automated attacks. This is different from memorising a seed phrase generated by a wallet, which is unreliable but not insecure by itself.

## 6. Where to keep it

| Place | Strengths | Weaknesses |
|---|---|---|
| At home, hidden | Immediate access | Burglary, fire, family members finding it, thrown away by mistake during a move or a clean-up |
| Home safe | Some protection against casual theft and fire | Targeted by burglars. A safe signals there is something to steal |
| Bank safe deposit box | Strong physical security | Opening hours. Access may be restricted after the holder's death until the estate is settled |
| With a trusted person | Off-site copy | Depends on that person's honesty, discretion and life events |
| With a professional | Durable and neutral | Most professionals will refuse to hold a seed phrase in clear. They can hold a share (`inheritance.md`) |

Hiding a backup in plain sight (inside a book, an object) only works as long as nobody throws the object away. If used, the wallet map should say where to look, in general terms.

## 7. Number of copies

More copies reduce the risk of loss and increase the risk of theft. A single copy in a single place is a single point of failure. Two full copies in two places protect against fire, but double the places where theft is possible.

Several approaches reduce this trade-off, each with its own costs: a passphrase backed up separately (`passphrase.md`), splitting the seed phrase (section 4), or multisig (`multisig.md`).

## 8. Practical points and labelling

- **First four letters.** In the English BIP39 list, every word is uniquely identified by its first four letters. On metal, stamping only those four letters is enough and saves space. This does not apply to other formats without checking. If only four letters are written, note it in the wallet map, so that heirs know to complete the words from the list.
- **Number the words.** Order matters. Write the position of each word.
- **Check the spelling against the official list** before writing on metal. A typo on metal is hard to fix.
- **No label.** Do not write "Bitcoin", "seed phrase" or "wallet" on the backup or its envelope. Keep any label neutral.
- **Record which wallet and format created it**, separately, in the wallet map (`wallet-map.md`).
- **Do not forget the passphrase**, if there is one. It must be backed up too, and separately (`passphrase.md`).

Each share holder should know, without revealing too much to a stranger who finds it:

- that it is one share of a set, and, if the plan requires it, the threshold;
- which tool or standard is needed to use it;
- who to contact, or where the instructions are.

A neutral label and a separate instruction letter work better than writing everything on the share (`inheritance.md`, `wallet-map.md`).

## 9. Testing

A backup that has never been restored is a hope. Test right after creating it, before sending any funds, even a small test amount, then periodically. The method, which never exposes the seed phrase, is in `lifecycle.md`. In short:

- note the first receiving address, then restore on a spare device that holds no other wallet (or on the same device reset before any funds are sent), entering the words exactly as written on the backup, not from memory;
- check both that the wallet accepts the words and that the first receiving address is identical; afterwards, reset the spare device, or protect it like the main one, since it now holds the keys;
- for shares, test several different subsets (for 2 of 3: A+B, A+C, B+C), not only one, before handing them out;
- never type the seed phrase into an internet-connected computer or phone for a test. The only exception is a phone wallet's own seed phrase, in the same official app, while the wallet is empty (`lifecycle.md`).

## Advanced

For technically confident users only (see "Adapting to the user's level" in `SKILL.md`).

### Seed phrase formats in detail

Most wallets use BIP39, but not all. The same number of words does not mean the same standard. Knowing which format a backup uses is part of the backup.

| Format | Words | What to know |
|---|---|---|
| BIP39 | 12 to 24 (most often 12 or 24) | The dominant standard. Words from a list of 2,048. The last word includes a checksum. Lists exist in several languages, but many wallets accept only the English one |
| Electrum seed format | Usually 12 | Same English word list as BIP39, but a different scheme with a version number. It cannot be told apart by eye. A BIP39 wallet may reject it, or occasionally accept it and show an empty wallet |
| Monero seed phrases | 25 | Own scheme and word lists, not BIP39. A restore height (the date or block when the wallet was created) helps the wallet find its funds |
| Polyseed | 16 | Used by some Monero wallets. Uses the BIP39 word lists but is not BIP39. Includes the creation date |
| Some Lightning node seed phrases | 24 | Same word list and word count as BIP39, different scheme, with its own creation date and optional passphrase |
| SLIP39 | 20 or 33 per share | Shamir shares, see "Splitting standards compared" below. Not BIP39 words. A 20 or 33-word backup is SLIP39 even when it is not split: some devices create a single 20-word SLIP39 backup by default |

### Splitting standards compared

| Standard | Type | Shares look like | What it splits | Support |
|---|---|---|---|---|
| SLIP39 | Shamir, M of N, with optional groups | 20 or 33 words from its own list of 1,024 | A master secret, see below | Native on a small number of hardware wallets, plus some open-source tools |
| SSKR | Shamir, M of N, with optional groups | Words from a byte word list, or QR codes | The seed phrase's entropy, so a BIP39 phrase can be rebuilt. No passphrase | Mostly tools from the same open-source community |
| codex32 | Shamir, M of N, designed to work by hand | Short character strings | A master seed, not BIP39 words | Few wallets so far |
| Seed XOR | All parts needed (N of N), no threshold | Each part is itself a valid BIP39 phrase | A BIP39 seed phrase | Few devices. The XOR can be done on paper, but the last word's checksum needs a device or an offline tool |

### SLIP39 in detail

SLIP39 is the most widespread Shamir standard for wallets. It was created by a hardware wallet maker and published openly.

- **Share format.** Words come from a list of 1,024, and each share has 20 words (for a 128-bit secret) or 33 words (256-bit). Each share carries a strong checksum and an identifier of its set.
- **Groups:** shares can be organised into groups with their own thresholds.
- **A built-in passphrase option** protects the secret, with the same risk as any passphrase: forget it and the funds are gone.
- **There is no official website**, and none is needed. Online pages that split or combine SLIP39 shares exist: never use them with a real seed phrase. If such code is used at all, it is a downloaded, verified copy run on an offline device (see "Using open-source code for splitting" below).
- **Native SLIP39 has no BIP39 phrase at all.** The device generates a new wallet and splits its master secret directly.
- **Re-splitting an existing SLIP39 wallet** into new shares without moving funds is possible on some devices. The previous backup then remains valid, and must be retired or destroyed.

### Same standard does not mean compatible tools

The critical pitfall. Tools can use the same share format but split different things. One tool may split the BIP39 phrase (its underlying entropy), while another splits the master secret of a wallet created directly in SLIP39. Shares from one may rebuild a valid-looking but empty wallet in the other. The SLIP39 specification itself splits the wallet's master secret: tools that split BIP39 entropy into SLIP39-formatted shares follow a different convention.

Never tell a user that shares made with one tool can be read by another unless both tools' documentation states it explicitly. Check with `evaluating-tools.md`.

### Seed XOR, briefly

The seed phrase is split into parts that are all needed. Each part is a valid BIP39 phrase on its own, which can even hold a small decoy amount. Simple, and the XOR can be done on paper, but the last word's checksum needs a device or an offline tool. Losing any part loses everything. Suited to keeping parts in separate places held by one person, less to inheritance with several guardians.

### Generating a seed phrase with dice

Some hardware wallets accept dice rolls as a source of randomness, to avoid trusting the device's random number generator alone.

- Use enough rolls: about 50 rolls of a six-sided die give 128 bits of randomness, about 100 give 256 bits.
- Casino-grade dice reduce bias. Rolls must be recorded faithfully: skipped or "corrected" rolls reduce randomness.
- Computing the last word needs SHA-256, so in practice a device or an offline computer. A wrong checksum makes the seed phrase unusable in most wallets.
- A device that mixes dice rolls with its own randomness protects against biased dice. Dice alone let the user recompute the seed phrase on a second offline tool and check that the device did not cheat. Each choice has its trade-off.

### Checking a backup's checksum

A BIP39 phrase or a SLIP39 share can be checked for typos on an offline device that supports the format. The checksum catches most errors, not all, and passes for any valid phrase: it proves the words are well formed, not that they are the right wallet. Only comparing the first address does that.

### codex32 by hand

codex32 (BIP93) is designed so that shares can be created, checked and recombined with paper worksheets, without any electronic device. Its checksum can correct several errors. It encodes a master seed, so an existing BIP39 phrase cannot simply be moved into it, and it has no passphrase support. Wallet support is still limited: check before relying on it.

### Using open-source code for splitting

If a user wants to split or combine shares with open-source software rather than a hardware wallet (the trade-offs are in `choosing-a-wallet.md`, "Entering a seed phrase into a device"):

- download it from its official source, and verify the release signature with a key obtained independently (a checksum published on the same site proves little);
- run it on a computer that is offline and stays offline, ideally from a system that leaves no trace once shut down;
- shut down and do not reconnect that environment afterwards;
- test the result with a second, independent implementation of the same standard, still offline.

Never run such code on the user's behalf (see "If you can use tools" in `SKILL.md`).

### Designing the distribution

- Put at least one share or copy far enough away to survive a regional disaster (flood, fire).
- With groups, separate roles: for example, family shares for availability, professional shares to prevent family collusion.
- Write down, in the wallet map, which subsets of shares are enough, so that heirs do not need to work it out.
