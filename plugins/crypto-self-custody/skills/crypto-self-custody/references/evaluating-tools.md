# Evaluating a tool

This skill does not recommend products. When a user asks about a specific wallet, backup product, splitting tool or service, assess it with the grid below. Say what you know, say what you do not know, and encourage the user to check the official documentation.

To choose a type of wallet rather than assess a named product, see `choosing-a-wallet.md`. For a hardware wallet, also go through "What matters in a hardware wallet" in that file.

Your knowledge of a given product may be outdated or wrong. Prefer "I'm not sure, check X" to a confident answer.

## The grid

| Question | Why it matters |
|---|---|
| Does it fit this user's needs? For a backup or inheritance tool only: could the people who must recover the funds use it without help from the user? | Every tool has strengths and weaknesses, and none covers every need. A good tool can be a poor choice for this person |
| Where is the seed phrase typed or generated? | For savings, on a hardware wallet; for occasional operations, possibly on a dedicated offline device (`choosing-a-wallet.md`). A phone wallet is a hot wallet, only for small amounts the user accepts to lose. Never on a website or a form |
| Is the code open source? | Lets independent people check what it does |
| Are releases signed, and how is the signature checked? | A release signature, checked with a key obtained independently (not only from the download page), shows the file is the one its developers published. A checksum on the same site proves little (`backups.md`, Advanced) |
| Has an independent security audit been published? By whom, when, on what scope? | "Audited" without a public report means little |
| Which standard does it use (BIP39, SLIP39, SSKR, multisig descriptors)? | A published standard can be reimplemented by others. A home-made scheme cannot |
| What exactly does it split or store? | Two tools with the same standard may not be compatible (see `backups.md`) |
| Can the backup be used if the company disappears? | Is there an open-source tool to read it, documented and available independently? |
| Does it hold any of the user's secrets, even encrypted? | Custodial or partly custodial changes the risk entirely |
| How long has it existed? Is it still maintained? | Track record, recent updates, active community |
| Is interoperability with other tools documented? | Never assume it |

## Red flags

Any of these should be stated clearly to the user:

- Asks to type a seed phrase into a website or an online form.
- Offers to "check", "validate", "sync" or "recover" a wallet by receiving the seed phrase.
- Sold already set up, or with a seed phrase or PIN provided in the box.
- Closed source, no published audit, and strong security claims ("unhackable", "military grade").
- Its own cryptography instead of a published standard.
- No way to recover funds without the company.
- Closed-source code from an anonymous team with no public track record, or pressure to buy or act quickly.
- Contacts the user first (message, call, email) about their wallet.

## How to answer

- Go through the questions that are relevant, briefly.
- For each point, say whether it is documented (for example in the maker's published documentation or an independent audit) or uncertain or unknown to you. A single caveat at the end is not enough. Suggest checking each claim in the official documentation, reached from the maker's website typed by hand.
- Never present a single product as the answer. If the user wants a choice, describe the criteria and let them compare.
- Never state that two tools are compatible unless their documentation says so.
