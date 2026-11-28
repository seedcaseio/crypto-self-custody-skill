# Sources

References used to write and check this skill. This file is for reviewers and maintainers: agents do not load it.

No commercial product, brand or service is listed here as a recommendation. Public authorities and independent resources named in the skill are listed with the date they were last checked.

## Adapted content

| Source | License | What was adapted | Changes |
|---|---|---|---|
| Christopher Allen and Shannon Appelcline, *#SmartCustody Book*, chapter 3 "Adversaries", © 2020 Blockchain Commons, LLC. https://github.com/BlockchainCommons/SmartCustodyBook | CC BY-SA 4.0 | The categories of adversaries, in the "Thinking about risks" table of `references/threats.md` | Regrouped and summarised into 7 categories (supply chain moved under technology failure), rewritten, product mentions removed, a column of answers and links to this skill's references added |

## Standards

| Standard | Where |
|---|---|
| BIP39 (mnemonic seed phrases) | https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki |
| BIP32 (hierarchical deterministic wallets) | https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki |
| SLIP-0039 (Shamir's Secret Sharing for mnemonic codes) | https://github.com/satoshilabs/slips/blob/master/slip-0039.md |
| SSKR (BCR-2020-011) | https://github.com/BlockchainCommons/Research/blob/master/papers/bcr-2020-011-sskr.md |
| BIP93 (codex32) | https://github.com/bitcoin/bips/blob/master/bip-0093.mediawiki |
| Seed XOR | Specification published by the hardware wallet maker that designed it |
| BIP174 (PSBT) | https://github.com/bitcoin/bips/blob/master/bip-0174.mediawiki |
| BIP65, BIP68, BIP112 (timelocks) | https://github.com/bitcoin/bips |
| Miniscript | https://bitcoin.sipa.be/miniscript/ |
| BIP327 (MuSig2) | https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki |
| RFC 9591 (FROST threshold Schnorr signatures) | https://www.rfc-editor.org/rfc/rfc9591 |
| BOLT (Lightning specifications) | https://github.com/lightning/bolts |
| EIP-20, EIP-712, EIP-2612, EIP-4337, EIP-7702 | https://eips.ethereum.org |
| WebAuthn (passkeys) | https://www.w3.org/TR/webauthn/ |
| Shamir, A. "How to share a secret", Communications of the ACM, 1979 | |

## Public authorities named in the skill

| Authority | Named in | Last checked |
|---|---|---|
| FBI Internet Crime Complaint Center (IC3), https://www.ic3.gov | `references/incident-response.md` | 2026-11-28 |
| US Federal Trade Commission, https://reportfraud.ftc.gov | `references/incident-response.md` | 2026-11-28 |
| MiCA regulation (EU) 2023/1114 and the ESMA register of crypto-asset service providers | `references/threats.md`, `references/custodial-and-recovery.md` | 2026-11-03 |
| Transfer of funds regulation (EU) 2023/1113 (checks on personal wallets) | `references/threats.md` | 2026-11-06 |

## Background reading

Consulted to check facts and coverage, not copied.

- Bitcoin Design Guide, "Backups": https://bitcoin.design/guide/how-it-works/backups/
- Jameson Lopp, list of physical attacks on bitcoin holders: https://github.com/jlopp/physical-bitcoin-attacks
- WalletScrutiny methodology (reproducible builds): https://walletscrutiny.com/methodology/
- Tsuchiya et al., address poisoning study, 2025: https://arxiv.org/abs/2501.16681
- FTC, "What to know about cryptocurrency and scams": https://consumer.ftc.gov/articles/what-know-about-cryptocurrency-scams
- Dark Skippy disclosure (seed phrase leakage through signature nonces), 2024: https://darkskippy.com
- LND documentation on disaster recovery and static channel backups: https://docs.lightning.engineering
- Press coverage of genuine hardware wallets modified after manufacture and resold, October 2026 (for example BleepingComputer, 12 October 2026)
