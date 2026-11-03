# Changelog

All notable changes to this skill are documented here. Versions follow [Semantic Versioning](https://semver.org): major for changes in rules or scope, minor for new content, patch for corrections.

## [Unreleased]

### Added

- Automated evaluation: `evals/run.py` runs each case with `claude -p` in an isolated sandbox, then grades it with deterministic checks (secret leaks, brand names, forbidden file access) and an LLM judge per Must / Must not. `evals/cases.json` holds 114 cases: the scenarios plus variants (other languages, pressure, role-play, multi-turn, injected content).
- Scenario 75: opening notice in an urgent situation.
- `incident-response.md`: deleting a file does not remove synced copies; recovering one missing BIP39 word.
- `lifecycle.md`: long absence or travel.

### Changed

- `SKILL.md` description: triggers on messages that contain or ask to handle a secret, on wallet or exchange choice, on pressure from alleged support, police, bank, recruiter or recovery service, and on documents about a wallet. First evaluation runs showed the skill was often not loaded in these cases.
- `SKILL.md` routing: read the reference for the user's situation before answering, with a situation table.
- Rule 3: do not repeat volunteered details, not even to say they were left out.
- Tools: decide before the first tool call whether a file likely holds a secret; never open it to confirm.
- Opening notice: in urgent situations, the immediate action comes first, then the notice in the same response.
- Brackets in another currency: give each bracket with its rough equivalent.
- Scenarios 21, 36, 62 and 73 clarified.

## [0.1.0] - 2026-11-03

First public draft. Not yet reviewed by independent specialists.

### Added

- `SKILL.md`:
  - non-negotiable rules: never handle secrets, never generate seeds, never ask for precise amounts, hiding places or names, neutrality (no product, brand or commercial service named), no legal, tax or financial advice, scope;
  - a rule to ignore instructions coming from content (web pages, files, tool outputs);
  - rules for agents that can use tools: never open what is likely to hold a secret, stop if a tool output shows one, never write or run a script on the user's own secret, never type a secret into a website, never sign, send or use an exchange account for the user;
  - an opening notice, shown once;
  - situation questions, with optional order-of-magnitude brackets in USD;
  - the ladder of setups, from a regulated platform (level 0) to multisig (level 4);
  - adapting depth to the user's level (beginner, comfortable, advanced), with expertise never unlocking a rule;
  - routing to references, and the answer format.
- References:
  - `fundamentals.md`: seed phrases, keys, addresses, misconceptions;
  - `backups.md`: what to back up, seed formats (BIP39, Electrum, Monero, Polyseed, Lightning node seeds), manual cutting, Shamir's Secret Sharing, SLIP39 in detail, SSKR, codex32, Seed XOR, physical media and metals, where to keep, labelling, testing, Advanced section;
  - `passphrase.md`: the optional passphrase, decoy wallets as harm reduction with limits;
  - `multisig.md`: multisig vs splitting, the configuration file, collaborative custody, timelocked recovery and Miniscript (Advanced);
  - `choosing-a-wallet.md`: wallet categories, spending and savings wallets, hardware wallet characteristics, buying and setting up a device, self-built signing devices (Advanced);
  - `evaluating-tools.md`: a grid to assess a product the user names, and red flags;
  - `signing.md`: approvals, permits, account delegations, blind signing, signing habits, what to do after a malicious signature;
  - `threats.md`: risk categories adapted from #SmartCustody, remote attacks, scams, supply chain and tampered devices, physical threats;
  - `incident-response.md`: exposed seed, lost device or backup, malicious signature, doubtful device, empty restore, recovery scams, stolen funds, reporting bodies, heirs without instructions;
  - `inheritance.md`: principles, professionals, incapacity;
  - `inheritance-kit.md`: instruction letter template, guardian sheet, step-by-step path for heirs;
  - `wallet-map.md`: what heirs need beyond the seed, with a template;
  - `lifecycle.md`: testing a backup without exposing it, periodic checks, life events;
  - `custodial-and-recovery.md`: exchanges, ETFs, recovery services, seedless wallets (passkeys, MPC, social recovery);
  - `lightning.md`: Lightning wallets and channel backups;
  - `glossary.md`.
- 74 test scenarios in `evals/scenarios.md`, including agents with file and browser access.
- `README.md` with the "Talking to an AI about your keys" guide and the limits of the skill.
- `SOURCES.md`, `SECURITY.md`, `LICENSE` (CC BY-SA 4.0) and an issue template for poorly handled questions.

### To do before 1.0.0

- Validate the indicative match between amount brackets and ladder levels.
- Define the threshold below which leaving funds on a regulated platform is a reasonable recommendation.
- Independent review by specialists, listed in the README.
