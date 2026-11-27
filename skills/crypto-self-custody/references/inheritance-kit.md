# Inheritance kit

Practical documents for passing on crypto, and a step-by-step path for heirs. Principles are in `inheritance.md`, the inventory in `wallet-map.md`, the backups in `backups.md`.

None of these documents contains a secret. They are not legally binding: they complement a will and the advice of a professional, they do not replace them.

## How to use these templates with the user

- Give the blank template, with placeholders. The user fills it in themselves, on paper or offline.
- Never ask for the content: locations, names, platforms, amounts. Rule 3 of `SKILL.md` applies.
- Advise keeping exact locations general in the letter ("a share is with a family member abroad"), with details given in person or kept by the professional.
- Remind the user not to paste a filled-in version into a conversation, an email or a cloud document.
- An agent with file access may write the blank template to a file if asked. It does not fill in details, and suggests keeping the filled version on paper.

## 1. Instruction letter

For the heirs, and for whoever will handle the estate. Kept sealed, separately from every backup, preferably with the professional. Not inside an ordinary will, which may be read aloud or become public (`inheritance.md`). If the letter is found early or stolen, it should reveal as little as possible: details of where things are belong in the wallet map, or are known to the professional.

```
Instructions for my crypto assets
Written on: [date]. Last reviewed: [date].

To: [heirs, executor or professional, in general terms]

1. What exists
   I hold crypto assets, partly on platforms and partly in my own
   wallets. The full list, without any secret, is in my wallet map,
   kept at: [general description].

2. Who to contact first
   - The professional handling my estate: [role and how to find them].
   - A person I trust to help with the technical side: [role].
   Do not accept help from anyone who contacts you first.
   Restore with at least two people present. The helper never takes
   papers or devices away, never photographs them, keeps no copy.

3. What not to do
   - Do not give or show any word, piece of a backup or code to
     anyone, in person, by phone, by message or online.
   - Do not type any words into a phone or a computer, unless the
     wallet map says specific software is needed; then only with the
     trusted helper.
   - Do not post about these assets on social media or forums.
   - Do not rush. The assets stay where they are while you organise.
   - Do not try to guess a device PIN: devices may erase themselves.
   - Do not sell, wipe or throw away my phones, computers or devices
     before the procedure is finished.

4. How the backup is organised
   - The backup is: [single backup / split into N shares, M needed /
     multisig].
   - Where each piece is, in general terms, and whether anything else
     is needed, is in the wallet map. Exact places, and where the
     passphrase is if there is one, are known to [professional] or in
     a separate note.

5. How to proceed
   Suggested steps:
   a. Gather this letter, the wallet map and the professional's advice.
      Ask the professional who is entitled to act before gathering
      anything.
   b. Check first, with the professional, anything the wallet map
      lists as time-sensitive (loans, staking, Lightning, timelocks).
   c. Get a new device of the type listed in the wallet map, bought
      directly from its manufacturer.
   d. Collect the backup or enough shares, following the wallet map,
      and, if the map says they exist, the multisig configuration and
      the passphrase (its location is in a separate note or with the
      professional).
   e. Restore on the new device, and check that the first address
      matches the one in the wallet map.
   f. Move the assets to new wallets of the heirs, as agreed for the
      estate, then retire the old backups.

6. Platforms
   Accounts on platforms are claimed with a death certificate and
   proof of inheritance. They are listed in the wallet map.

7. A word from me
   [optional personal message]
```

## 2. Guardian sheet

For each person who keeps a share, a backup or an envelope. Fill in the line that matches what the guardian holds: a full backup must not be described as harmless. Given with the envelope, or explained in person. The guardian does not need to know amounts, the other guardians, or what the envelope contains in detail.

```
Note for the keeper of this envelope
Given on: [date]

You are keeping something important for [holder], as part of a plan
for their savings. Thank you.

What it is
   [Choose one:]
   [One piece of a set. On its own, it cannot move anything.]
   [A complete backup. Whoever reads it can take everything.]

How to keep it
   - Somewhere dry, safe and private. Do not label it.
   - Do not open it, photograph it, copy it or type its content.
   - Do not tell people you have it, apart from those the holder
     has named.
   - Do not contact other keepers or try to gather other pieces.
   - Keep this note apart from the envelope, and leave a line with
     your own papers: "return the envelope unopened to [role]".

When to hand it over
   - Only to: [role, for example the professional handling the
     estate, or the holder in person].
   - Only when: [for example, after the holder's death or
     incapacity, at the request of the professional].
   - If someone asks for it by message, phone or email, even using
     the holder's name, check through a contact you already know
     before doing anything.
   - If a family member asks in person, the answer is the same:
     only to [role].
   - If you learn that [holder] has died or can no longer act,
     contact [role] yourself.

If something happens
   - If the envelope is lost, damaged or someone else may have seen
     it, tell the holder or [role] as soon as possible.
   - If you move, can no longer keep it, or no longer wish to, tell
     the holder. It can be given back.

Contact: [general description of how to reach the holder or the
professional]
```

