# Lifecycle

A backup is not set up once and forgotten. Lives change, people move, devices and tools age.

## Testing a backup without exposing it

Many people write a backup and never test it. A copying mistake (a missing, misspelled or swapped word) then shows only on the day the backup is needed.

Testing means entering the words again and checking two things. Both matter:

1. **The words work as written.** Read them from the backup itself, word by word, never from memory, and the wallet accepts them.
2. **They open the same wallet.** The first receiving address is identical to the one noted at the start.

Accepted words are not enough: some mistakes go undetected, and a mistyped passphrase opens another, empty wallet with no error. Confirming a few words during the device's setup is not this test.

Test right after creating or changing a backup, then periodically. In an incident, move the funds first and test afterwards (`incident-response.md`).

- **Before sending funds**, note the first receiving address of the new wallet.
- **Restore on a spare device that holds no other wallet, or reset the device only before any funds are sent**, from the written backup (and the passphrase, if any), and check that the first receiving address is identical. Afterwards, reset the spare device, or protect it like the main one: it now holds the keys. Never reset the only device of a funded wallet to test a backup: if the backup has an error, the funds are lost. Some devices offer a backup check that does not erase them.
- **Do it on the hardware wallet itself, or on a spare one.** A dedicated offline device is an option for technically confident users (`choosing-a-wallet.md`, "Entering a seed phrase into a device"). Never type the seed phrase into a computer or phone connected to the internet for a test, with one exception below.
- **Exception: a phone wallet's own seed phrase.** It was created on that phone, so it can be entered again in the same official app, only while the wallet is empty: note the first receiving address, remove the wallet from the app, restore it from the written backup, and compare. Never do this with a hardware wallet's seed phrase, on a website or in another app. If the phone wallet already holds funds, do not remove it: create a new wallet, test its backup while it is empty, then move the funds.
- **If the test fails**, first check for a typing error, the passphrase, and that the same type of account is shown. A zero balance on the restored device does not mean the original wallet is empty: it may be showing another wallet. If it still fails and the original wallet never received any funds, start again with a new wallet and a new backup. If it has received funds, keep the working device and the old backup, never reset that device, and move the funds to a new wallet, created on another device, whose backup has been tested.
- **Already funded and never tested?** This is common, and worth fixing calmly: use a spare device or the device's own backup check, as above. With neither, get a second device from an official source, and do not reset the first one meanwhile.
  - If no first address was noted, look it up in the same account on the working device, or compare an address already used. Wallets often display a new address after each use, so a different current address does not mean the backup is wrong.
  - A device's own backup check may not cover the passphrase. Test its written copy too, by opening the wallet with it and comparing the address (`passphrase.md`).
- **For shares**, test reconstruction with several different subsets (for 2 of 3: A+B, A+C, B+C), not only one.
- **For multisig**, test that the configuration file plus the required keys rebuild the same wallet.

## Periodic check

Once a year is a reasonable rhythm. Check that:

- the backups are still legible and in place;
- the guardians are still reachable, willing, and know their role;
- the wallet map and instruction letter are up to date;
- the wallet software and the splitting tool are still maintained, or there is a plan if not;
- the passphrase backup is still where the separate note says (`wallet-map.md`);
- timelocked coins are refreshed well before their deadline;
- a Lightning node's channel backup has been copied after the last channel change.

## Life events that call for a review

- **Moving house:** backups at the old address, guardians farther away.
- **Separation or divorce:** a former partner may hold a share or know where backups are.
- **A guardian dies, falls out with the holder, or moves far away:** their share stays valid, and old and new shares cannot be mixed. If it may be lost or misused, make a new set and, depending on the threshold and the risk, move the funds to a new seed phrase first.
- **Birth, marriage, new heirs:** the plan may no longer match the wishes.
- **Significant change in the amount held:** the right level on the ladder may change (`SKILL.md`).
- **A wallet or tool is discontinued:** check in its documentation that the backups can still be used without it, or migrate. Never type a hardware wallet's seed phrase into a website, or a phone or computer connected to the internet, to check (`incident-response.md`).
- **Shared holdings (a couple, partners, a small company):** decide who can act alone, and what happens if one of them leaves or dies. A multisig with one key each is one option (`multisig.md`); for a company, get professional advice.
- **Any suspicion of exposure:** see `incident-response.md`.

## Long absence or travel

When the user will be away for months and does not want to carry the hardware wallet, present the options with their trade-offs:

- **Leave everything at home** and carry only a small spending wallet: simplest; the savings cannot be moved while away.
- **Restore on a new device abroad** from the backup: possible only if the user can reach the backup in person. A backup is never sent by photo, message, call or post, not even by a relative at home. Buy the device from its manufacturer, never restore on a borrowed, shared or internet-connected computer or phone, and expect border searches to make carrying a written seed phrase risky.
- **A passphrase** makes a lost or searched device or seed phrase backup less dangerous, since without the passphrase it opens nothing, provided the passphrase is strong. It must be remembered or kept separately. Adding a passphrase creates a new wallet: the funds must move to it, and its backup must be made and tested before leaving.
- **Shares in separate places**, with enough of them reachable from abroad to meet the threshold (for 2 of 3, two): robust, but needs to be set up and tested well before leaving.

Whatever the choice: test the setup before leaving, and update the wallet map so someone can act if something happens during the trip.

## When to start over with a new seed phrase

- Exposure or suspected exposure.
- A share in unknown hands.
- After a reconstruction done for a real need.
- When migrating to a different splitting scheme or multisig setup.

Starting over means: new wallet, new seed phrase, new backups written (and tested before any funds are sent, except in an incident), move funds, update the wallet map, then retire the old backups.

## Informing guardians

Guardians should know that they hold something important, how long to keep it, whom to give it to and when, and what not to do (not combine shares themselves, not reveal them). They do not need to know amounts or the other guardians' identities unless the plan requires it.
