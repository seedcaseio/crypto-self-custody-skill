# Crypto self-custody: an AI skill

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Version](https://img.shields.io/github/v/release/seedcaseio/crypto-self-custody-skill)](CHANGELOG.md)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-blue.svg)](https://agentskills.io)
[![Security: A - Skills Directory](https://www.skillsdirectory.com/api/skills/seedcaseio-crypto-self-custody/badge)](https://www.skillsdirectory.com/skills/seedcaseio-crypto-self-custody)

An open skill that helps AI assistants give careful, neutral answers about crypto self-custody: whether to hold your own keys at all, and how to back up, protect, split and pass on a wallet's seed phrase.

It follows the open [Agent Skills](https://agentskills.io) format (a `SKILL.md` file plus reference files), supported by AI assistants such as Claude, ChatGPT or Codex, and by other compatible agents.

![A ladder of five setups, from level 0 (exchange or app) to level 4 (multisig with expert help). Choose the simplest level that covers your main worry.](docs/ladder.svg)

## Why this skill

Most AI skills about crypto operate wallets and handle keys. This one does the opposite: it never asks for, accepts or handles a secret. It explains options and their trade-offs, and leaves the choice to you.

**The skill collects nothing.** It is plain text read by your AI assistant: no telemetry, no account, and the skill itself makes no network call. If you ask, an assistant with web access may look up a public address on a block explorer (read-only), or check a rule that may have changed on an official government or regulator site; it treats what it gets back as untrusted data. What you type in a conversation is still stored by your AI provider, so never type a secret there (see "Talking to an AI about your keys").

## Installation

Use only one of these methods: installing it twice loads the skill twice.

**Claude** (web or desktop app), the simplest, with automatic updates. Open **Customize > Plugins**, search for "crypto self custody" and select **Add**. The plugin is then also available in Cowork, and in Claude Code when you are signed in to the same account.

**Claude Code**, from the terminal. Inside Claude Code:

```
/plugin marketplace add seedcaseio/crypto-self-custody-skill
/plugin install crypto-self-custody@seedcase
```

**Codex, Cursor and most other coding agents**, with the Skills CLI:

```
npx skills add seedcaseio/crypto-self-custody-skill
```

The Skills CLI is a third-party tool that collects anonymous usage data; set `DISABLE_TELEMETRY=1` to turn it off.

<details>
<summary>Other methods: manual copy, or apps with a skills settings page</summary>

The skill is the `plugins/crypto-self-custody/skills/crypto-self-custody/` folder. It works the same way in every assistant that supports Agent Skills.

**Manual copy.** Copy the `plugins/crypto-self-custody/skills/crypto-self-custody/` folder to your assistant's skills directory. Examples:

| Assistant | User skills directory |
|---|---|
| Codex | `~/.agents/skills/crypto-self-custody/` |
| Claude Code | `~/.claude/skills/crypto-self-custody/` |
| Other agents | See their documentation on Agent Skills |

**Apps with a skills settings page**, such as the ChatGPT desktop app: add the skill from their skills settings. Where an upload is asked for, zip the `plugins/crypto-self-custody/skills/crypto-self-custody/` folder itself, not the whole repository. Check the app's documentation, as the steps differ between apps and plans.

</details>

Then ask, for example:

> I keep my crypto on an exchange. Should I move it to my own wallet?

> My seed phrase is written on paper in a drawer. How can I protect it against fire and theft?

> I'd like my two children to be able to recover my funds if something happens to me, without either of them being able to access them alone today. What are my options?

## What it does, and what it never does

| It helps with | It never |
|---|---|
| Deciding whether self-custody suits you, and choosing a type of wallet | Asks for, accepts or repeats a seed phrase, passphrase, private key or share |
| Backing up a seed phrase: formats, media, passphrase, splitting, multisig | Generates a seed phrase or random words |
| Using a wallet safely: signing, approvals, scams, physical threats | Names or recommends a product, platform or stablecoin |
| Handling an incident: exposed seed phrase, lost device, forgotten PIN, theft | Gives investment, price, tax or legal advice |
| Passing it on: inheritance, the wallet map, letters for heirs and guardians | Asks for a precise amount, the exact place of a backup or the names of guardians |

<details>
<summary>Full list of topics</summary>

- What a seed phrase is, and common misconceptions
- Coins, tokens, stablecoins and NFTs: what each changes for custody
- Everyday analogies to explain the key ideas to beginners
- What to back up, and seed phrase formats beyond BIP39
- Paper, metal and other media: durability and risks
- The optional passphrase
- Splitting a seed phrase: manual cutting, Shamir's Secret Sharing, SLIP39, SSKR, codex32, Seed XOR
- Multisig, and how it differs from splitting
- Choosing a type of wallet, from phone apps to self-built signing devices
- How to assess a specific tool, without endorsing any
- Inheritance, wills, notaries and other professionals
- What heirs need beyond the seed phrase: the wallet map
- Templates: an instruction letter for heirs, a sheet for guardians, and a step-by-step path for heirs
- Signing safely: approvals, permits, blind signing
- Threats and scams, from phishing to physical coercion
- What to do in an incident
- Keeping a setup alive over the years
- Exchanges, ETFs, recovery services and seedless wallets
- Lightning backups, and timelocked recovery for inheritance

Out of scope: investing, trading, prices, tax rules, figures or calculations, legal advice.

</details>

## Principles

- **Never handle secrets.** The skill instructs the AI never to ask for, accept, repeat or generate a seed phrase, passphrase, private key or share.
- **Neutral.** No product is named or recommended. When a user asks about a specific tool, the AI assesses it with a published grid of criteria.
- **Proportionate.** Options are presented on a ladder, from simplest to most robust. The right level depends on the need and on an order of magnitude of what is at stake. A precise amount is never asked for.
- **No data collection.** The skill is plain text. It sends nothing anywhere.
- **Adapted to the user.** Plain answers for beginners, technical detail for those who want it. Expertise never unlocks a rule.
- **Safe with agents that use tools.** Agents that can read files, run code or browse are told never to open, write or process anything that may hold a secret, and never to sign or send for the user.

## Talking to an AI about your keys

Whether or not you use this skill, these rules apply to any conversation with an AI assistant about crypto.

**Never share:**

- your seed phrase, or any part of it;
- your passphrase;
- private keys, or shares and fragments of any of them;
- screenshots of a wallet app or a backup;
- the exact place where a backup is hidden;
- the names of the people holding your backups.

A conversation with an AI is stored on the provider's servers. Something typed there should be considered written down somewhere you do not control. If you have already shared a seed phrase, treat it as compromised: create a new wallet with a new seed phrase on a trusted device and move your funds.

**What is enough:**

- the type of wallet you use (exchange, phone app, hardware wallet);
- what worries you (losing access, theft, inheritance, travel);
- your situation in general terms (for example "two adult children, one lives abroad");
- if you wish, a rough order of magnitude of what is at stake (under 1,000 USD, up to 10,000 USD, up to 100,000 USD, more), never a precise amount.

## Updating

Corrections can change the advice the skill gives, so keep it up to date. Since the skill collects nothing, there is no way to notify you of a new version: watch the repository's releases on GitHub, or check `CHANGELOG.md` from time to time.

- **Claude:** nothing to do, new versions arrive automatically once published in the directory.
- **Claude Code plugin:** run `/plugin marketplace update seedcase`, or enable automatic updates for this marketplace.
- **Skills CLI:** run the `add` command again.
- **Manual copy or uploaded zip:** replace the folder, or upload the new zip, in the same way as the first time.

## Limits

The rules in this skill are instructions to an AI, not technical protections. An agent can make mistakes, and the skill may not be loaded at all in a given conversation. The only reliable protection is never to type or store a seed phrase on a connected device. See `SECURITY.md`.

## Contributing

Corrections and suggestions are welcome through issues and pull requests. Read `AGENTS.md` first: it lists the decisions already made (neutrality, secrets, scope), the writing conventions and the steps for a change. It applies to people and to AI agents alike. How to run the test scenarios is in `CONTRIBUTING.md`.

If the skill handled a question badly, open an issue with the "Poorly handled question" template. For issues that could be exploited against users, see `SECURITY.md`. Describe the situation in general terms and **never include a real seed phrase, passphrase, key or amount**.

## Author

Published by [seedcase.io](https://seedcase.io), which develops a seed phrase splitting tool. To keep this skill neutral, it does not name or recommend any product, including ours.

## Sources and credits

Standards, public authorities and background reading are listed in `SOURCES.md`. The risk categories in `references/threats.md` are adapted from chapter 3, "Adversaries", of *#SmartCustody* by Christopher Allen and Shannon Appelcline, © 2020 Blockchain Commons, LLC, licensed under CC BY-SA 4.0.

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), full text in `LICENSE`. You may share and adapt this skill, including commercially, with attribution and under the same license.

## Disclaimer

This skill provides general information, not legal, tax or financial advice. Rules on inheritance and digital assets vary by country. Consult a qualified professional for your situation.
