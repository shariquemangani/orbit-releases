# ORBIT

ORBIT is a personal money and credit card tracker for Android, in rupees: bank accounts, cash,
debit and credit cards, due dates, budgets, goals and reports. You type in your own records.
It does not connect to your bank, read your SMS or email, or move money.

**Latest version: 1.4.0**

## Download

- Download page: <https://orbitapk.vercel.app>
- Latest release file: <https://github.com/shariquemangani/orbit-releases/releases/latest>

Needs Android 7.0 or newer on a 64-bit phone. ORBIT is not on Google Play.

## Install

1. On your Android phone, download the `orbit-1.4.0.apk` file and open it.
2. If asked, tap **Settings** and turn on **Allow from this source**.
3. Tap **Install**. Your phone may warn you about apps from outside Google Play.
4. Open ORBIT and create your account.

## Update

From 1.2.2, ORBIT tells you about a new version by itself if **Allow reminders** is on; it checks a few
times a day, so it can take some hours. You can also open **Profile**, then **App update**, at any time.
The new version installs over the old one and your records stay.
Do not uninstall first.

## What changed

### 1.4.0 (31 December 2026)

**New**

- Manage tab with Safe to spend commitment bar, People & debts tracker, and 2x2 Planning grid
- People & personal debts screens to track money borrowed or lent, partial repayments, and reminders
- Unified 30-day money calendar combining card dues, statement dates, salary, bills, and personal debt dates
- Quick Rotate flow on card Rotation to record multiple Pay + Withdraw cycles in one tap
- Swipe smoothly between Credit and Debit cards on the Cards tab and across Account sections
- Quick Fill smart entry parser to fill fields from a typed line or pasted SMS
- Screen-matched shimmer skeletons and smooth arrival animations across tabs and detail screens

**Fixed**

- Receiving bank history for card withdrawals now shows Bank Credit cleanly without showing card charges or Withdrawal tags
- Brightened dark card and bank colours on dark surfaces and modal dropdown sheets
- Removed confusing daily spend strip from Home while keeping full Safe to spend breakdown on Manage
- Replaced withdrawal Round dropdown with a 1-tap Track in Rotation toggle that auto-continues open rounds

[orbit-1.4.0.apk](https://github.com/shariquemangani/orbit-releases/releases/download/v1.4.0/orbit-1.4.0.apk), 58.3 MB  
SHA-256: `ef5aca6d9473c2978007cdad160836af5364eef4f76c7f34d0e9f70759f4c0c1`

## Check your download

Compare the file's SHA-256 with the one listed above. On Windows:

```powershell
Get-FileHash .\orbit-1.4.0.apk -Algorithm SHA256
```

Every ORBIT release is signed with the same key. Its certificate SHA-256 fingerprint is:

`C4:85:1D:D9:47:9F:E6:6A:11:36:E4:F4:44:62:7B:35:50:FD:ED:C0:58:AA:A2:BF:06:A7:AE:76:CD:F8:82:4E`

## Privacy

Read the [privacy policy](https://orbitapk.vercel.app/privacy.html).

## About this repository

It holds the released app files, the download page (`site/`) and the version file (`version.json`)
that ORBIT reads to find updates. The source code is not published here.
