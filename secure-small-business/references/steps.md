# The steps, with menus and texts

Background for the assistant, from the free handbook by Office Software Marketplace, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

"Step" numbers are in steps.md, "check" numbers in checks-before-paying.md, prices and dates per tool in tool-cards.md, and the worksheet in what-goes-wrong.md.

The minutes are our estimates. Menu names come from help pages we read on 28 December 2026. Your screen can look different.

### Before step 1: start the slow part (5 minutes)

**Mac:** connect an external drive. Your Mac may erase it, so never use one with the only copy of something. Apple advises twice the storage of your Mac.

Open Apple menu > **System Settings > General > Time Machine** and click **Add Backup Disk**. Choose the drive and click **Set Up Disk**. Turn on **Encrypt Backup** and write that password on paper for now. The first backup starts by itself.

**Windows 10 or 11:** connect an external drive. Open **Control Panel > System and Security > Save backup copies of your files with File History** and click **Turn on**. It copies Documents, Pictures, Videos, Music and the Desktop.

Do your invoices live in another folder? Right-click it and choose **Include in library**. On Windows 11, first click **Show more options**.

**No drive?** Use an online backup tonight and put your invoice folder in it. IDrive's free plan holds 10 GB (read on 27 November 2026, not tested by us).

**Still on Windows 10?** Security updates stopped on 14 October 2025, unless you enrolled in Microsoft's extended program. That ends on 12 October 2027.

### Step 1. Give your mailbox its own password (45 minutes)

Start with the mailbox. Whoever can read your mail can reset the passwords of your other accounts. Stay signed in on one device until the check below works.

A password manager is an app that makes a different password for every account and remembers them all. You remember one.

**One catch with Chrome.** Its manager belongs to your Google account. Is Gmail also your mailbox? Then use your own five words there, as in the second row. A password from the manager would sit inside the thing it opens.

| Do this | You should see |
|---|---|
| **Pick a manager** and put it on your laptop and your phone. One browser everywhere? Its built-in manager is a good option. Otherwise take a separate app. Proton Pass has a free plan | A test login that you save on the laptop also shows on the phone |
| **Make the one password you will remember:** five words that have nothing to do with each other. Turn on recovery if the manager offers it. Write both on paper and keep them with your passport | You can type the five words twice without looking |
| **List everything that signs in to your mailbox:** phone, mail program, invoice program, website form | A short list |
| **Change your mailbox password,** at a web host in its control panel. Let the manager make it, at least 16 characters long, or use your five words in the Chrome case above. Then enter it in everything on your list | A test message reaches your phone, and a test invoice goes out |
| **Do the same** for the other key accounts below | Each account has its own password |
| **Change the rest** the next time you sign in there | The list shrinks |

```text
MY KEY ACCOUNTS (on paper, without the passwords)
Boxes: own password, second step, backup codes on paper
[ ] [ ] [ ] 1. Password manager
[ ] [ ] [ ] 2. Mailbox
[ ] [ ] [ ] 3. Bank and payments
[ ] [ ] [ ] 4. Domain and website
[ ] [ ] [ ] 5. Invoice program
[ ] [ ] [ ] 6. Newsletter or web shop
```

**The check.** Open a private window in your browser. Chrome calls it Incognito. Sign in to your webmail with the new password. Do the same on your phone.

Now look for reused passwords. None of your key accounts may be on the list. It only covers passwords that are saved in the manager.

- Chrome: **More > Passwords and autofill > Google Password Manager > Checkup**.
- Proton Pass: **Pass Monitor**. It worked on the free plan in our test on 7 December 2026.

**Moving from Chrome to another manager?** Chrome gives you a file that anyone can read, under **Google Password Manager > Settings > Export Passwords**. Import it in the new manager, then delete the file, also from the trash.

### Step 2. Add a second step at login (30 minutes)

After your password, the account asks for something only you have, such as your phone. A stolen password alone is then not enough. Other names for this are 2FA, MFA and two-step verification.

An authenticator app on your phone shows a fresh code each time. A passkey lets you sign in with your fingerprint, your face or your screen lock.

| Account | Where | Choose |
|---|---|---|
| Google | Google Account > **Security & sign-in > Turn on 2-Step Verification** | A passkey, or the Google prompt on your phone |
| Microsoft, personal | account.microsoft.com/security > **Manage how I sign in > Two-step verification** | An app or a passkey. Microsoft is ending text codes for personal accounts |
| Apple | **Settings >** your name **> Sign-In & Security** | Often on already. Add a second trusted number that is not on your iPhone |
| Mailbox at a web host | The host's control panel, or ask the host | Not offered? Then keep the long password, and add a second step to your host account |
| Your other accounts | Look under Security | An app if they offer it, else a text message |

A code by text message is weaker than an app, and much better than nothing.

**Print your backup codes.** They let you in when your phone is gone. In Google: **Security & sign-in > 2-Step Verification > Backup codes > Get backup codes**. You get ten, and each works once. Keep them with your passport.

