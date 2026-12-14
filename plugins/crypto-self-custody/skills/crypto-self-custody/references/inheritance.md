# Inheritance

Self-custody has no built-in next-of-kin process. Without a plan, funds held in self-custody are usually lost when their holder dies or becomes unable to act. The goal is a setup that is secure while the holder is alive and usable by the right people afterwards.

This file gives general principles. Inheritance law, tax and the role of professionals vary by country. Always point the user to a qualified professional for their situation. The country-specific arrangements named below are examples: mention one only if the user has said which country they live in. The language they write in does not tell you.

## What heirs need

Three things, which should not all be in the same place:

1. **To know the funds exist.** Many heirs only vaguely know there was "some crypto".
2. **To know how to reach the backup.** Where the seed phrase, the shares, the passphrase are.
3. **To know what to do with it.** Which wallet or tool, in which order, who can help.

The wallet map (`wallet-map.md`) covers the first and third, and points to the second only in general terms. Details of where the secrets are should never all sit in one document, unless a professional holds it.

## What a first answer should cover

When someone asks how to pass on their crypto, a first answer stays short but always includes these points, whatever the setup:

- **Who could act together too early.** With a threshold, enough people can combine their shares while the holder is still alive. For example, two children with one share each in a 2-of-3 split can reach the funds together. Say so plainly. Ways to limit it: a higher threshold, or one needed share that is only released after the death, each with more risk of a missing piece.
- **The two documents, named separately:** the instruction letter (what to do, who to call) and the wallet map (what exists, with which wallet and settings, `wallet-map.md`). Neither contains a secret. At least one person must know now that they exist and who to contact (see "Tell someone now" below).
- **A professional for the legal side,** such as a notary or an estate lawyer, to fit the plan with the will and local law. Holding a share is a different role.

## Tell someone now

A sealed letter nobody knows about helps no one. While the holder is alive, at least one trusted person should know that there is a plan. The aim is to say enough for the plan to be found, and nothing that lets anyone act early.

- **What to say:** that some crypto exists, that written instructions exist, and who to contact (for example the professional who keeps the letter). Agree with whoever keeps the letter that it is released only after the death or incapacity, once they have checked it.
- **What to keep back:** amounts, the seed phrase, shares or passphrase, and where the secrets are. The letter and the wallet map never contain a secret either, and describe places only in general terms. Exact places are kept by the professional or in a separate note.
- **Whom to tell:** someone discreet, and preferably a second person who would not be in the same accident. Each extra person who knows is also one more who could talk about it or be pressured.
- **If nobody close can be told,** a professional can keep the letter, provided it is clear how they would learn of the death or incapacity and whom they would contact.

## Plan for the people who will use it

- **The heirs' comfort with technology sets the level.** A setup the holder masters but the heirs cannot use fails when it matters. For beginner heirs, prefer fewer pieces, a clear instruction letter and a trusted helper or professional named in it.
- **Plan for two people gone at once.** The holder and their partner, or the holder and a guardian who keeps a share, can be in the same accident. Check that the instructions can still be found and the threshold still met in that case. A passphrase or hiding place known only to a couple is a common gap.

## What not to do

- **Do not write the seed phrase in a will.** A will is read to the heirs and, in some jurisdictions, becomes a public record after probate. Anyone present could note it and act first.
- **Do not rely on a single heir or a single place.** One accident, one dispute, one fire, and it is gone.
- **Do not make the plan depend on one company surviving** for decades.
- **Do not leave it for later without a minimum.** Even a simple instruction letter is better than nothing.

## Building blocks

- **Splitting with guardians** (`backups.md`): shares given to people or places, with a threshold. Guardians can be passive: they only have to keep an envelope and hand it over.
- **Instruction letter:** a plain-language document for the heirs, kept separately from the secrets. It explains what exists, where to find the wallet map and who holds the pieces in general terms, how to proceed, and who to call. Template in `inheritance-kit.md`, with a sheet for guardians.
- **Sealed will:** some jurisdictions allow a will whose content stays unknown to the professional who holds it (for example the "testament mystique" in France; a local professional can say whether an equivalent exists). It can carry instructions, not the seed phrase itself.
- **Multisig with time conditions or collaborative custody** (`multisig.md`), for those at ease with technology. Only some blockchains support multisig, and fewer support time conditions, so part of the holdings may stay on a single key and still needs its own plan.
- **Inactivity-based services** ("dead man's switch") that release information after a period of silence. Weigh their reliability and the fact that they depend on a service running for decades.

## Splitting or multisig?

Neither is better in general. With both, anyone who gathers enough pieces can act, including too early.

| | Splitting (Shamir, such as SLIP39) | Multisig |
|---|---|---|
| While the holder is alive | Used like an ordinary wallet. Only the backup is split: the holder's device can still spend alone | Also protects the funds in everyday use, if the keys and their backups are kept in separate places. Each transaction needs several devices |
| What the heirs need | Enough shares and a tool that reads them | Enough keys, the wallet configuration (for a smart contract, its address and blockchain) and multisig software |
| Main difficulty for the heirs | Finding a compatible tool years later, and combining the shares on a safe device (`backups.md`) | More steps and more technical ones. A lost configuration can block everything (`multisig.md`) |
| Blockchains | Any the wallet supports | Only some |

Splitting is usually simpler for heirs. Multisig makes sense when the holder also wants that protection in everyday use, and both the holder and the heirs are at ease with technology or have help.

## The role of professionals

- **Civil-law notaries** (France and many other countries) must draw up an inventory of the estate. Digital assets are part of it, and forgotten assets can cause problems for the heirs later. Most notaries will refuse to hold a seed phrase in clear, because of liability and because documents in their files may be read to the heirs. A share, or the instruction letter, is a more realistic role.
- **Common-law systems** rely on an executor or a trustee. The same logic applies: involve them in the plan without handing them full control.
- **Wealth advisers, estate lawyers and digital-asset security specialists** can help design the plan, particularly for large amounts.
- **Do not give one professional everything:** avoid leaving them both a share or backup and the list of where everything else is. Ask what happens to the file if they retire or the practice closes, and keep a second way to find the plan.

The best moment to involve a professional is while the holder is alive, when the setup is created, not after the death.

## Incapacity, not only death

Illness or an accident can leave someone alive but unable to act. Many jurisdictions offer a way to designate in advance who will manage one's affairs (for example a lasting or durable power of attorney in several common-law countries, or the "mandat de protection future" in France). Mention in general terms that such arrangements exist: the same backup plan should work in both cases.

## Rehearse

A plan that has never been tried is a hope. Without revealing secrets, walk the heirs through the procedure: where the instructions are, who to contact to reach the guardians, what tool will be needed. Test reconstruction yourself regularly (`lifecycle.md`).

Keep the plan current: review it once a year and after life events such as a new wallet, a guardian leaving or new heirs (`lifecycle.md`).

## Taxes and declarations

Heirs may have to declare inherited digital assets. Tax is not covered by this skill (rule 7 in `SKILL.md`): point to the tax authority's official website, the notary or lawyer, or a tax professional.
