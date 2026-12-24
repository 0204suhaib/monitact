<div align="center">

<img src="assets/hero.png" alt="Monitact: your money, splits and debts in one calm Android app. Three phone screens show Home with available cash, Splits with what friends owe, and Trends with daily spending." width="100%" />

<br />

[![Download the latest APK](https://img.shields.io/badge/Download-Latest_APK-0E8F6B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/0204suhaib/monitact/releases/latest)
&nbsp;
[![Latest version](https://img.shields.io/github/v/release/0204suhaib/monitact?style=for-the-badge&label=Version&color=08543F)](https://github.com/0204suhaib/monitact/releases/latest)
&nbsp;
[![Android 8.0 and newer](https://img.shields.io/badge/Android-8.0%2B-3B4A44?style=for-the-badge)](#install)

**Monitact keeps your money, your shared bills and what friends owe you in one place.**<br />
It reads your bank texts on the phone, so there's almost nothing to type, and nothing goes to a cloud.

No account &nbsp;·&nbsp; No server &nbsp;·&nbsp; No ads &nbsp;·&nbsp; No tracking

</div>

---

> [!NOTE]
> **Monitact is in beta.** It's used every day, but things still change between versions. Make a
> backup (**More → Settings → Backup & restore**) before a big update, and keep the file somewhere safe.

## A closer look

<img src="assets/feature-capture.png" alt="Automatic capture: a bank text being checked before it's saved, next to the Transactions list for the month." width="100%" />

- Pick the apps your bank alerts arrive in, and each alert becomes a payment with the merchant,
  category and card already filled in.
- Foreign-currency payments are converted at that day's rate.
- Anything Monitact isn't sure about waits for you to check it, and every correction teaches it.

<br />

<img src="assets/feature-splits.png" alt="Splits and debts: open splits with what's owed, a weekend trip split four ways with each person's share, and the People page with who owes whom." width="100%" />

- Split a bill item by item, equally, in portions or by exact amounts, and see each person's share at a glance.
- Tick people off as they pay you back, and export a tidy PDF to send round.
- Debts with friends sit beside your splits, with a running total for each person.

<br />

<img src="assets/feature-trends.png" alt="Trends and budgets: daily spending for the month with categories below, and budgets tracked against an even pace to the end of the month." width="100%" />

- Spending over the last month, six months, a year or any dates you pick, broken down by category.
- Budgets show your pace, so you can see an overspend coming before it happens.
- A short review of each month and each year, in one look.

<br />

<img src="assets/feature-home.png" alt="Home and investments: available cash and safe-to-spend on the Home screen, and investments with their value and gain since buying." width="100%" />

- A Home screen you arrange yourself: move, resize and hide any card.
- Shares, gold and anything else you hold, with prices kept up to date.
- Savings goals, recurring bills and what's due before payday.

<br />

<img src="assets/privacy.png" alt="Private by design: no account, no server, no ads, no tracking, encrypted backups and app lock." width="100%" />

## Everything it does

| | |
|---|---|
| **Accounts and cards** | Current, savings, cash and credit cards, with what's due and when. |
| **Transactions** | Every payment and income, with categories, merchants and logos. Search and filter by any date range. |
| **Bank messages** | Optional. Monitact reads bank alerts from the apps you choose and adds the transactions for you. |
| **Statement import** | Bring in past transactions from a bank statement. |
| **Budgets** | Monthly limits per category, with your pace so far. |
| **Recurring bills** | Subscriptions and bills, and what's coming up before payday. |
| **Splits and debts** | Split a bill with friends, see who owes whom and settle up. |
| **Savings goals** | Save a fixed amount, or a share of every income or of your salary. |
| **Investments** | Shares, gold and anything else you hold, with prices and how they've done since you bought. |
| **Trends** | Where your money came from and where it went, over any period. |
| **Reviews** | Your month and your year, in one look. |
| **Home screen** | A dashboard you arrange yourself, plus home-screen widgets. |
| **Currencies** | Accounts and payments in any currency, converted at that day's rate. |
| **Hold to edit** | Hold anything (a payment, budget, person or account) to edit or delete it. |

## Install

1. On your phone, open the [latest release](https://github.com/0204suhaib/monitact/releases/latest) and download the `Monitact-<version>.apk` file under **Assets**.
2. Open it. The first time, Android asks you to allow installs from your browser or file manager. Allow it, then tap **Install**.
3. Open Monitact and add your first account.

Needs **Android 8.0 or newer**.

### Optional bank alerts

To import new bank alerts, give Monitact notification access. If Android greys out **Monitact transaction capture** and says it is controlled by a restricted setting, open **Settings > Apps > Monitact > ⋮ > Allow restricted settings** if Android offers it. Then return to **Monitact > More > Bank messages** and turn on notification access. Keep Google Play Protect enabled. You can skip this and still add payments or import statements. [Google’s restricted settings guide](https://support.google.com/android/answer/12623953)

## Updates

Monitact checks this page **when you open it, once a day unless you choose otherwise** (every hour, every 6 hours, or only when you ask). When a new version is out, it offers it
straight away with **Update now** or **Later**; choose Later and it asks again the next time you open
the app. You can also check yourself from **More → Settings → What's new**, or download the new `.apk`
from here and install it over the old one. Your data stays either way.

> [!IMPORTANT]
> **On 1.0.2-beta or older?** Those versions (still called Purse) look for updates in a different
> place. Install the latest release from this page once by hand; from then on, updates are offered
> in the app.

Android only installs an update signed with the same key as the version you already have, so an
update can't replace Monitact with someone else's app.

<details>
<summary><b>Check that a download is genuine</b></summary>

<br />

Every release is signed with the same certificate. Its SHA-256 fingerprint is:

```
43:71:6E:81:11:78:A8:29:61:61:5C:C8:0B:C5:0E:1B:25:24:84:B6:91:FD:9A:A6:10:45:9B:F7:C2:67:2A:7E
```

To check a file, run this with the Android SDK's build tools:

```
apksigner verify --print-certs Monitact-<version>.apk
```

The `SHA-256 digest` it prints must match the fingerprint above (the same value without the colons).
If it doesn't, don't install the file.

</details>

## Your data and privacy

- **Everything stays on your phone.** Your accounts, transactions, people and notes live in
  Monitact's private storage. There is no Monitact account and no Monitact server.
- **It's encrypted on the phone.** Your records, receipts and photos are locked with a key that never
  leaves the phone.
- **Nothing goes to Google Drive.** Monitact switches Android's cloud backup off for its data. To
  move to a new phone, use Monitact's own backup.
- **Backups are encrypted.** A backup file is locked with a password you choose (AES-256-GCM, with
  the key derived by PBKDF2-HMAC-SHA256 over 210,000 rounds). Without the password, nobody can
  read it, and that includes us.
- **App lock.** Fingerprint, face or screen lock when you open Monitact. While it's on, the
  home-screen widgets don't show your figures, and on Android 13 and newer neither does the
  recent-apps preview.
- **Hide amounts.** One tap hides every amount, for when someone is looking over your shoulder.
- **No analytics, crash reporting or ads.** Monitact contains no tracking code.

<details>
<summary><b>When Monitact goes online</b></summary>

<br />

Monitact works offline. It connects to the internet only for these, and never sends an amount,
balance, account or transaction:

| Service | When | What is sent |
|---|---|---|
| GitHub | When you open the app, once a day unless you choose every hour, every 6 hours or never, or when you tap **Check for updates** | A standard request for this page's latest release |
| The feedback service (on Cloudflare), which passes it to a private Discord channel only the developer reads | Only when you tap **Send** in **Send feedback** | What you typed and any screenshots you add, the feedback name you pick the first time, a device code (a one-way scramble of the phone's Android ID, so repeat reports can be matched but the ID can't be recovered), plus the app version, Android version and phone model |
| Yahoo Finance | You hold or look up an investment | The ticker symbol (for example `MSFT`) and dates |
| Frankfurter (European Central Bank rates) | A payment is in another currency | The two currency codes and the date |
| Financial Modeling Prep | Showing the logo of a share you hold | The ticker symbol |
| Wikidata, Bing, DuckDuckGo and the brand's own website | Only when you tap **Find logo online** or **Find full name** for a merchant | The merchant name you typed |
| Your own computer, on your Wi-Fi | Only if you pair Monitact Desktop | Your data, encrypted, and only to your local network |

</details>

<details>
<summary><b>Permissions, and why</b></summary>

<br />

| Permission | Why Monitact asks |
|---|---|
| Notifications | Budget and review alerts, new merchants found in bank messages, and update progress. |
| Notification access *(optional, turned on in Android settings)* | Checks new notifications from the messaging apps you pick and uses matching bank alerts to add transactions automatically. |
| Contacts *(optional)* | Shows contact photos for the people you split bills with. |
| Biometrics | App lock with your fingerprint or face. |
| Internet | The services listed above. |
| Install apps | Installing an update you chose. |
| See installed apps | Uses your apps' icons as merchant logos (for example a delivery app), and lets you pick which apps' bank alerts to read. The list never leaves your phone. |

Android's app info also lists a few permissions that come with standard Android components and
never need your approval: starting after a restart, short background jobs and keeping the phone
awake while one finishes (for example, adding a transaction from a bank alert).

Monitact doesn't ask for your location, camera or microphone. To photograph a receipt, it
uses your camera app.

</details>

## Feedback and security

- Found a bug or have an idea? Tap **More → Send feedback** in the app, or [open an issue](https://github.com/0204suhaib/monitact/issues/new).
- Found a security problem? Please report it privately. See [SECURITY.md](SECURITY.md).

<div align="center">
<br />
<sub>Screens show sample data. Brand names and logos belong to their owners and appear only as merchant icons.</sub>
</div>
