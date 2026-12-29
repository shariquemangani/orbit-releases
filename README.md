# ORBIT

ORBIT is a personal money and credit card tracker for Android, in rupees: bank accounts, cash,
debit and credit cards, due dates, budgets, goals and reports. You type in your own records.
It does not connect to your bank, read your SMS or email, or move money.

**Latest version: 1.3.0**

## Download

- Download page: <https://orbitapk.vercel.app>
- Latest release file: <https://github.com/shariquemangani/orbit-releases/releases/latest>

Needs Android 7.0 or newer on a 64-bit phone. ORBIT is not on Google Play.

## Install

1. On your Android phone, download the `orbit-x.y.z.apk` file and open it.
2. If asked, tap **Settings** and turn on **Allow from this source**.
3. Tap **Install**. Your phone may warn you about apps from outside Google Play.
4. Open ORBIT and create your account.

## Update

From 1.2.2, ORBIT tells you about a new version by itself if **Allow reminders** is on; it checks a few
times a day, so it can take some hours. You can also open **Profile**, then **App update**, at any time.
The new version installs over the old one and your records stay.
Do not uninstall first.

## What changed in each version

### 1.3.0 (29 December 2026)

**New**

- Home now shows swipeable due cards for the current bill cycle, colour-coded by days left with a quick Pay button
- Home cards now share the same full card face as the Cards tab, with outstanding, current due, due date and limit meter inside
- A new 6-month Card statement screen with filters and downloadable statements
- Current due now resets automatically each month, with a simpler popup to set, lock or reset it and a green Paid badge once settled
- Redesigned Insights (Reports) screen with Net savings summary, category donut chart, 2x2 cards grid and expandable details
- Redesigned Bank account detail screen and Activity receipt detail view
- Download detailed Activity statements as styled Excel or CSV directly from the Activity tab
- Downloads now show a notification that opens the saved folder and offers Open file
- ORBIT notifications now play a custom ORBIT chime

**Fixed**

- Activity + menu now opens smoothly in place without flickering or shifting upward
- Rapid taps on cards and rows no longer open the same screen multiple times
- Add bank, credit card and debit card flows hide or block already-added duplicates
- Card withdrawal and payment forms now show charges and rotation round options directly
- Improved card addition preview with last four digits, limit details and debit card entry
- Even spacing across Home sections and cards, plus faster ledger and chart calculations

[orbit-1.3.0.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.3.0/orbit-1.3.0.apk), 58 MB  
SHA-256: `afc86997417c5ba8fc53b9b5eaf788e916e74fc3795f65c2c2271af648cd322e`

### 1.2.2 (28 December 2026)

**New**

- ORBIT now tells you about a new version by itself, even when it is closed, if Allow reminders is on
- If you are several versions behind, the update screen shows what changed in each one

[orbit-1.2.2.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.2.2/orbit-1.2.2.apk), 58 MB  
SHA-256: `1d19352bcca4c196246c1a95a160f9ca1dd169f5666507ba2dfe2f9ab31fea28`

### 1.2.1 (28 December 2026)

**New**

- A new tab bar: the highlight slides and the pages glide as you switch

**Fixed**

- Deleting your account now rides out a brief loss of connection, and says why if it stops
- ORBIT asks for your fingerprint or screen lock before deleting your account
- Opening ORBIT goes to the animated screen without showing the app icon first
- On Home, Available balance now sits on one centred line

[orbit-1.2.1.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.2.1/orbit-1.2.1.apk), 58 MB  
SHA-256: `b623dfcd99460592b60542be56bcde3fb33a4a3f0939d672ac6fdf67755f6d72`

### 1.2.0 (27 December 2026)

**New**

- Adding money is one short screen: expenses, income, card purchases, card repayments and transfers
- A + button on Activity and Cards to add things quickly
- Cards now shows your credit and debit cards together
- Tap any entry to see its details, edit it or reverse it
- While recording a card repayment you can add a late fee or interest the bank charged
- Rotation shows what you withdrew, the charges, and what to repay by when
- Bank words throughout, such as Debit, Credit, Outstanding and Minimum due
- Receipt pictures have been removed. Ones you added before are kept until you delete your account
- When a new version is out, ORBIT opens the update screen as it starts. Tap Later to carry on
- ORBIT can notify you about new versions even when it is closed, if Allow reminders is on

**Fixed**

- A card bill is no longer shown as overdue when at least the minimum due was paid on time
- Rotation totals include repayments saved from Home or Cards, and count a two-card round once
- Restoring a backup no longer counts an edited or reversed entry twice
- Report categories now add up to the total
- Tapping a group of reminders no longer opens Home and clears them all
- If you stopped deleting your account and kept it, Home no longer shows a negative balance
- Choices that discard, archive or remove something now show in red
- Day-of-month buttons are easier to tap on small phones
- Download sizes now match what your phone shows

[orbit-1.2.0.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.2.0/orbit-1.2.0.apk), 58 MB  
SHA-256: `600fcb2e2cd789892ebe9c0afa9f30b796d80c0d9f5c7adceef1cd9bad765172`

### 1.1.0 (26 December 2026)

**New**

- First public release of ORBIT
- Track bank accounts, cash, debit cards and credit cards in rupees
- Card due dates, statements and reminders on your phone
- Budgets, goals, salary and bills, and monthly reports
- Export to Excel or CSV, and a full backup you can restore

[orbit-1.1.0.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.1.0/orbit-1.1.0.apk), 58 MB  
SHA-256: `bcf61a18310e324900f3fc714d509b93d51420037a129c7c32393c8b64a415d4`

## Check your download

Compare the file's SHA-256 with the one listed for its version above. On Windows:

```powershell
Get-FileHash .\orbit-1.3.0.apk -Algorithm SHA256
```

Every ORBIT release is signed with the same key. Its certificate SHA-256 fingerprint is:

`C4:85:1D:D9:47:9F:E6:6A:11:36:E4:F4:44:62:7B:35:50:FD:ED:C0:58:AA:A2:BF:06:A7:AE:76:CD:F8:82:4E`

## Privacy

Read the [privacy policy](https://orbitapk.vercel.app/privacy.html).

## About this repository

It holds the released app files, the download page (`site/`) and the version file (`version.json`)
that ORBIT reads to find updates. The source code is not published here.
