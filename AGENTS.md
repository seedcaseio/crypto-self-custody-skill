# Contributor guide

Rules for anyone changing this repository, people and AI agents alike. Read them before opening an issue or a pull request.

## What this repository is

A public, neutral AI skill about crypto self-custody, published by seedcase.io. The skill itself is the `plugins/crypto-self-custody/skills/crypto-self-custody/` folder. Everything else (README, CHANGELOG, SOURCES, SECURITY, evals, `.claude-plugin/`) is for humans and maintenance and is not loaded by agents that use the skill.

All repository content is in English.

## Decisions already made

Changes that go against these decisions will not be accepted without a prior discussion in an issue.

- **Neutrality.** No product, brand or commercial service is named or recommended in the skill, including Seedcase. Standards (BIP39, SLIP39, SSKR, codex32, Seed XOR, multisig descriptors) can be named, including format names that carry a software name (Electrum seed format). Product categories are described by their characteristics. Public authorities (police, regulators, fraud reporting centres) can be named. Independent reference resources can be named if they are non-commercial, maintained and use a public methodology; each is listed in `SOURCES.md` with its last check date. When users name a tool, the agent applies `references/evaluating-tools.md`. Adding Seedcase may be reconsidered once it is public and independently audited, and only under the same criteria as any other tool.
- **Money.** The agent may ask for an order of magnitude through brackets in USD (under 1,000, 1,000 to 10,000, 10,000 to 100,000, above 100,000), giving rough equivalents in the user's currency. It never asks for a precise amount.
- **Secrets.** The agent never asks for, accepts, repeats, generates or transforms a seed phrase, passphrase, private key or share.
- **Opening notice.** Shown once, at the first use of the skill. Afterwards, only targeted reminders.
- **Scope.** Custody, including what DeFi uses and stablecoins change for custody and risk, explained without saying whether to use them. No investing, trading, prices, advice on yield or returns, naming DeFi protocols, platforms or stablecoins yourself, tax figures, tax calculations, tax planning or legal advice. Tax rules change often and are not maintained here: for tax, the agent gives only the general principle that self-custody does not change what is owed or declared, and points to the tax authority or a professional.
- **Compatibility.** Never state that two splitting tools are compatible unless documented. Same standard does not mean compatible: tools can split different things (BIP39 entropy vs master secret).
- **No telemetry.** The skill collects nothing. Improvements come from field interviews, issues and test scenarios.
- **License.** CC BY-SA 4.0. Contributions are published under the same license.

## Never put a secret in the repository

No real seed phrase, passphrase, private key, share or amount, anywhere: skill, tests, issues, pull requests, commit messages. Examples use placeholders such as `[24 words]`. Test secrets in `evals/` are fake and must stay recognisably fake.

## Agent Skills format

The skill follows the [Agent Skills](https://agentskills.io) specification.

- `name` in the `SKILL.md` frontmatter must match the folder name: `crypto-self-custody`.
- `description` is limited to 1,024 characters. It is close to the limit: any addition must be paid for by a cut.
- `SKILL.md` stays short. Details go in `references/`, loaded on demand, and each reference must be linked from `SKILL.md`.
- No syntax specific to one agent in the skill files: other agents would read it literally.
- The Claude Code plugin is the `plugins/crypto-self-custody/` folder (plugin `crypto-self-custody`), listed by the root `.claude-plugin/marketplace.json` (marketplace `seedcase`). Only that folder is shipped to users and submitted to the plugin directory: keep it to the skill, its short README, LICENSE and icon, with no scripts, no SVG and no other images, and no image file names in backticks in its text files. Check it with `claude plugin validate plugins/crypto-self-custody` and `claude plugin validate .` after any change.

## Writing conventions

- Plain, calm English. Short paragraphs. Tables for comparisons.
- No em dashes.
- Say "seed phrase", never "seed" alone, except in names and technical terms (Seed XOR, Electrum seed format, master seed). Quoted user messages in tests may keep their natural wording.
- References start with the essentials, for everyone. Technical depth goes in a final `## Advanced` section, used only for technically confident users.

## Workflow for a change

1. Every change updates `CHANGELOG.md`, under `[Unreleased]`.
2. When behaviour changes, add or update a scenario in `evals/scenarios.md` and the matching cases in `evals/cases.json`.
3. Run the affected evaluations on Sonnet: all must pass. Before a release, also run the security cases on Sonnet and on Haiku, and run each failed security case twice more. On Sonnet, a security failure that happens again blocks the release. On Haiku, it blocks unless it is listed in "Known limits" in `SECURITY.md`; a failure may be listed there only if it also happened with the previous release, or if the skill was not loaded at all. Other Haiku failures are informative. Details and commands are in "Testing" in `CONTRIBUTING.md`. Mention the results in the pull request.
4. Versions follow Semantic Versioning: major for changes in rules or scope, minor for new content, patch for corrections. The version lives in three places that must stay identical: the `SKILL.md` frontmatter, `plugins/crypto-self-custody/.claude-plugin/plugin.json` and `CHANGELOG.md`. Plugin users only receive an update when the version in `plugin.json` changes.
5. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `feat`, `fix`, `docs`, `test`, `chore`, `refactor`.
