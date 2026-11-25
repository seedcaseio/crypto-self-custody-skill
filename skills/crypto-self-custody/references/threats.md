# Threats

Most losses do not come from broken cryptography. They come from people being tricked, from devices being compromised, and from physical threats.

## Thinking about risks

Most users face only two or three of the risks below. Start from the user's main worry, find the matching rows, and focus on those. Do not go through the whole table with a beginner.

| Category | Risks | Main answers | Reference |
|---|---|---|---|
| Life events | Death or incapacity of the holder; losing access for a while (travel, hospital, detention, home out of reach); disaster (fire, flood, regional event) | An inheritance plan, backups in more than one place, a plan that works without the holder | `inheritance.md`, `backups.md` |
| Technology failure | Media, devices or software that decay or stop being supported; a flaw in key generation affecting many devices; tampered devices | Durable media, open standards, regular tests, devices bought directly | `backups.md`, `choosing-a-wallet.md`, `lifecycle.md` |
| Theft | By a platform or institution; by someone close (heir, guardian, executor); online attacks on the user or on a service; casual or targeted burglary; manipulation (social engineering) | Self-custody where it fits, thresholds no small group can reach, signing habits, discretion | `custodial-and-recovery.md`, `backups.md`, `signing.md` |
| Pressure and threats | Blackmail, coercion, organised crime, attackers seeking to harm rather than steal | Discretion, no single place or person that can hand everything over, personal safety first | "Physical threats" below |
| Legal and state action | Account freezes, legal seizure, surveillance | General information only. This skill never helps evade legal obligations or the authorities | Out of scope beyond general principles |
| Own mistakes | Convenience over security; a forgotten passphrase or lost backup; a procedure too complex to follow over the years; a wrong address or amount; operating errors | The simplest level of the ladder that covers the worry, tests, written procedures | `SKILL.md`, `lifecycle.md`, `signing.md` |
| Privacy | Holdings linked to a person's identity; transactions blocked or funds refused because of their history | Discretion, care with extended public keys and addresses | `wallet-map.md` |

The categories above are adapted (regrouped, summarised, with answers added) from chapter 3, "Adversaries", of *#SmartCustody* by Christopher Allen and Shannon Appelcline, © 2020 Blockchain Commons, LLC (https://github.com/BlockchainCommons/SmartCustodyBook), licensed under CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/).

## Remote attacks

- **Phishing:** fake wallet websites (often through search ads), fake apps in app stores, fake browser extensions, emails and messages imitating a wallet maker or an exchange. A real wallet maker never asks for a seed phrase.
- **Fake support:** someone replies to a public question on social media or a forum, offers help, and asks for the seed phrase or to "sync" the wallet. Always a scam.
- **Fake updates:** messages urging an urgent firmware or app update through a link. Update only through the official app or website, typed by hand.
- **Address poisoning:** an attacker sends a tiny transaction from an address that looks like one the user often uses, hoping they copy it from their history. Always check the full address, ideally on the hardware wallet screen.
- **Clipboard malware:** replaces a copied address with the attacker's. Same answer: check on the device screen.
- **Account takeover on exchanges:** SIM swap, leaked passwords. Use an authenticator app or a security key rather than SMS.
- **Leaked customer data:** customer databases of wallet makers and exchanges have leaked in the past, exposing names and addresses of buyers. This feeds phishing and physical threats.
- **AI conversations:** a seed phrase pasted in a chat with an AI is a seed phrase written on someone else's server.
- **Wallet ownership checks:** a platform may ask the user to prove that a personal wallet they send to or withdraw to is theirs. In the European Union this is required for larger transfers. Usual ways: signing a message with the wallet, sending a small test amount, or showing the wallet's address screen. None of them needs a seed phrase or private key, and a screenshot or video must never show the seed phrase or recovery screen. Do the check only from the platform's official app, or its website address typed by hand. Anyone asking for a seed phrase to "verify" a wallet is a scammer.
- **Apps or websites asking for the seed phrase:** any app, website, browser extension or service that asks for a seed phrase, recovery phrase or private key, to connect, import, sync, verify or analyse a wallet, is phishing. Tools that only need to read a wallet use public addresses.
- **Malicious signatures:** approvals, permits and account delegations that let an attacker spend funds without the seed phrase. See `signing.md`.

## Scams

Scams do not need the seed phrase: they convince the victim to send the funds themselves. Common patterns:

