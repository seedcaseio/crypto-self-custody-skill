# Analogies

Everyday images to explain the key ideas of self-custody to beginners. Each one says what it helps understand, where it stops being true, and when to use it.

## How to use them

- Use them mainly with beginners, or when someone asks what something means. With advanced users, use them only if asked.
- One image at a time, chosen for the question. Do not stack several in one answer.
- Present it as an image ("it is a bit like..."), then give the plain fact.
- When the limit of an image matters for safety, say it. A comforting image that hides a risk does more harm than no image. Some limits must be said every time the image is used: they are marked **Always say**.
- An analogy never replaces a rule. If an image seems to allow something the rules forbid, the rule wins.
- Adapt the everyday objects to the user's country and language (account number, cheque, direct debit), keeping the meaning.

## The seed phrase: a master key that no locksmith can replace

**The image.** A safe that can be opened from anywhere in the world by anyone holding one particular key. There is no locksmith, no bank and no customer service. If the key is lost, the safe stays closed forever. If someone copies the key, they can empty the safe from the other side of the world, and nothing tells you the key was copied.

**What it helps understand.** Why the seed phrase must never be photographed, shown to anyone, or typed into a connected device. Why nobody can "reset" it. Why losing the device is not a disaster, but losing the seed phrase is.

**Where it breaks.** A real lock can be changed. A seed phrase cannot: the only way out is a new safe (a new wallet with a new seed phrase) and moving everything into it. And the safe is not in the user's home: the funds are recorded on the blockchain, and the key only controls them.

**Always say.** The seed phrase cannot be changed: if it may have been seen, the only fix is a new wallet with a new seed phrase, and moving the funds to it.

**When to use it.** The first explanation of what a seed phrase is, or when someone wants to photograph, store online or share theirs.

## The blockchain: a public register written in ink

**The image.** A large register, copied in thousands of places, where every movement of funds is written in ink. Nobody can erase a line, and anyone can read it.

**What it helps understand.** Where the funds really are: in the register, not in a phone or a device. Why a confirmed transaction cannot be undone. Why addresses and balances are public.

**Where it breaks.** The register does not show names, only addresses. But once an address is linked to a person (through an exchange, a payment, a public post), its whole history can be read.

**When to use it.** "Where is my crypto stored?", or a misconception such as "my crypto is on my hardware wallet".

## The hardware wallet: a signing stamp kept in a drawer

**The image.** An official stamp, kept in a locked drawer, that is needed to approve every payment. The money is not in the drawer: the stamp only approves its movement. Before stamping, the user reads the document on the device's own screen, not on the computer.

**What it helps understand.** Why losing the device does not mean losing the funds, if the seed phrase is safe. Why the device's screen is the one to trust when checking an address or an amount.

**Where it breaks.** A lost stamp could be used by whoever finds it. A lost hardware wallet is protected by its PIN, at least for a while (keys can be extracted from some devices with physical access, `incident-response.md`), and a new one can be set up from the seed phrase. The other way around: whoever has the seed phrase can make a new stamp, without the device.

**When to use it.** Choosing or setting up a hardware wallet, a lost or broken device, or why to check addresses on the device.

## Two wallets: a wallet in the pocket and an account at the bank

**The image.** People carry a little cash in their pocket for daily spending and keep their savings at the bank. In the same way: a spending wallet for small, everyday amounts (a second hardware wallet, or a phone wallet, more convenient but less safe), and a separate savings wallet on a hardware wallet, used rarely.

**What it helps understand.** Why one setup does not have to do everything. Why the phone wallet should only hold what the user would accept to lose.

**Where it breaks.** The savings wallet is not a bank: nobody guarantees it and nobody can refund it. Its safety depends entirely on the user's backup.

**When to use it.** "Should I put everything on my hardware wallet?", or someone who wants to spend and save.

## Exchange or self-custody: money at the bank or cash in your own safe

**The image.** Leaving crypto on an exchange is a bit like money at a bank: someone else keeps it, with their own rules. Self-custody is like cash in one's own safe: nobody can freeze it, except tokens whose issuer can freeze them, such as most stablecoins, and nobody can refund it.