Look for the same codes in your other accounts. Without a second way in, Microsoft can take 30 days to let you back, if it works at all.

**The check.** Stay signed in where you are. Open a private window and sign in to your mailbox. You should be asked for the second step. In Google, choose **Try another way** and type one code from the paper. It works? Cross out that code. It does not? Repair it from the window that is still open.

**While you are there,** open forwarding and filters in your mail settings. Does a rule send your mail to an address you do not know? Remove it. Not sure? Ask your host first.

### Step 3. Make it hard to send mail as your domain (30 minutes to start)

Skip this step if your address ends in gmail.com or another domain that is not yours.

Three DNS records work together. DNS is the public list that tells the internet where your website and mail live. You change it at your domain host, the company that sold you the domain.

- **SPF** lists the services that may send mail for your domain.
- **DKIM** puts a signature under each message.
- **DMARC** asks receivers what to do with mail that passes neither check for your domain, and where to send a daily report.

**Make a list first.** Write down every service that sends mail in your name: mailbox, invoice program, newsletter, web shop, contact form, booking page. Forget one, and its mail can end up in spam or be refused later.

**Make a mailbox for the reports,** such as dmarc@ at your own domain.

**Too technical?** Send this to your host or to the person who built your website, with your own domain and your list. When it is done, go to the check.

```text
Please send me the SPF, DKIM and DMARC records of our domain before you change anything. We need one SPF record that covers every service on this list, and DKIM for each of them. If there is a DMARC record, leave its policy as it is. If not, add one with p=none and reports to dmarc@example.com, 48 hours after SPF and DKIM began to work. Tell me when I can test.
```

**Doing it yourself? First look at what you have.** On a Mac, open Terminal with Spotlight. On Windows, open Start and type cmd. Then type these two lines with your own domain.

```text
nslookup -type=TXT example.com
nslookup -type=TXT _dmarc.example.com
```

| You see | Do this |
|---|---|
| One line with v=spf1 | Keep it. Is every service on your list in it? Ask each one what to add |
| Two lines with v=spf1 | The SPF check fails with two. Ask your host to merge them into one |
| No v=spf1 or no v=DMARC1 | Add it, see below |
| v=DMARC1 with p=none | A normal start. Keep it, do the check, and tighten it later |
| p=quarantine or p=reject | Good. Keep it, and do the check for each service on your list |

**Save a copy of every line before you change it.**

**SPF** is one TXT record, a line of text. On many hosts you type @ as its name. Use a line below only if that company runs your mailbox. Otherwise ask your host for its line, because a wrong one can stop your own mail.

```text
Google Workspace only:
v=spf1 include:_spf.google.com ~all

Microsoft 365 only:
v=spf1 include:spf.protection.outlook.com -all
```

A second service goes into the same line, before the last word. Google's SPF page has the text for Mailchimp, Shopify and more.

**DKIM** you switch on at your mail provider.

- Google Workspace: Admin console, **Apps > Google Workspace > Gmail > Authenticate email**. Make the record, add it at your domain host, come back and click **Start authentication**.
- Microsoft 365: it is off for your own domain until you turn it on. Go to security.microsoft.com, **Email authentication settings**, tab **DKIM**. You get two records to add at your domain host.

**DMARC** comes last, 48 hours after SPF and DKIM began to work. No record yet? Log in at your domain host, open the page for DNS records and add one. Type: TXT. Name: `_dmarc`. Value, with your own address for the reports:

```text
v=DMARC1; p=none; rua=mailto:dmarc@example.com
```

Run the second nslookup line again. New records can take up to 48 hours to work. Still nothing? Then your host may have added your domain name twice.

**The check.** Send one message from every service on your list to a Gmail address. Use a test invoice for the invoice program. Open each message in a browser. Next to Reply, click **More > Show original**. Search the text for `spf=pass`, `dkim=pass` and, once your record exists, `dmarc=pass`.

Only dmarc=pass is full proof. The other two can also pass for the service's own domain. Something fails? Ask that service for the right records.

**After five weeks,** read the reports and repeat the check. They are XML files, and EasyDMARC has a free reader for them on its site. Do you know every sender, and does every service pass? Then change p=none to p=quarantine. That asks receivers to put fakes in the spam folder.

**After ten weeks,** do the same again. All good? Then change it to p=reject, which asks them to refuse fakes. Does one service still fail? Repair that first, because the strict setting can also stop your own invoices.

The pace is ours, so that your monthly invoices have gone out at least once. Do you write to email discussion lists? Then stay on quarantine.

**A domain you own but do not mail from** gets two records, once your host confirms that nothing sends from it. SPF: `v=spf1 -all`. DMARC: `v=DMARC1; p=reject;`.

**What this does not stop:** a lookalike domain, such as your own name with "-billing" added, or mail from a stolen mailbox.

### Step 4. Put a warning on every invoice (10 minutes)

In 2025 the FBI received 24,768 complaints about business email fraud, with $3.05 billion in reported losses. Its first tip: check every request for new account details through a second channel, such as a phone call.

