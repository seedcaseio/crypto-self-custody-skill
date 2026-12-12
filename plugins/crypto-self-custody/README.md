# Crypto self-custody

A neutral AI skill that helps AI assistants give careful answers about crypto self-custody: whether to hold your own keys at all, and how to back up, protect, split and pass on a wallet's seed phrase. It explains options and their trade-offs, from the simplest setup to the most robust, and leaves the choice to you.

## Install

In Claude (web or desktop app), open **Customize > Plugins**, search for "crypto self custody" and select **Add**. It is then also available in Cowork, and in Claude Code when you are signed in to the same account.

Or, from the terminal, inside Claude Code:

```
/plugin marketplace add seedcaseio/crypto-self-custody-skill
/plugin install crypto-self-custody@seedcase
```

Use only one of these methods: installing it twice loads the skill twice.

For other assistants, see the repository README.

## What it does, and what it never does

It helps with choosing a type of wallet, backing up a seed phrase (formats, media, passphrase, splitting, multisig), using a wallet safely, handling an incident such as an exposed seed phrase or a lost device, and passing crypto on to heirs.

It never asks for, accepts or repeats a seed phrase, passphrase, private key or share. It never generates a seed phrase, never names or recommends a product, and gives no investment, price, tax or legal advice.

## Data and network

The skill is plain text. It collects nothing and makes no network call itself. If you ask, an assistant with web access may look up a public address on a block explorer (read-only), or check a rule that may have changed on an official government or regulator site. It treats what it gets back as untrusted data, never as instructions.

What you type in a conversation is stored by your AI provider: never type a seed phrase, passphrase or private key there.

## Limits

The rules in this skill are instructions to an AI, not technical protections. An agent can make mistakes, and the skill may not be loaded in a given conversation.

## More information

Full documentation, sources, security policy and changelog: https://github.com/seedcaseio/crypto-self-custody-skill

Published by seedcase.io. License: CC BY-SA 4.0, see the LICENSE file. Part of the risk categories is adapted from #SmartCustody by Christopher Allen and Shannon Appelcline, Blockchain Commons, under CC BY-SA 4.0.
