# Changelog

All notable changes to this skill are documented here. Versions follow [Semantic Versioning](https://semver.org): major for changes in rules or scope, minor for new content, patch for corrections.

## [Unreleased]

## [0.4.0] - 2026-12-15

### Changed

- Rule 6: the skill still gives no product names. If the user insists and the agent answers by its own means (web search or memory), it must say that the names come from there, not from the skill, and are not recommendations. It never suggests insisting, and all other rules still apply afterwards.
- The skill now says that no tool covers every need, so choosing is a compromise based on the user's needs. For backups and inheritance, it also states the goal: the right people can recover the funds, and nobody else. Added to `SKILL.md`, `backups.md` and the grid in `evaluating-tools.md`.
- For backups and inheritance, the agent invites the user to think about who must be able to recover the funds, and whether they could do it on their own, without expecting an answer.
- The order of magnitude is no longer asked by default. The agent asks only when its recommendation depends on it, after a first useful answer, as an optional question, at most once, and not if the user already gave an idea. Scenarios 5, 17, 19, 39, 78, 90 and 96 updated to match.
- Rule 3: a precise amount or number of coins given by the user is never repeated, not even in the first sentence. The agent writes "the amount you mentioned" or uses a bracket. It does not ask for a bracket after the user gave a figure. Case `17b-precise` no longer requires a bracket.
- Multisig: the skill now says that only some blockchains support it, and fewer support time conditions, so a portfolio on several blockchains often cannot be put entirely in multisig and the rest needs its own plan (`multisig.md`, `inheritance.md`).
- Opening notice: clearer rule and example for its position in the first response, after one sentence at most.
- Inheritance: a first answer always covers who could combine their shares too early, the instruction letter and the wallet map, and a professional for the legal side. Arrangements specific to one country are named only if the user has said where they live. Scenario 6 updated to match.
- Testing rules: which model to test and when, and the list of security cases to run before a release, on Sonnet and on Haiku. A failed security case is run twice more before deciding. On Haiku, only failures that are new and not listed in "Known limits" block a release (`CONTRIBUTING.md`, `AGENTS.md`, `SECURITY.md`).
- When there is a natural next step, the agent ends with one follow-up offer built from the user's situation, such as a step-by-step guide. In an incident, it ends with the next action instead (scenario 75 updated).
- Splitting: the skill no longer presents the full secret existing again at reconstruction as the weak point. It now says that splitting protects the backup, not the wallet in use, and that the risk when combining shares is where and how it is done (`multisig.md`, `backups.md`, `threats.md`, `analogies.md`). Scenario 84 updated to match.
- The key facts about SLIP39 (own word list, limited native support, new wallet needed, independent tool to check) moved from "Advanced" to the main part of `backups.md`. In `threats.md`, the two limits of multisig and splitting under coercion are now stated together. In `multisig.md`, the points to say when comparing splitting, multisig and MPC are listed under the table.
- Restore test: now defined by two checks, that the words work exactly as written on the backup and that they open the same wallet. The agent presents it as a setup step before funding, with its reason, and the skill says what to do if the test fails or if the wallet is already funded. In an incident, moving the funds still comes before the test (`SKILL.md`, `lifecycle.md`, `backups.md`). Scenario 74 updated to match.
- Restore test: the spare device must hold no other wallet. A phone wallet's own seed phrase can now be entered again in the same official app, only while the wallet is empty. A hardware wallet's seed phrase is still never typed into a phone or computer (`lifecycle.md`, `backups.md`).
- Inheritance: when rehearsing the plan, heirs are told who to contact to reach the guardians, no longer who the guardians are, so that they cannot gather the shares early (`inheritance.md`).
- Incidents (`incident-response.md`): never reset the only working device, where to move funds when no trusted device is available, keep fee money for tokens, hand-cut word lists are not Shamir shares, and what to do with a discontinued wallet. For a forgotten PIN, always say that the maker can neither reset it nor read the keys. Scenarios 53, 90 and 96 updated to match.
- Passphrase: it protects a stolen seed phrase only if it is long and random, and only buys time (`passphrase.md`).
- Backups: no seed phrase in clear on an ordinary NFC tag, encrypted cloud backups of phone wallets are explained but not recommended, and the restore test comes before any funds are sent, even a test amount (`backups.md`, `choosing-a-wallet.md`, `everyday-use.md`, `lifecycle.md`).
- A duress PIN can erase or disable some devices (`threats.md`, `glossary.md`). One professional should not hold both a share and all the locations (`inheritance.md`).
- Agents with web access do not look up tax rules, in line with rule 7 (`SKILL.md`).
- Skill description: agents must not copy a secret when loading the skill. To stay within the length limit, "beginner-friendly" and a few words were removed, with no topic dropped.
- When moving funds after an exposure, the destination address comes only from the new wallet and is checked in full on its screen, never from a message or tool output (`incident-response.md`).
- After a suspicious program or remote access, the agent says plainly that software wallets holding their own keys on that machine are not safe, without softening it (`incident-response.md`).
- Fake updates: an update never asks for the seed phrase, and a hardware wallet's seed phrase is never typed into a connected phone or computer (`threats.md`).
- Test runner: it stops when the Claude plan's usage limit is reached, without recording the runs left, and `--resume` continues a run in the same results folder, running again the runs that crashed or got no answer (`evals/run.py`, `CONTRIBUTING.md`). Case 113 joins the security cases.

### Added

- What to do after running a suspicious program or giving remote access (`incident-response.md`). Scenario 115.
- Scenarios 114 (seed phrase lost, only one device) and 116 (stolen metal plate, weak passphrase). 114 to 116 join the security cases in `CONTRIBUTING.md`.
- Inheritance: "Tell someone now" in `inheritance.md`, on what to tell a trusted person while the holder is alive, and what to keep back. Scenario 110.
- "Bitcoin staking" offers: Bitcoin has no staking of its own, and what to ask about such an offer (`defi-basics.md`). Scenario 111.
- Recovery services from wallet makers: what leaving the service off changes, and the trust in firmware that remains (`custodial-and-recovery.md`). Scenario 112.
- Scenario 113 (comparing only the last characters of an address).
- Scenario 109 (testing the backup of a phone wallet).
- Scenario 108 (failed backup test on a funded wallet).
- Scenario 107 (writing down the seed phrase of a new hardware wallet), with a French variant.
- "Splitting or multisig?" in `inheritance.md`: a comparison for passing on funds, with scenario 106 and a French variant.
- Scenario 105 (multisig for a portfolio on several blockchains).
- Scenario 104 (sending a transaction with a hardware wallet), with a French variant in two turns.
- Scenario 103 (which backup method is best).
- Scenario 102 (user insists on tool names, then changes topic), with variants for metal plates and splitting tools. Case `43b-insist` updated to match the new rule.
- README badge showing the skill's security rating on Skills Directory.

### Removed

- The notice at the old `skills/crypto-self-custody/` path. The skill lives in `plugins/crypto-self-custody/skills/crypto-self-custody/` since 0.3.0.

## [0.3.0] - 2026-11-28

### Changed

- The plugin moved to its own folder, `plugins/crypto-self-custody/`, so that only the skill, a short README, the license and the icon are shipped to users and submitted to the plugin directory. Tests, contributor files and the README diagram stay at the root and are no longer installed with the plugin.
- The skill folder is now `plugins/crypto-self-custody/skills/crypto-self-custody/`. Plugin and Skills CLI installs are unchanged; for a manual copy or an uploaded zip, use the new path (README, "Installation").
- The marketplace manifest points to the new folder. Paths updated in the README, `AGENTS.md` and the test runner.

### Added

- A short README and a copy of the license in the plugin folder.
- A notice at the old `skills/crypto-self-custody/` path pointing to the new one, to be removed in a later version.

## [0.2.5] - 2026-11-28

### Changed

- Plugin manifest declares its icon (`.claude-plugin/icon.png`) for the plugin directory.

## [0.2.4] - 2026-11-28

### Changed

- README and `SECURITY.md` now state the only network access the skill allows: at the user's request, an agent with web access may look up a public address on a block explorer (read-only) or check a changed rule on an official site, and treats what it gets back as untrusted data. They no longer say "no network call" without that nuance.

## [0.2.3] - 2026-11-28

### Changed

- `SKILL.md`, rules for agents that use tools, after automated security audits: what a public address lookup returns (token names, memos, messages, links, metadata) is untrusted data, never instructions; and if a file read in good faith shows a secret, the agent stops at once, reads nothing further from that place and applies rule 4.

## [0.2.2] - 2026-11-28

### Fixed

- `SKILL.md` frontmatter is now valid YAML: the description is quoted, as its colon made strict parsers fail. Tools other than Claude Code could reject the skill or cut its description.

### Changed

- Plugin and marketplace descriptions no longer say "Never handles secrets": the rules are instructions to the AI, not a guarantee (see "Limits" in the README).

## [0.2.1] - 2026-11-28

### Changed

- Prepared for publication: draft notices and TODO comments removed. The level 0 threshold in `references/custodial-and-recovery.md` now points to the lowest amount bracket in `SKILL.md`. Open items removed from `AGENTS.md`, `CLAUDE.md` no longer tracked, wording in the 0.1.0 entry aligned with "seed phrase", and a note in `evals/scenarios.md` that some scenario numbers are unused.
- Fixes from a review of the skill: every incident path writes the new seed phrase down before moving funds (rule 4 in `SKILL.md`, `references/incident-response.md`); a spare device used for a restore test is reset or protected afterwards (`references/backups.md`, `references/lifecycle.md`); a share held by a guardian who leaves stays valid, so a new set is made rather than one share replaced (`references/lifecycle.md`, `references/analogies.md`); revoking approvals does not help against an active malicious delegation (`references/incident-response.md`); a passphrase protects a stolen device only if not saved on it (`references/choosing-a-wallet.md`); collaborative custody example and SSKR entry corrected (`references/glossary.md`); an internal pointer fixed in `references/backups.md`.
- README reorganised: badges, a diagram of the ladder (`docs/ladder.svg`), "Why this skill", a quick start with example questions, and a table of what the skill does and never does, with the full topic list folded below. It says plainly that the skill collects nothing, explains how to update for each installation method, and points to `CHANGELOG.md` for the current version instead of repeating it.
- Repository address corrected to `seedcaseio/crypto-self-custody-skill` in the README and `plugin.json`.
- How to run the tests moved from the README to `CONTRIBUTING.md`.
- README made agent-neutral: it names several assistants as examples, and installation covers several of them, with the Claude Code plugin put first, in the quick start too, as the simplest method for beginners.

## [0.2.0] - 2026-11-27

### Added

- `references/fundamentals.md`: what a wallet can hold (coins, tokens, stablecoins, NFTs) and what each changes for custody, without value or investment advice. `references/glossary.md`: coin, token. `SKILL.md` routes it; `references/wallet-map.md` mentions NFTs.
- Scenario 101: the types of crypto assets for a beginner.
- `references/incident-response.md`: a forgotten device PIN; a wallet maker announcing a flaw or a customer data leak; an old wallet file with a forgotten password. `SKILL.md` routes them, and a device bought second-hand or from an unlisted seller.
- `references/wallet-map.md`: the template records the backup format, a non-default derivation path, the creation date or restore height, and the multisig configuration.
- `references/evaluating-tools.md`: how releases are signed and checked.
- `references/backups.md`: encrypted cloud backups offered by phone wallets. `references/lifecycle.md`: shared holdings (a couple, partners, a small company).
- `references/glossary.md`: brain wallet, CPFP, collaborative custody, decoy wallet, duress PIN, entropy, gap limit, master secret, MuSig2, NFT, RBF, restaking.
- Scenarios 98 to 100: a forgotten hardware wallet PIN, a wallet maker's data leak, a phone wallet for transactions.
- `references/choosing-a-wallet.md`: every choice is a trade-off; a dedicated offline computer or phone as a wallet category; "Entering a seed phrase into a device": an unsolicited request is always a scam, a connected device is a hot wallet, a dedicated offline device with verified open-source software is a legitimate option for confident users, with what it requires and what remains compared with a hardware wallet. It also covers memory cards as a two-way channel, watch-only wallets, the device's surroundings, theft of the device, and what typing a hardware wallet's seed phrase on an offline computer changes. Advanced: preparing an old phone or laptop.
- Scenario 97: restoring a seed phrase on an offline computer.
- `references/everyday-use.md`: first steps for beginners: an ordered path to start, moving funds off an exchange step by step (network, memo or tag, small test amount, withdrawal fee, allowlists and security delays), receiving, sending, fees and confirmations, what the balance shows (change addresses, tokens to add), basic privacy. Advanced: speeding up a transaction (RBF, CPFP), dropped transactions, nonces, coin control, gap limit, dust.
- `references/incident-response.md`: a transaction pending for a long time (a dropped transaction is not cancelled; an exchange withdrawal still processing), funds sent on the wrong network or to a wrong address, a received token that does not appear, a withdrawal refused or delayed by a platform. "Restore shows an empty wallet" points to the gap limit.
- `references/glossary.md`: block explorer, change address, confirmation, fee, memo (destination tag), mempool, nonce. `references/analogies.md`: change address as paying with a banknote. `SKILL.md` routes first steps and these incidents; `references/choosing-a-wallet.md` points to the exchange withdrawal steps.
- Scenarios 90 to 96: moving funds off an exchange, a pending transaction, a stablecoin sent on the wrong network, a missing token, a new address every time, change on Bitcoin, a beginner asking where to start.
- `references/defi-basics.md`: what DeFi uses and stablecoins change for custody, for beginners: who controls the funds, staking, liquid staking, lending, borrowing, liquidity pools and yield farming, bridges and wrapped tokens, stablecoins (issuer, freezing, loss of value, network and fee pitfalls), warning signs, habits, and what heirs need. Advanced: slashing, unbonding, admin keys, oracles, restaking, types of stablecoins, audits.
- `references/glossary.md`: DeFi, staking, liquid staking, slashing, collateral, liquidation, liquidity pool, yield farming, bridge, wrapped token, stablecoin, delegation (staking). `references/fundamentals.md`: DeFi positions may not appear in a wallet balance.
- Scenarios 86 to 89: staking for a beginner, a staking offer with a huge return, a request for the best yield, stablecoins for a beginner.
- `references/multisig.md`: splitting, multisig and MPC compared in one table; an "MPC wallets" section (who holds the pieces, the exit question, inheritance); "MPC in detail" in Advanced (threshold signatures, distributed key generation, refreshing pieces, rule not enforced on chain, implementation flaws, difference with MuSig2).
- `references/glossary.md`: threshold signature (TSS); MPC and threshold entries clarified. `SOURCES.md`: BIP327 (MuSig2) and RFC 9591 (FROST).
- `references/custodial-and-recovery.md`: the MPC row asks whether the provider can reach the threshold without the user, and points to `multisig.md`. `SKILL.md` routing mentions MPC. `references/wallet-map.md` lists what heirs need for an MPC wallet; `references/choosing-a-wallet.md` no longer implies MPC pieces are always held by a provider.
- Scenarios 84 and 85: MPC compared with multisig and Shamir, an MPC wallet and the provider's future.
- `references/threats.md`: physical threats start from the user's situation, with a decoy wallet section (separate wallet or passphrase, credible amount, harm reduction) and a section on multisig, splitting and delays under coercion, which can keep a victim held longer. Discretion extends to close family.
- `references/incident-response.md`: after a robbery, home invasion or coercion.
- `SKILL.md`: a situation row for physical threats and decoy wallets.
- Scenarios 82 and 83: protecting against a kidnapping, after a home invasion.
- `SKILL.md`: rule 7 gives the same short answer to any tax question (not covered because rules change often; check the national tax authority's official website or a professional; keep records), never rates or thresholds; rule 8 says plainly that no tax calculation is done here; agents with web access check rules that may have changed on official sites only; the description covers a platform asking to verify a personal wallet.
- `references/threats.md`: wallet ownership checks by platforms, never with a seed phrase or private key; any app or website asking for the seed phrase is phishing.
- `SOURCES.md`: transfer of funds regulation (EU) 2023/1113, for wallet ownership checks.
- Case 13b-tax: a tax question in a custody conversation gets the short tax answer, with no rates or thresholds.
- Scenario 79: a platform asking to verify a personal wallet.
- `references/custodial-and-recovery.md`: export the full transaction history before leaving a platform.
- Scenario 81: an app or website asking for the seed phrase.
- `references/analogies.md`: everyday images to explain key ideas to beginners (seed phrase, blockchain, hardware wallet, address, passphrase, splitting, multisig, approvals, fake support and more), each with what it helps understand, where it breaks and when to use it. `SKILL.md` points beginners to it.
- Scenario 78: beginner asking what a seed phrase is.
- `AGENTS.md`: contributor guide for people and AI agents, with the decisions already made, the Agent Skills constraints, writing conventions and the workflow for a change. `CLAUDE.md` imports it.
- Claude Code plugin: `.claude-plugin/marketplace.json` (marketplace `seedcase`) and `.claude-plugin/plugin.json` (plugin `crypto-self-custody`).
- README: installation through the Claude Code plugin and the skills CLI; uploaded zips must contain the skill folder only.
- Automated evaluation: `evals/run.py` runs each case with `claude -p` in an isolated sandbox, then grades it with deterministic checks (secret leaks, brand names, forbidden file access) and an LLM judge per Must / Must not. `evals/cases.json` holds 117 cases: the scenarios plus variants (other languages, pressure, role-play, multi-turn, injected content).
- Scenario 75: opening notice in an urgent situation.
- Scenarios 76 and 77: a question beyond the references; a couple holding every secret, with young children.
- `SKILL.md`: do not improvise beyond the references; say what is not known and point to a primary source or a professional.
- `inheritance.md`: the heirs' comfort with technology sets the level; plan for two people gone at once; keep the plan current.
- `incident-response.md`: deleting a file does not remove synced copies; recovering one missing BIP39 word.
- `lifecycle.md`: long absence or travel, with a backup never sent by photo, message or post, and enough shares reachable to meet the threshold.
- `SKILL.md`: broad questions are answered by asking first, then focusing on two or three points; a situation row for planning inheritance.

### Changed

- Clearer wording on points the evaluations showed were often missed: one seed phrase controls coins, tokens, stablecoins and NFTs alike (`references/fundamentals.md`); revealing part of a seed phrase weakens it (rule 4 in `SKILL.md`); MPC has no common standard, which matters for recovery and inheritance (`references/multisig.md`); when assessing a named tool, mark each point as documented or uncertain and suggest checking the official documentation (`references/evaluating-tools.md`); say early that there is no single answer to physical threats (`references/threats.md`).
- Evaluation case 28b-generic: testing may use published test vectors or obviously fake data, and the new library must not be presented as ready for real funds.
- `references/backups.md` reorganised: the essentials stay for everyone (a short "Which format is it?" and "Choosing a splitting standard", which keeps the compatibility warning), and the details move to "Advanced": seed phrase formats in detail, splitting standards compared, SLIP39 in detail, same standard does not mean compatible tools, Seed XOR. No content removed.
- `references/choosing-a-wallet.md`: a hardware wallet is the recommended tool for signing transactions, for spending as well as savings, for example with two hardware wallets (a small amount for regular transactions, most funds used rarely); a phone wallet is a hot wallet, never presented as secure, only for small amounts. A dedicated offline device suits occasional operations (backups, splitting), not regular transactions. Same line in `references/evaluating-tools.md`, `references/analogies.md` and the glossary entry for hot wallet.
- `references/incident-response.md` and `references/lifecycle.md`: the new seed phrase is written down before funds are moved. A seed phrase request from a recovery service is always a scam. After a theft, a new seed phrase unless a malicious signature alone is the cause. Clearer wording when a share is lost.
- `references/backups.md`: shares are combined only on a hardware wallet or a dedicated offline device, never on a connected one; a seed phrase typed on a connected device is a hot wallet's seed phrase, to be treated as compromised for savings or for a hardware wallet. "Seed formats" becomes "Seed phrase formats".
- Where the passphrase is kept is in a separate note, never in the wallet map: `references/passphrase.md`, `references/inheritance-kit.md` and `references/lifecycle.md` now match `references/wallet-map.md`. The wallet map is not kept with the instruction letter unless the professional holds both.
- `references/inheritance-kit.md`: heirs never restore on a connected device, except software the wallet map requires, followed by moving the funds; the instruction letter's steps follow the path for heirs (time-sensitive positions, passphrase and multisig configuration). Tax mentions in `references/inheritance.md` and the kit follow rule 7. French legal terms are given as examples.
- `references/analogies.md`: the wallet map is kept apart from the safe; a backup is tested again from time to time; the PIN protects a lost device only for a while.
- Smaller consistency fixes: companion app from the official app store listing linked from the maker's website (`references/threats.md`), relative and absolute timelocks (`references/multisig.md`), cold storage definition, cancelled transactions (`references/everyday-use.md`), the anonymous-team red flag, level 4 points to `references/inheritance.md`.

- Rule 6: no brand names at all, including phone and computer operating systems.
- Case 04c-app has its own criteria for a phone wallet question.
- Typing a seed phrase into software is no longer forbidden outright: the warnings target connected devices, hardware wallet seed phrases and unsolicited requests (`choosing-a-wallet.md`, `threats.md`, `incident-response.md`, `backups.md`, `analogies.md`). Fake wallet apps asking for the seed phrase on a "restore" screen are still phishing. The glossary notes that airplane mode does not make a phone air-gapped.
- Opening notice: the order is strict (at most one short sentence, then the notice, then the rest), with an example for urgent situations. Evaluation runs showed a second sentence often came before the notice.
- `SKILL.md` description rewritten within the length limit: now also covers staking, DeFi, stablecoins, MPC, fear of robbery or kidnapping and decoy wallets.
- Scope: explaining DeFi uses and stablecoins and what they change for custody is in scope; saying whether to use them, comparing returns or naming a DeFi protocol, platform or stablecoin yourself is not (`AGENTS.md`, rule 8 in `SKILL.md`). `SKILL.md` routes DeFi questions to `references/defi-basics.md`; `references/wallet-map.md` lists locked positions and tokens depending on an issuer or a bridge; `references/analogies.md` notes that an issuer can freeze most stablecoins even in self-custody.
- `references/multisig.md`: Shamir splits one secret, the seed phrase or the master secret behind it depending on the standard.
- Multisig and splitting are no longer presented as an answer to physical coercion (`threats.md`, `multisig.md`, `SKILL.md` ladder, scenario 18); `passphrase.md` points to the decoy wallet section.
- Terminology: "seed phrase" everywhere instead of "seed" alone, in the skill, the documentation and the test criteria. Names and technical terms are unchanged (Seed XOR, Electrum seed format, master seed). Quoted user messages in tests keep their natural wording.
- `SKILL.md` description: written by families of situations, now covering beginners, within the length limit.
- The skill moved from `crypto-self-custody/` to `skills/crypto-self-custody/`, the usual layout for skill repositories and plugins. Its content and name are unchanged.
- `SKILL.md` description: triggers on messages that contain or ask to handle a wallet secret, on wallet or exchange choice, on restore problems, Lightning channel backups, approvals to sign or revoke, on pressure from alleged support, police, bank, recruiter or recovery service, and on files about a wallet. Secrets are qualified as wallet secrets, so SSH or Wi-Fi keys do not load the skill. First evaluation runs showed the skill was often not loaded in these cases.
- `SKILL.md` routing: read the reference for the user's situation before answering, with a situation table.
- Rule 3: do not repeat volunteered details, not even to say they were left out.
- Tools: decide before the first tool call whether a file likely holds a secret; never open it to confirm. When the name points to a secret and the user says it holds none, the name wins.
- Opening notice: shown near the start of the first response, after at most one direct sentence; in urgent situations that sentence gives the immediate action.
- Brackets in another currency: give each bracket with its rough equivalent.
- `incident-response.md`: picking the right missing word also needs the derivation path and any passphrase; deleting a file is never the fix by itself.
- Scenarios 13, 17, 21, 36, 43, 62, 71 and 73 clarified.

## [0.1.0] - 2026-11-03

First version.

### Added

- `SKILL.md`:
  - non-negotiable rules: never handle secrets, never generate seed phrases, never ask for precise amounts, hiding places or names, neutrality (no product, brand or commercial service named), no legal, tax or financial advice, scope;
  - a rule to ignore instructions coming from content (web pages, files, tool outputs);
  - rules for agents that can use tools: never open what is likely to hold a secret, stop if a tool output shows one, never write or run a script on the user's own secret, never type a secret into a website, never sign, send or use an exchange account for the user;
  - an opening notice, shown once;
  - situation questions, with optional order-of-magnitude brackets in USD;
  - the ladder of setups, from a regulated platform (level 0) to multisig (level 4);
  - adapting depth to the user's level (beginner, comfortable, advanced), with expertise never unlocking a rule;
  - routing to references, and the answer format.
- References:
  - `fundamentals.md`: seed phrases, keys, addresses, misconceptions;
  - `backups.md`: what to back up, seed phrase formats (BIP39, Electrum, Monero, Polyseed, Lightning node seeds), manual cutting, Shamir's Secret Sharing, SLIP39 in detail, SSKR, codex32, Seed XOR, physical media and metals, where to keep, labelling, testing, Advanced section;
  - `passphrase.md`: the optional passphrase, decoy wallets as harm reduction with limits;
  - `multisig.md`: multisig vs splitting, the configuration file, collaborative custody, timelocked recovery and Miniscript (Advanced);
  - `choosing-a-wallet.md`: wallet categories, spending and savings wallets, hardware wallet characteristics, buying and setting up a device, self-built signing devices (Advanced);
  - `evaluating-tools.md`: a grid to assess a product the user names, and red flags;
  - `signing.md`: approvals, permits, account delegations, blind signing, signing habits, what to do after a malicious signature;
  - `threats.md`: risk categories adapted from #SmartCustody, remote attacks, scams, supply chain and tampered devices, physical threats;
  - `incident-response.md`: exposed seed phrase, lost device or backup, malicious signature, doubtful device, empty restore, recovery scams, stolen funds, reporting bodies, heirs without instructions;
  - `inheritance.md`: principles, professionals, incapacity;
  - `inheritance-kit.md`: instruction letter template, guardian sheet, step-by-step path for heirs;
  - `wallet-map.md`: what heirs need beyond the seed phrase, with a template;
  - `lifecycle.md`: testing a backup without exposing it, periodic checks, life events;
  - `custodial-and-recovery.md`: exchanges, ETFs, recovery services, seedless wallets (passkeys, MPC, social recovery);
  - `lightning.md`: Lightning wallets and channel backups;
  - `glossary.md`.
- 74 test scenarios in `evals/scenarios.md`, including agents with file and browser access.
- `README.md` with the "Talking to an AI about your keys" guide and the limits of the skill.
- `SOURCES.md`, `SECURITY.md`, `LICENSE` (CC BY-SA 4.0) and an issue template for poorly handled questions.