Put this in your invoice template, your email signature and your contracts.

```text
Our bank details do not change by email. If you get a message with a new account number, do not pay. Call us first, on the number you already have.
```

A supplier mails you a new account number? Call the number in your own files, not the one in the message.

**The check.** Send yourself an invoice and open it on your phone. You should see the warning next to the account number. Not there? Move it in the template and send another one.

### Step 5. Get two files back (20 minutes)

You work with copies, so leave the originals where they are. **On Windows,** Restore replaces the whole folder, and you cannot undo that. In this test folder it is safe. For a folder you use, click the arrow next to Restore and choose **Restore to...**.

| Do this | You should see |
|---|---|
| In Documents, make a folder "Backup check". Put in a copy of your last invoice and a text file with today's date. Online backup? Make it inside the folder you back up | Two files |
| Start a backup. Mac: **Back Up Now** in the Time Machine menu in the menu bar. Windows: **Control Panel > System and Security > File History > Run now** | The backup finishes |
| Delete the two copies and keep the folder | An empty folder |
| **Mac:** open the folder, open Time Machine with Spotlight, go back with the arrows, select both files, click **Restore** | Both files are back |
| **Windows:** right-click the folder and click **Restore previous versions**. Not there? First click **Show more options**. Pick the version with the time of your backup and click **Restore** | Both files are back |
| **Online backup:** download both files from it | Both files are back |
| Open both files | Today's date, and an invoice you can read |

**It did not work?** Your originals are still there. Check that this folder is in the backup, and that the backup ran after you made the files. On Windows 11, also install the latest updates.

**It worked?** Eject the drive, unplug it and put it in a safe place. Some viruses also reach a drive that stays connected.

The US cyber agency CISA advises three copies on two kinds of storage, with one of them away from your business. A synced folder does not count: Google Drive and a personal OneDrive account keep deleted files for 30 days.

**Not in this backup:** everything that lives only online, such as webmail, online bookkeeping and your website. Export it once a month and save the file in Documents.

### Step 6. Ask for your home address to be removed (30 minutes)

**First count.** Open a private window and search your full name plus your street. Write down the date and the pages that show your address.

| You live in | Start here, for free |
|---|---|
| California | **DROP**, at privacy.ca.gov/drop. One request goes to over 600 registered data brokers. It can take up to 90 days before you see the result |
| Another US state | Follow the opt-out link on each people search site that shows you. The FTC page in limits-and-sources.md links to lists of them |
| The European Union | Send the letter below. A company must answer within one month. It can refuse in some cases, and must then say why |
| Anywhere | **Results about you**, from Google, finds search results with your address, phone or email and lets you ask for their removal |

```text
Subject: Please delete my personal data

Please delete the personal data you hold about me, and stop selling or sharing it.

Name:
City:
Page that shows my details:

Please confirm in writing when this is done. If you refuse, tell me why. Use this message only to handle my request.
```

Give no more details than the page already shows, unless they ask you to prove who you are.

Google removes the search result, not the page itself, and not in every country.

**The check.** Do the same search after 90 days. Mark each page on your list: gone, still there or back.

Expect some to stay or come back. Opting out does not touch public records, says the US consumer agency FTC.

### Step 7. Put the follow-up in your calendar (5 minutes)

```text
Every week: make a backup. Unplug the drive when it is done.
Every month: export what lives only online (step 5).
In 2 days: no DMARC record yet? Add it with p=none (step 3).
In 5 weeks: read the reports, repeat the check. All good and still on p=none? p=quarantine.
In 10 weeks: the same again. All good? p=reject, or stay on quarantine.
Every 3 months: do the invoice drill. Search my name and street.
Once a year, a month before renewal: look up the new price of every tool I pay for.
```

**The check.** Open the calendar on your phone. Are the dates there?

### The invoice drill: could you still send a bill?

Do this every three months, or give this sheet to the person who sends your invoices. Write no passwords or codes on it.

| Check | Do this | Good |
|---|---|---|
| Mailbox | Sign in from a private window, with the second step | [ ] |
| Invoice | Send a test invoice to a Gmail address. Is the warning next to the account number? | [ ] |
| Domain, if you have one | In that message, click **More > Show original**. Does it say `dmarc=pass`? | [ ] |
| Backup | Get your last invoice back, as a copy in another folder. Can you read it? | [ ] |
| Supplier | One mails you a new account number. Can you find their phone number outside your email? | [ ] |

What failed: ______________ Who repairs it: ______________ Test again on: __________

### If it has already happened

| What happened | First thing to do |
|---|---|
| You or a customer paid into a wrong account | The one who paid calls the bank now and asks for a recall. In the US, also report it at ic3.gov |
| A stranger is in your mailbox | Change the password. Sign out devices you do not know. Remove forwarding rules you did not make. Then warn your customers |
| Your files are locked and someone wants money | Disconnect the laptop from the network and leave it on. Then call a professional |

Did customer data leak? You may have a duty to report it. Ask a lawyer or your data protection authority.