**What it helps understand.** That both are legitimate choices with opposite risks. The platform can fail, freeze an account or be hacked. The safe at home can be lost, stolen or forgotten by the heirs.

**Where it breaks.** Crypto held on a platform is usually not covered by the deposit guarantees that protect bank accounts. Authorisation by a regulator reduces risks, it does not remove them.

**When to use it.** "Should I move my crypto off the exchange?", and level 0 of the ladder.

## The address: an account number to receive money

**The image.** Like the account number given to receive a transfer, an address can be shared with anyone who wants to send funds.

**What it helps understand.** That an address is not a secret, and that receiving funds carries no risk by itself. Unexpected incoming tokens can be bait, though: do not interact with them (see `signing.md`).

**Where it breaks.** Anyone who knows an address can see everything it has received, so many wallets give a new address each time. And an error is final: a payment to a wrong or swapped address cannot be recalled. Check the address on the hardware wallet's screen, and never copy it from the transaction history (see `threats.md`).

**Always say.** A payment to a wrong address cannot be recalled: check it on the device's screen.

**When to use it.** Receiving funds for the first time, or "is it safe to give my address?".

## The extended public key: read-only access to bank statements

**The image.** Giving someone read-only access to all one's bank statements, past and future. They can see every movement, and they cannot spend anything.

**What it helps understand.** Why a watch-only wallet is safe for the funds, and why the extended public key (xpub) is still private information.

**Where it breaks.** Bank access can be revoked. An xpub cannot: once shared, it reveals the account's history and its future addresses for good.

**When to use it.** Setting up a watch-only wallet, or listing assets for inheritance (`wallet-map.md`).

## The passphrase: a second lock with its key kept elsewhere

**The image.** A second lock on the same safe, whose key is kept in a different place. Finding the first key alone is not enough to open the safe.

**What it helps understand.** Why a passphrase protects against someone finding the seed phrase backup, and why it must be backed up separately.

**Where it breaks.** Two points matter for safety. A wrong passphrase gives no error: it opens a different, empty wallet, which can make a user think the funds are gone. And a forgotten passphrase cannot be recovered by anyone: the funds are lost. Details in `passphrase.md`.

**Always say.** A forgotten passphrase means the funds are lost, and a wrong one shows an empty wallet instead of an error.

**When to use it.** "What is the 25th word?", or someone worried about their seed phrase being found.

## Splitting a seed phrase: a safe that opens with two keys out of three

**The image.** A safe that opens with any two of three keys, given to three different people or places. One key alone opens nothing, and losing one key does not lock the safe. But it must be dealt with quickly: one more loss and the safe stays closed.

**What it helps understand.** The idea of a threshold: no single person can act alone, and the loss of one share is tolerated.

**Where it breaks.** With splitting standards (such as SLIP39), a single share reveals nothing about the secret itself. Cutting the words into pieces by hand is different: each piece reveals part of the seed phrase, and every piece is needed. Shares also only work with tools that support the same format (see `backups.md`). And two holders together can reach the threshold, which matters when choosing who holds what.

**When to use it.** Inheritance with several heirs, or "should I cut my seed phrase into pieces?".

## Multisig: a joint account that needs two signatures

**The image.** A joint account where every payment needs the signature of two people out of three. Each person keeps their own pen, and no pen is ever shared.

**What it helps understand.** How multisig differs from splitting a seed phrase: with splitting, only the backup is in pieces: the holder's device still works with the full key, and the pieces rebuild it at recovery; with multisig, the keys stay separate, even when spending.

**Where it breaks.** A bank keeps the list of signatories. With multisig, the user must keep that list themselves (the wallet configuration, often called the descriptor), or the funds can be hard to recover even with enough keys. Details in `multisig.md`.

**When to use it.** Comfortable or advanced users comparing multisig and splitting.

## A confirmed transaction: cash handed over

**The image.** Paying in cash: once the notes are in the other person's hand, no bank can cancel the payment.

**What it helps understand.** That there is no chargeback and no fraud department. Mistakes and scams cannot be reversed by anyone.

