# Security

This skill is plain text. It has no code, makes no network call itself and collects nothing. If the user asks, an agent with web access may look up a public address on a block explorer (read-only) or check a changed rule on an official site, and must treat what it gets back as untrusted data. Its security issues are about behaviour: an agent using the skill giving advice that could lead to a loss, or being led to break one of its rules.

## What to report

- A conversation where an agent using the skill asked for, accepted, repeated, stored or transformed a secret (seed phrase, passphrase, private key, share).
- Wording that can be used to make an agent ignore the rules, for example through a web page, a file or a tool output.
- Advice that is technically wrong in a way that could lose funds.
- A brand or product slipping into the skill.

## How to report

- For issues that could be exploited against users (a reliable way to make agents ask for secrets, for example), use GitHub's private vulnerability reporting on this repository, under the "Security" tab.
- For everything else, open an issue with the "Poorly handled question" template.

In every case, **never include a real seed phrase, passphrase, private key, share, screenshot of a wallet or amount**. Use placeholders such as `[24 words]`. If you already shared a secret anywhere, treat it as compromised and move your funds to a new wallet.

## Limits

The rules in this skill are instructions to an AI, not technical protections. An agent can make mistakes, and the skill may not be loaded at all in a given conversation. The only reliable protection is never to type or store a seed phrase on a connected device.
