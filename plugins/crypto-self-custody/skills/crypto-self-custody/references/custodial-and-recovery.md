# Custodial holding and recovery services

Not everyone needs, or is ready for, self-custody. This file covers the cases where someone else holds the keys, fully or partly.

## Leaving funds on an exchange or app

Level 0 of the ladder in `SKILL.md`. A reasonable choice in some situations, presented without judgement:

- small amounts (as a rough guide, the lowest bracket in `SKILL.md`, under about 1,000 USD), for which a full self-custody setup is disproportionate;
- beginners who would likely lose a seed phrase;
- frequent trading;
- people who do not want to carry the responsibility.

The trade-off: no seed phrase to lose, but the platform's risks. Platforms have failed, frozen withdrawals or been hacked, and users lost their funds or waited years.

Good practice:

- Prefer a platform authorised in the user's jurisdiction (in the European Union, under the MiCA regulation). Authorisation reduces risks, it does not remove them.
- Use an authenticator app or a security key, not SMS.
- Enable withdrawal address allowlists when available.
- Do not keep more on a platform than the user would accept to lose in a platform failure.
- List the platforms in the wallet map so heirs know where to make a claim (`wallet-map.md`).
- Before leaving a platform, or if it may close, export the full transaction history. It may be needed later for tax records.

Inheritance: heirs contact the platform with a death certificate and proof of inheritance. Procedures and delays vary.

## ETFs and similar products

Exposure to the price of crypto through a regulated security held in an ordinary brokerage account. No keys, no seed phrase, no self-custody question. Inheritance follows the rules for ordinary investments. If a user holds only this, tell them plainly that this skill's concerns do not apply to them.

## Recovery services from wallet makers

Some wallet makers offer to back up the seed phrase, often split into encrypted pieces held by several companies, recoverable after an identity check.

- **Benefit:** protection against losing every backup, with little effort.
- **Trade-offs:** the seed phrase leaves the device; trust in the companies and their jurisdiction; identity verification; subscription; the service must still exist when needed.
- **If the user does not turn it on:** with an optional service, no pieces are sent as long as the user does not activate it, according to how the maker describes it. What remains is trust in the firmware. This is not specific to these services: the firmware of any hardware wallet handles the keys, so the user relies on the maker for the version already installed as well as for each update. Refusing all updates does not remove this trust, and means missing security fixes. Open-source firmware, reproducible builds and independent audits make this easier to check, without removing the need for trust (`choosing-a-wallet.md`).
- **If that trust is gone:** it is not an emergency by itself. The user can calmly set up a device whose firmware suits them better, create a new seed phrase on it, test its backup, then send the funds there. Keep the old backup until everything has been moved. A message asking to type the seed phrase to activate or cancel such a service is a scam.

Some of these services have raised strong reactions in the self-custody community. Present the facts and the trade-offs, and let the user decide.

## Seedless wallets and other models

Some wallets have no seed phrase for the user to write down. That removes one risk and adds others.

| Model | How it works | Recovery depends on | Main questions |
|---|---|---|---|
| Passkey wallets | A passkey stored on the phone, often synced through the phone maker's account or a password manager. Depending on the wallet, it is a login to a provider, a way to unlock a key stored elsewhere, or the signing key itself. A passkey is tied to one website or app | The syncing account, the wallet provider, and that website or app still existing | What if that account is lost or locked? What is the passkey exactly? Phone makers' inheritance features may not include passkeys |
| MPC wallets | Signatures are produced jointly by parties holding key pieces, often the user's device and a company's server. In a well-designed setup, the full key never exists unless reconstructed for export | Usually the provider, and a backup of the user's piece (often in a cloud account) | Can the provider reach the threshold without the user? Can the user export a standard key if the provider disappears? Is the protocol published? See "MPC wallets" in `multisig.md` |
| Smart contract wallets with social recovery | The wallet is a contract. Designated people ("guardians") can approve replacing a lost key | The guardians, the contract, and the blockchain it lives on | Are the guardians diverse and reachable? Does the recovery work on every chain the user uses? |
| Collaborative custody | A service holds one key of a multisig | The service, for recovery and inheritance | See `multisig.md` |

For all of them:

- **Ask what happens if the company disappears**, if the user loses their phone, and if the user dies. If any answer is "it depends on the company", say so.
- **Inheritance is often harder.** A passkey, a cloud backup or a set of guardians may not pass to heirs easily. The wallet map must explain how recovery works (`wallet-map.md`).
- **These wallets usually work on specific blockchains.** Moving to another chain or another provider is not automatic.
- Use `evaluating-tools.md` for any specific product the user names.

Choosing guardians for social recovery follows the same logic as choosing guardians for shares (`backups.md`): different people, in different places, who are unlikely to collude, and who know their role.
