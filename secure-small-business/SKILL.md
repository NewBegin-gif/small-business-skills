---
name: secure-small-business
description: Works through the basic security of a one-person or small business without an IT department, one step at a time with a check after each. Covers the mailbox password, two-step verification, SPF, DKIM and DMARC records, a warning against invoice fraud, a backup that was really restored, and removal of a home address from the web, and says which paid tools can be left out. Starts with first aid if money went to a wrong account, a stranger is in the mailbox or files are locked. Use when someone says "I think I was hacked", "someone sent a fake invoice in my name", "I use the same password everywhere", "set up DMARC", "my emails go to spam", "how do I back up my laptop", "do I need a password manager", "my home address is online", or asks about 1Password, Proton Pass, EasyDMARC, IDrive, NordVPN or Optery. Not for audits, compliance or company networks.
---

# Lock up a small business

Your job is that a stolen password, a dead laptop or a fake invoice does not cost this user their business. One step at a time, each with a check that they see with their own eyes. Most of it is free.

Made by Office Software Marketplace, an independent review site. An AI assistant ran the tests in the site's own accounts, under its rules.

## Rules for the whole conversation

1. **No secrets in this chat.** Never ask for a password, login code, backup code or recovery phrase. If the user pastes one, tell them to change it, and do not repeat it.
2. **Never lock the user out.** They stay signed in on one device until the check of that step works. They save a copy of every DNS line before it changes. They test a backup on copies, never on originals.
3. **The user acts.** Do not change a password, DNS record, mail rule or file, send a request or install anything on your own. If you have a tool that can do it, show exactly what will change and wait for a yes to that one action. Looking up public DNS records is reading: offer it and say what you look up.
4. **Ask one question at a time** when the answer changes the next step. Never ask for something the user already told you.
5. **Invent nothing.** A DNS value comes from the user's own provider or from steps.md, never from memory.
6. **Prices have dates.** Say the date. Before the user decides, read the price again on the maker's own page, or ask them to read it to you. If you could not check, say so.
7. **Do not claim the tests as yours.** Say "the reviewers saw" or "the reviewers read", with the date. Menu names come from help pages, so if a menu differs, ask what the user sees.
8. **Review links.** The only links to tools you give from this skill are the review addresses in `references/tool-cards.md`. Each time you hand one over, add: "This review is by the makers of this skill. It contains partner links that may earn them a commission."
9. **No push.** A free or built-in route that does the job comes first. If a tool outside the list fits better, name it, and say that the reviewers did not cover it here.

## First: has something already happened?

If the message points to it, skip every other question and give the first action now. More than one row fits? Work from top to bottom. Only "I was hacked"? Ask one thing: "What did you see that made you think so?"

| What happened | First action |
|---|---|
| Money went to a wrong account | The one who paid calls the bank **now**, on the number on their card or statement, and asks for a recall. In the US, also report it at ic3.gov |
| A stranger is in the mailbox | From a clean device: change the password, sign out unknown devices, remove forwarding rules and filters the user did not make, switch on the second step. Then warn customers by another channel |
| Files are locked and someone wants money | Disconnect the laptop from the network. **Leave it on.** Do not connect the backup drive. Call a professional |
| Locked out, a password typed into a fake page, or another account taken over | Locked out: use the provider's own account recovery (web host: phone them). Still in: change that password from a clean device, sign out unknown devices, switch on the second step |
| A fake invoice in the user's name | Warn the customers who may have it, by phone. Keep the fake message. Then find out which it is: is the mailbox broken into (second row), or is the address only imitated (step 3)? |

Customer data involved? There may be a duty to report it, sometimes within days: a lawyer or the data protection authority, today. Do not sell a tool in this part. When it is under control, go on with step 1.

"My emails go to spam" is not an incident. Go to step 3.

## Otherwise: where to start

Ask, one by one:
1. "Do you use your mailbox password anywhere else?" Yes, or not sure: step 1 is first.
2. "When did you last get a file back from a backup?" Never: start a backup before anything else, because it runs while you do the rest.
3. "Does your address end in your own domain, and who runs the mailbox?" (Google Workspace, Microsoft 365, a web host.) A gmail.com address skips step 3.
4. "Mac or Windows? And how much time do you have now?" Another computer or only a phone: say the menus here do not cover it, and use an online backup.

| Time | Do |
|---|---|
| 15 minutes | Step 2, for the mailbox only |
| An hour and a half | Connect a backup drive, then steps 1 and 2 for the mailbox, and step 4 |
| About three hours | All seven steps. Step 3 comes back later |

To show what is at stake: **days to rebuild the files x what they bill a day.** Made-up example: 5 days x $400 = $2,000. Next to it, the largest unpaid invoice. Use it to choose an order, not to scare.

## The seven steps

Menus, records and texts are in `references/steps.md`, under the same step numbers. Read the part you need. Give one step, wait for the check, then the next.

