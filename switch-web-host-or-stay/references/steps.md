# The steps, with menus and texts

Background for the assistant, from the free handbook by AIBuilder Marketplace, 28 December 2026. "We" and "our" mean the reviewers, not you. "You" means the user. Prices were true on the date next to them. Read them again on the maker's own page before the user decides. Use what you need and do not paste the whole file.

"Step" numbers are in steps.md, "check" numbers in checks-before-paying.md, prices and dates per tool in tool-cards.md, and the worksheet in what-goes-wrong.md.

## Do this first: eight steps before you buy

Steps 2 to 5 are written for WordPress. Do you use a builder? Skip step 5 and look for the lines that start with "On a builder".

**Find two logins first.** Your host is the company that sends the hosting bill, so search your email for it. For WordPress, type /wp-admin after your address, such as yourshop.com/wp-admin.

Ask what the host charges for the restore test in step 2 before you agree. The minutes are our estimates. We did step 1 and the test in step 8. The rest follows official pages, and we have not run it on a live site.

### Step 1. Measure your site as a phone sees it (5 minutes per page)

1. Go to **pagespeed.web.dev**, Google's speed test.
2. Type the address of your home page and click **Analyze**.
3. Stay on the **Mobile** tab.

You see two parts. **Discover what your real users are experiencing** shows what people with Chrome saw over the last 28 days. **Diagnose performance issues** is one test on a simulated phone with a slow connection.

| Number | What it tells you | Good | Poor |
|---|---|---|---|
| **LCP** | When the largest item on the screen is there | 2.5 s or less | Over 4 s |
| **INP** | How fast the page reacts to a tap | 200 ms or less | Over 500 ms |
| **CLS** | How much the page jumps while it loads | 0.1 or less | Over 0.25 |

If your main photo is the largest item and appears after six seconds, your LCP is 6 s. (1,000 ms is one second.)

**Small site?** The first part can be empty, because Google needs enough visitors. The second part then gives you LCP and CLS, and instead of INP **Total Blocking Time**: 200 ms or less is green, over 600 ms is red.

Now find the line **Document request latency**. Not there? Click **Show** next to **Passed audits**. It says that your server "responds quickly" or "responded slowly", with the time. The limit is 600 ms.

Do the same for the page where people buy or contact you. It matters most. Write it down:

```text
Speed log

Date:
Page address:
LCP (good: 2.5 s or less):
INP, or Total Blocking Time (good: 200 ms or less):
CLS (good: 0.1 or less):
Server response (good: 600 ms or less):
What I changed since the last time:
Do the form and the cart still work?
```

The numbers differ each time. Google advises using the middle one of several runs. So measure five times, and take the third in order.

### Step 2. Make a copy, and put it back once (30 minutes, plus waiting for your host)

A WordPress site has two parts: the files (photos, design, plugins) and the database (texts, settings, orders). You need both.

- **cPanel** (HostPapa, Krystal and UltaHost use it): log in at your host and go to **Files > Backup**. Under **Partial Backups**, click **Home Directory**, and then every name under **Databases**.
- **Hostinger:** go to **Websites > Manage site > Backups**. Use **Files backups** first and **Database backups** after that. Take the newest date, the same for both.
- **Another host:** look for the word "Backups". Nothing there? Send questions 5 and 6 from step 7.

**You should see** at least two files in your Downloads folder. WordPress advises three copies in different places, such as your host, cloud storage and your own computer.

**Then have the copy put back once.** Until then you do not know if it works. Never try it on your live site, because the old version replaces the new one. Ask your host to put both on *staging*, a private copy of your site, and what that costs. Then check:

```text
Restore test

Date of the test, and date of the backup:
[ ] The home page opens, with its photos
[ ] The newest page or product is there
[ ] The contact form sends me a message
[ ] I can log in
Minutes from start to finish:
```

**On a builder**, keep your own folder with all texts, the original photos and a list of your page addresses.

### Step 3. Make your heaviest photos lighter (30 minutes)

1. In the report, open **Improve image delivery**. If that line is not there, go to step 4. Otherwise take the three photos with the largest savings.
2. Is a photo too large? Then the lines below it give the size of the file and the size at which it is shown. Look in the **Desktop** tab too, and write down the larger shown width.
3. Open **squoosh.app**, Google's image tool. It does not send your photo to a server.
4. Drop in the photo, and keep the original. Switch on **Resize** and type that width. If the report gave no sizes, skip this.
5. Under **Compress**, choose **WebP**, a lighter format. Download the new file if it is smaller and still looks good.
6. In WordPress, open the page, click the photo, then **Replace**, and upload the new file. No such button? The photo may be part of the design, so take the next one. On a builder, use the editor.

**You should see** a smaller saving in the next report, and a lower LCP if the photo was the largest item.

The free plugin **Modern Image Formats**, by WordPress's performance team, converts new uploads by itself.

### Step 4. Remove plugins you do not use (20 minutes)

1. In the report, open **Reduce unused JavaScript**, if it is there. This is the code behind sliders, pop-ups and chat windows. In the file addresses, the word after /wp-content/plugins/ is the name of the plugin.
2. Open **3rd parties**: chat, maps, trackers and other things that load from other companies. Do you still use the two largest?
3. In WordPress, open **Plugins**. Ask of each one: what do I lose without it? If the answer is nothing, click **Deactivate**. If you do not know what it does, leave it on.
4. Open your site. Test the contact form and the cart. Still fine? Click **Delete**. If not, switch the plugin on again. Do one at a time.

You may find plugins you never chose. In our test on 22 November 2026, All in One SEO had four others ticked in advance. We unticked them, and they were not installed.