| Pattern | How it works | Warning sign |
|---|---|---|
| Investment or romance scam | A contact met through a dating app, social media or a "wrong number" message builds trust over weeks, then introduces a trading platform. Gains appear on screen; withdrawing requires paying "fees" or "taxes" first | Investment advice from someone met online. Guaranteed or very high returns. Paying to withdraw |
| Impersonation of an authority | Someone posing as the police, a bank, a regulator, a tax office or an exchange says the account is compromised and asks to move the funds to a "safe" address | Nobody legitimate asks anyone to move crypto to an address they provide, "for safekeeping" |
| Crypto ATM | The victim is told by phone to withdraw cash and deposit it in a crypto ATM, to a QR code the caller provides | A caller directing a payment by crypto ATM is a scam, always |
| Payment demands | Threats of fines, arrest, account closure or exposure of private content (blackmail emails), with payment in crypto | Only scammers demand payment in crypto under pressure |
| Fake giveaways | "Send 1, get 2 back", often with fake videos of well-known people | Nobody gives away crypto in exchange for a payment |
| Task or job scams | Paid "tasks" online, then deposits in crypto required to unlock earnings | Paying to get paid |
| Fake platforms and apps | Copies of exchanges or wallets, or unauthorised platforms promising returns | Not listed by the regulator, contacted first by the platform |
| Fake job interviews | A "recruiter" asks to run code, install an app or open a file as a technical test | Malware that searches the computer for wallets and secrets |
| QR code and hijacked accounts | QR codes in emails, letters or posters, or messages from a project's hacked social media account, leading to drainer sites | A link or QR code, even from a familiar name, asking to connect a wallet or sign |

Protective habits:

- Hang up and call back through an official number found independently.
- Check whether a platform is authorised with the financial regulator of the user's country. In the European Union, authorised crypto-asset service providers are listed in a public register under the MiCA regulation. Some regulators also publish warning lists of unauthorised platforms. Clone firms copy the names and registration numbers of authorised firms: check the website address and contact details shown in the register itself, not those given by the platform.
- Talk to someone trusted before sending a large amount under pressure.
- Victims of one scam are targeted again by fake "recovery" services (`incident-response.md`).

When a user describes one of these patterns, say plainly and kindly that it looks like a scam, and help them stop before sending more. Do not blame them: these scams are run by organised groups and catch careful people.

## Supply chain

A hardware wallet can be compromised before it reaches the user. Two kinds of attack have been documented:

- **Counterfeit devices:** copies with a different chip inside, often sold with a QR code in the box leading to a fake companion app.
- **Genuine devices modified after manufacture:** in 2026, criminals bought genuine devices, opened them, added a hidden component, and returned them to sale through resellers and marketplace sellers. The added component read what the screen displayed and the buttons pressed, captured the seed phrase during setup, and sent it out over a mobile network. The device's genuine secure chip was untouched, so the maker's genuineness check passed.

What this means:

- **Buy directly from the manufacturer**, or from a reseller the manufacturer lists itself. Avoid marketplace sellers, second-hand devices, returned or restocked items, and prices far below the usual one, even on well-known platforms.
- **A genuineness check detects a fake chip, not added hardware.** Use it, but do not treat it as proof that the device is clean.
- **Install the companion app only from the maker's official website**, typed by hand, never from a QR code or a leaflet in the box.
- **A device sold already set up, or with a seed phrase or recovery card included, must not be used.** Generate the seed phrase on the device itself, never accept one provided by someone else.
- **No single device has to be trusted completely** in a multisig made of devices from different makers, bought from different sources (`multisig.md`).

If a device came from an unofficial source, see `incident-response.md`, section "Doubtful device".

## Physical threats

Home invasions and kidnappings targeting crypto holders have been reported in several countries.

- **Discretion first.** Do not tell people how much you hold. Do not show it on social media. Do not wear or display crypto branding that signals wealth.
- **No labelled backups.** Nothing that says "Bitcoin" on a box, an envelope or a safe.
- **Decoy wallet:** with a passphrase, the seed phrase without passphrase can hold some funds (`passphrase.md`). Present it as harm reduction with limits: an empty or implausibly small decoy may not convince an attacker who already has an idea of the holdings. Multisig and splitting also mean that no single place or person can hand everything over.
- **Safety first.** Never suggest resisting a physical attacker. Funds can be replaced, a person cannot.
- **Personal data:** limit public information linking a name, a home address and crypto holdings.

## People close to the holder

Family members, partners or guardians can be tempted, coerced or careless. A threshold that a few close people could reach together should be a deliberate choice (`backups.md`).

## How to talk about threats

Inform without frightening. Give the one or two threats most relevant to the user's situation, with the protective habit for each. Do not list everything at once.