Once a year, the holder checks with each guardian that the envelope is still there and the arrangement still suits them (`lifecycle.md`).

## 3. Path for heirs

For someone who has lost a relative and is dealing with their crypto. Go gently: the person is grieving. Give one or two steps at a time.

### First, protect

- **No rush to move anything, but keep things safe quickly.** Simple wallets stay as they are while the heirs organise. Check sooner with the professional for: loans that can be liquidated, staking, Lightning wallets (`lightning.md`, never restore an old copy of a node's data), setups where another key becomes usable after a delay (`multisig.md`), services that hold a key or the account (collaborative custody, platforms, which have their own procedures and inactivity rules), and anyone who may hold a copy of a backup.
- **Gather and keep** every device, paper, notebook, phone and computer of the deceased. Do not sell, wipe, reset or throw anything away.
- **Do not guess PINs.** Many hardware wallets erase themselves after a few wrong attempts. This is harmless if a backup exists; without one, the funds are lost. Phones can also erase themselves after failed attempts.
- **Do not give** a device, a paper or a word to anyone, and do not post online. Scammers watch death notices and forums, and offer to "recover" or "unlock" funds.
- **Do not type** any words found into a phone or a computer, even to "check". Keep papers private and do not photograph them.
- **Do not cancel** the deceased's phone line or email yet: platforms may use them for verification. Ask the professional before logging into any account.

### Then, find the plan

- Look for an instruction letter, a wallet map, a will, notes, contacts of a professional or of guardians.
- Contact the professional handling the estate (notary, executor, lawyer). They need the crypto assets for the inventory, and can coordinate.
- List the platforms the deceased used: emails, bank statements, apps. Accounts on platforms are claimed with a death certificate and proof of inheritance (`custodial-and-recovery.md`).

### Before recovering: who may act

- Ask the professional who is entitled to act before gathering any backup. Until the estate is settled, one heir usually cannot act alone, and in some countries handling the deceased's assets can count as accepting the estate, debts included.
- If heirs disagree, nothing moves until it is settled.
- For the inventory, a watch-only view from the public keys or addresses in the wallet map may be enough, with no secret gathered (`wallet-map.md`).

### Then, recover, with help if needed

- Follow the instruction letter. If there is none, a trusted person comfortable with technology, or a reputable specialist found through the professional, can help. Never someone who made contact first.
- Restore with at least two people present. The helper never takes papers or devices away, never photographs them and keeps no copy.
- Never send a share or backup by post, courier or photo, including to heirs abroad. Carry it in person, or restore where the pieces are.
- Restore on a new device bought directly from its manufacturer, never on a phone or computer connected to the internet. If the wallet map says specific software is needed (some Lightning or non-BIP39 wallets), follow it with the trusted helper, preferably on a dedicated offline device if the software allows it (`choosing-a-wallet.md`). If a connected device is unavoidable, move the funds promptly to the heirs' new wallets, already created and backed up: a seed phrase typed on a connected device is exposed.
- Check that the restored wallet matches the wallet map (first address, or balance seen by the professional).
- For shares, gather enough of them as the letter describes. For a multisig, the configuration (descriptor) is also needed (`multisig.md`). For a passphrase, the map says whether one exists, and a separate note or the professional says where it is. Type it on the device itself, exactly as written: an empty wallet usually means a missing or mistyped passphrase.
- If something does not match, see `incident-response.md` ("Restore shows an empty wallet").

### Finally, settle

- Move the assets to new wallets of the heirs, each with their own new seed phrase, as agreed for the estate. Do not share out the deceased's seed phrase or shares among heirs.
- An heir who does not want to manage a seed phrase can choose a regulated platform (level 0 in `SKILL.md`).
- Before retiring the old backups, check every blockchain and account listed in the wallet map. Then retire them.
- Declarations and taxes are not covered by this skill: check the tax authority's official website, or ask the notary, a lawyer or a tax professional.

### If the holder is alive but cannot act

Illness or an accident can leave the holder unable to act. Then the person legally appointed to manage their affairs acts, not the heirs (`inheritance.md`, "Incapacity, not only death"). The assets remain the holder's: do not share them out. Move them only if a backup is exposed, to a new wallet held for the holder.

### Without any instructions

- Keep every device and computer: a wallet file, an app or a note may be found later. Do not reinstall or reset them.
- Do not try to break into devices or guess passwords yourselves.
- Involve the professional, and if needed a digital-asset security specialist through them (see below).

### Choosing a specialist

- Found through the professional handling the estate, never someone who made contact first.
- No upfront fee for a guaranteed result. No promise to "hack" or "unlock" anything.
- Works in front of the heirs or the professional, and never takes papers, devices or copies away.
- Never asks for words, shares or codes to be sent remotely.
- Some assets may never be recoverable without the seed phrase. Say so honestly, without false hope, and without pushing toward paid "recovery" offers.