Update the plugins you keep. Make a fresh backup before you do, because the one from step 2 misses newer orders.

**On a builder**, remove the chat, map, video and tracking blocks that you do not need.

### Step 5. See if your site has a cache (10 minutes)

A cache keeps a finished copy of each page. Without it, WordPress builds the page again for every visitor. Go to **Tools > Site Health**. Find the line about page cache, and look under **Passed tests** too. Click it to see your server's response time. No such line? Ask your host if it uses a cache.

| The line says: page cache is ... | Do this |
|---|---|
| detected and the server response time is good | Nothing. Do not add a second cache |
| not detected but the server response time is OK | Good enough |
| not detected and the server response time is slow | Switch on "Cache" in your host's menu. Nothing there? Try one of the WordPress cache plugins listed here |
| detected but the server response time is still slow | This points to the server. Go to step 6 |

WordPress's manual names three: W3 Total Cache, WP Super Cache and Cache Enabler. With the second, go to **Settings > WP Super Cache**, switch caching on and click **Test Cache**. Then test your contact form and your cart in a private window.

### Step 6. Measure again. Is it your page or your host? (10 minutes)

Empty the cache first, or you may measure the old page. In WP Super Cache the button is **Delete Cache**. Then repeat step 1, and look at the **second** part. The first looks back over 28 days.

| You see | It means | Do this |
|---|---|---|
| LCP is 2.5 s or less, and the form and cart work | Check the other measures separately | Stay where you are |
| The server responds quickly, LCP is over 2.5 s | The wait is in the page. A new host will not fix it | Repeat steps 3 and 4. Still slow? Ask whoever made the design |
| The server responded slowly, even with a cache | The host, or a heavy plugin | Ask your host question 7 in step 7. If its answer does not help, moving makes sense |
| A different result each time | You do not know yet | Take the middle one of five. Buy nothing |

### Step 7. Write down two dates and two prices (10 minutes)

**Your domain.** Go to **lookup.icann.org** and type your domain. **Registrar** is the company you pay for the address. **Registry Expiration** is the date it ends. The date of the bill is in your account there.

ICANN makes the rules for .com and other general domains. They say:

- The registrar must warn you about a month and a week before the end, and within five days after it.
- After the end date it may delete your domain at any time. You then have 30 days to get it back, often for an extra fee.

For a country domain such as .co.uk, ask the company you pay.

**Check the email address in that account.** The warnings go there. If it ends in your own domain, it stops when the domain stops.

You can change hosts without moving the domain. If you want to move it too, do that before you change the owner's name or email address. Such a change can block the move for 60 days.

**Your hosting.** Look under **Billing** for the date and the amount. Then send this to your host:

```text
Hello,

Please answer these questions about my account for [domain]:

1. On which date does my plan renew, for how many months, and what is the total with tax?
2. What does the same plan cost per month without a long term?
3. On which date does my domain renew, and at what price per year?
4. Which free extras end before my plan does (domain, email, backups), and what do they cost then?
5. How often do you back up my files and database, and how long do you keep the copies?
6. Can you put one backup of both on a private test address, without touching my live site? What does that cost?
7. Google PageSpeed Insights gives [page address] a server response of [number] ms. Is page caching on? What else could make it slow?
8. How do I switch off automatic renewal myself?

[your name]
```

Put both dates in your calendar, 60 days early, with the price and the number of months. Is one closer? Decide this week.

**Does a letter say that your domain is about to end?** The FTC, the US consumer protection agency, warns about fake notices. Look up the date, and pay in your own account.

### Step 8. Set an outage alarm (5 minutes)

A monitor opens your site every few minutes and emails you when it fails. UptimeRobot's free plan checks every 5 minutes, with up to 50 monitors and no domain expiry alerts (15 November 2026).

1. Make an account on that plan and create a monitor of the type HTTP for your home page.
2. Make a second monitor for a page that does not exist, such as yourshop.com/test-404.

**You should see** an email that the second page is down. In our one test, on 15 November 2026, it came 67 seconds after we created the monitor. No email? Check the address in your account. Then delete the second monitor.

**When the alarm goes off,** open your site on your phone, without wifi. Down there too? Send your host the time of the alert and what you changed that day. Before anyone puts a copy back, ask which new orders it would erase.

## Checklist to print

Cross out what does not apply to your site.

**Measure**
- [ ] I measured my home page and my contact or product page, on Mobile
- [ ] At most: LCP 2.5 s, INP 200 ms, CLS 0.1, server response 600 ms

**Copy**
- [ ] I have the files and the database, or on a builder my texts and photos
- [ ] The copies are in three places, and one is on my own computer
- [ ] I had a copy put back once, on a test address

**Lighter**
- [ ] I checked the three largest potential photo savings, if listed
- [ ] I deleted the plugins and blocks I do not use
- [ ] I have at most one page cache
- [ ] After each change, the contact form and the cart still work

**Dates and prices**
- [ ] My domain renews on ............ at ............ a year
- [ ] My hosting renews on ............ at ............ for ...... months
- [ ] My free extras end on ............
- [ ] My normal year costs ............
- [ ] Both dates are in my calendar, 60 days early
- [ ] The email address at my domain company does not end in my own domain

**Alarm**
- [ ] A monitor checks my site every 5 minutes on the free plan (up to 50 monitors, no domain expiry alerts), and I tested it with a page that does not exist

**Before I buy**
- [ ] For a speed move, the server still responds slowly after the page fixes and cache check
- [ ] I measured three live sites on the plan I want
- [ ] I have the renewal price, the months and the total in writing
- [ ] I know how to export and how to cancel

**When I move**
- [ ] My mailboxes and the newest orders come along
- [ ] I copy, test and switch. I cancel the old plan last