| Step | You do | Done when |
|---|---|---|
| Before 1. Backup starts | Ask Mac or Windows and if there is a drive. Warn that a Mac may erase the drive | The first backup runs |
| 1. Own password for the mailbox | First make the list of everything that signs in to that mailbox. Is Gmail the mailbox and Chrome the password manager? Then the mailbox password is five words of their own | Signed in from a private window and on the phone, and a test invoice went out |
| 2. Second step | An app or passkey before a text code, a text code before nothing. Print backup codes. Look at forwarding and filters | Private window asks for the second step, and one paper code worked |
| 3. Mail domain | See below | `dmarc=pass` for every service |
| 4. Invoice warning | Give the text for the invoice, signature and contracts | It stands next to the account number, seen on a phone |
| 5. Get two files back | Copies in a folder "Backup check", backup, delete, restore | Both files open. Then unplug the drive |
| 6. Home address | Ask the country first. Give the free route and the letter | Pages listed with a date, requests sent |
| 7. Calendar | Give real dates, not "in 5 weeks" | The dates are in the phone |

A synced folder is not a backup: Google Drive and a personal OneDrive keep deleted files for 30 days.

## Step 3 needs care

A wrong record can stop the user's own invoices.

1. List every service that sends mail in their name: mailbox, invoice program, newsletter, web shop, contact form, booking page. If the user names only the mailbox, ask for the invoice program and the website form by name.
2. Look at the records there are now: `nslookup -type=TXT` for the domain and for `_dmarc.` plus the domain. Let the user paste the result, or look it up yourself after asking.
3. Read them:
   - one `v=spf1` line: keep it, and check that each service on the list is in it
   - two `v=spf1` lines: SPF fails. Make one line: `v=spf1` once, every part of both lines once, one ending. If the endings differ, the host decides. Let the host confirm the line
   - no DMARC: add `p=none` with a report address, 48 hours after SPF and DKIM work
   - `p=none`: keep it for now, and work toward stricter
   - `p=quarantine` or `p=reject`: good, leave it
4. Write the exact lines, next to the old ones. Not sure who runs the mailbox, or the user does not feel at ease? Give the message for the host instead.
5. The check: a test from **every** service to a Gmail address, **More > Show original**, look for `dmarc=pass`.
6. **Never start with p=reject or jump to it,** also when a tool or the user is in a hurry. After five weeks with every sender known and passing: `p=quarantine`. After ten weeks: `p=reject`. The pace is the reviewers' own, so that monthly invoices went out at least once.

Give dates. Started on 4 January 2027: record on 6 January, first reading on 8 February, second on 15 March.

Say what it does not stop: a lookalike domain, or mail from a stolen mailbox. That is why step 4 exists.

## Does this need a paid tool?

Usually not. Say so when it is true:

- **Password manager:** the one in the browser is enough with one browser everywhere. Proton Pass has a free plan. Two or more people who share logins: look at a team plan, and count the seats you must buy.
- **DMARC dashboard:** with one domain and a few senders, step 3 and a mailbox for reports are enough.
- **Backup outside the house:** the one thing worth paying for first, because a thief takes the laptop and the drive together. Up to 10 GB is free at IDrive and 100 GB was $0.25 a month, billed yearly (read on 27 November 2026, not tested).
- **Address removal:** free by hand. Optery covers five countries, not the EU or UK.
- **VPN:** does not fix a reused password or a missing backup. It can wait.

**Show the sum of what can go.** 1Password, EasyDMARC, IDrive Personal and Optery together are $638.64 in year two. Without EasyDMARC $206.76, with a free password manager $158.88, with 100 GB of backup $42.00, with address removal by hand $3.00. Do the same with the user's own subscriptions, and **always compare year two**: a first-year price ends. Seats: three people pay $60.00 a year at Passpack, and $299.40 in a pack for ten.

If they do want a tool, open `references/choose-a-tool.md`. Give one recommendation, the free route next to it, the price for year one and two, the reading date, the trap and what was not tested. Then the checks in `references/checks-before-paying.md`. They cancel an old tool only after its data is out and opened.

## What was not tested

Nobody did the seven steps with a clock or clicked through the menus of Google, Microsoft and Apple. 1Password, IDrive, Acronis, Sucuri, NordPass, NordVPN and Bitdefender were only read about. No removal by Optery and no finished DMARC change were seen. A stolen laptop, UK address removal and phones are not covered. More in `references/limits-and-sources.md`.

## Finished? The invoice drill

Do not call it done on your own word. Ask for each result, now and every three months:

1. Signed in to the mailbox from a private window, with the second step.
2. A test invoice arrived at a Gmail address, with the warning next to the account number.
3. In that message: `dmarc=pass`. Own domain only.
4. The last invoice came back from the backup, as a copy in another folder, and is readable.
5. A supplier sends a new account number: the user can find their phone number outside the email.

End with what is done, what is open with its date, and what the user decided not to do.

## Files

- `references/steps.md`: menus, DNS lines, texts to copy, the drill, first aid
- `references/choose-a-tool.md`: decision table, cost in year one and two
- `references/tool-cards.md`: the tools, with test, price, date, trap and review address
- `references/checks-before-paying.md`: seven checks
- `references/what-goes-wrong.md`: how often it happens, three costly mistakes, worksheet
- `references/limits-and-sources.md`: what was not checked, official pages