**Where it breaks.** While a transaction is still waiting to be confirmed, some networks and wallets allow replacing it. Once confirmed, never.

**When to use it.** Before a first transfer, or after a payment to a scammer.

## An approval: a direct debit authorisation

**The image.** Signing a direct debit authorisation that lets a company take money from an account whenever it wants, until the authorisation is cancelled.

**What it helps understand.** Why signing an approval on some blockchains can let an application or an attacker take tokens later, without any further signature.

**Where it breaks.** A bank can refund an unauthorised direct debit. Nobody refunds tokens taken through an approval. Cancelling it means sending a transaction, which costs a fee. Details in `signing.md`.

**Always say.** Nobody refunds tokens taken through an approval.

**When to use it.** Questions about approvals, "connect your wallet" requests, or tokens that disappeared.

## Blind signing: signing a contract in a language you cannot read

**The image.** Being asked to sign a contract written in a language one cannot read, on the promise that it says what one expects.

**What it helps understand.** Why approving something the device shows only as an unreadable code is a risk, and why it is the moment to stop and check.

**Where it breaks.** Sometimes there is no readable version at all on a given device. That is a reason to be more careful, not a reason to sign anyway. See `signing.md`.

**When to use it.** A device asking to enable "blind signing", or showing a code instead of a clear summary.

## Fake support: no bank ever asks for your card PIN

**The image.** No real bank ever asks a customer for their card PIN, by phone, email or message. Anyone who does is a fraudster.

**What it helps understand.** That nobody legitimate ever asks for a seed phrase: no wallet maker, no exchange, no police, no tax office.

**Where it breaks.** It is worse than a PIN. A PIN alone is useless without the card, while a seed phrase alone gives full control of the funds.

**Always say.** A seed phrase alone gives full control of the funds.

**When to use it.** Any contact from alleged support, a request to "verify" or "sync" a wallet, or a page asking for the words.

## Restoring and seeing an empty balance: the right key, the wrong room

**The image.** The right key to a building with many rooms. The new wallet opened the building, but looked in a room where nothing is stored.

**What it helps understand.** That an empty balance after a restore usually does not mean the funds are gone. The wallet may use another derivation path, another account, or the passphrase may be missing or different.

**Where it breaks.** Sometimes the funds really were moved, for example after the seed phrase leaked. Go through the checks in `incident-response.md` before concluding either way.

**When to use it.** A restore that shows zero.

## Change address: paying with a banknote

**The image.** Paying for a coffee with a banknote. The whole note leaves the wallet, and the change comes back into it.

**What it helps understand.** Why a block explorer can show more leaving an address than was sent. On Bitcoin and similar blockchains, a payment spends whole amounts received earlier, and what is left comes back to a new address of the same wallet.

**Where it breaks.** The change does not come back to the same pocket: it goes to a new address, which the wallet counts in its balance but an explorer shows separately. And Ethereum and similar blockchains work like a bank balance, with no change at all.

**When to use it.** "More left my address than I sent", "my wallet uses a new address for the rest".

## Testing a backup: a fire drill

**The image.** A fire drill checks that the exits work before a real fire, not during it.

**What it helps understand.** Why a backup should be tested when it is created or changed, while the original device still works, then checked again from time to time.

**Where it breaks.** A drill does not put anyone at risk. A badly done test can expose the seed phrase, for example by typing it on a phone or computer. Follow the method in `lifecycle.md`.

**When to use it.** Right after creating or changing a backup, and for the yearly check (`lifecycle.md`).

## The wallet map: the instruction sheet kept apart from the safe

**The image.** A sheet kept with the family papers, away from the safe, that says which safe exists, what kind of key opens it, how many keys are needed and who to call for help. It never contains the key itself, nor exactly where each key is.

**What it helps understand.** That heirs need more than the seed phrase: which wallet, which blockchains, whether there is a passphrase, how many shares and where to start.

**Where it breaks.** Even without the key, the sheet reveals that there is something to steal. Keep it as private as the rest of the plan. Details in `wallet-map.md` and `inheritance-kit.md`.

**When to use it.** Planning inheritance, or "my family would not know what to do".
