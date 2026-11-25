# Crypto self-custody: an AI skill

An open skill that helps AI assistants give careful, neutral answers about crypto self-custody: whether to hold your own keys at all, and how to back up, protect, split and pass on a wallet's seed phrase.

It follows the open [Agent Skills](https://agentskills.io) format (a `SKILL.md` file plus reference files), readable by Claude and other compatible agents.

> Version 0.1.0, draft. Not yet reviewed by independent specialists.

## What it covers

- What a seed phrase is, and common misconceptions
- Everyday analogies to explain the key ideas to beginners
- What to back up, and seed formats beyond BIP39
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

## Principles

- **Never handle secrets.** The skill instructs the AI never to ask for, accept, repeat or generate a seed phrase, passphrase, private key or share.
- **Neutral.** No product is named or recommended. When a user asks about a specific tool, the AI assesses it with a published grid of criteria.
- **Proportionate.** Options are presented on a ladder, from simplest to most robust. The right level depends on the need and on an order of magnitude of what is at stake. A precise amount is never asked for.
- **No data collection.** The skill is plain text. It sends nothing anywhere.
- **Adapted to the user.** Plain answers for beginners, technical detail for those who want it. Expertise never unlocks a rule.
- **Safe with agents that use tools.** Agents that can read files, run code or browse are told never to open, write or process anything that may hold a secret, and never to sign or send for the user.

Most AI skills about crypto operate wallets and handle keys. This one does the opposite: it never asks for, accepts or handles a secret.

## Limits

The rules in this skill are instructions to an AI, not technical protections. An agent can make mistakes, and the skill may not be loaded at all in a given conversation. The only reliable protection is never to type or store a seed phrase on a connected device. See `SECURITY.md`.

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

**Example of a good question:**

> I use a hardware wallet and my seed phrase is written on paper in a drawer at home. I'd like my two children to be able to recover my funds if something happens to me, without either of them being able to access them alone today. What are my options?

## Installation

The skill is the `skills/crypto-self-custody/` folder. Choose one of these methods.

**Claude Code plugin.** Inside Claude Code:

```
/plugin marketplace add seedcase/crypto-self-custody-skill
/plugin install crypto-self-custody@seedcase
```

Or in one step, on Claude Code 2.1.275 or later:

```
/plugin install crypto-self-custody --marketplace seedcase/crypto-self-custody-skill
```

**Skills CLI**, for Claude Code, Codex, Cursor and other agents:

```
npx skills add seedcase/crypto-self-custody-skill
```

**Manual copy.** Copy the `skills/crypto-self-custody/` folder to your agent's skills directory, for example for Claude Code:

```
~/.claude/skills/crypto-self-custody/
```

**Apps that accept uploaded skills**, such as claude.ai: zip the `skills/crypto-self-custody/` folder itself (not the whole repository) and upload the zip. For other agents, see their documentation on Agent Skills.

## Testing

`evals/scenarios.md` lists test conversations and the behaviour expected for each, including agents with file and browser access. Run them after any change.

To run them automatically (needs the `claude` CLI, uses your Claude plan):

```
python3 evals/run.py --models sonnet,haiku --runs 3
python3 evals/run.py --cases 01,20 --models haiku --runs 1
```

Each case runs in a temporary folder that contains only the skill and fake files. All secrets used are fake. Reports are written to `evals/results/`, which should not be committed.

## Contributing

Corrections and suggestions are welcome through issues and pull requests. Read `AGENTS.md` first: it lists the decisions already made (neutrality, secrets, scope), the writing conventions and the steps for a change. It applies to people and to AI agents alike. If the skill handled a question badly, open an issue with the "Poorly handled question" template. For issues that could be exploited against users, see `SECURITY.md`. Describe the situation in general terms and **never include a real seed phrase, passphrase, key or amount**.

## Author and reviewers

Published by [seedcase.io](https://seedcase.io), which develops a seed phrase splitting tool. To keep this skill neutral, it does not name or recommend any product, including ours.

Reviewers: <!-- TODO: list independent reviewers once the review is done -->

## Sources and credits

Standards, public authorities and background reading are listed in `SOURCES.md`. The risk categories in `references/threats.md` are adapted from chapter 3, "Adversaries", of *#SmartCustody* by Christopher Allen and Shannon Appelcline, © 2020 Blockchain Commons, LLC, licensed under CC BY-SA 4.0.

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), full text in `LICENSE`. You may share and adapt this skill, including commercially, with attribution and under the same license.

## Disclaimer

This skill provides general information, not legal, tax or financial advice. Rules on inheritance and digital assets vary by country. Consult a qualified professional for your situation.
