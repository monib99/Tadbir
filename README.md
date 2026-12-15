# Tadbir تدبير

A private organiser for bills and deadlines, money in and out, a diary, private loans, and an optional
daily Ibadah checklist. Each person chooses which sections they use.

Tadbir is a static web app (no build step) that installs to a phone's home screen. Data is stored in
Supabase, but **everything a user enters is encrypted on their own device before upload**.

## How the encryption works

- The password never leaves the device. It is stretched with PBKDF2 (600,000 rounds) into two halves:
  one is sent to Supabase as the login password, the other is a key that stays on the device.
- Each account has a random data key. The server holds it only in wrapped (encrypted) form: once under
  the password key and once under a recovery code shown to the user at sign-up.
- Every record is encrypted with AES-256-GCM. Row ids are HMACs, so the server cannot tell a bill from
  a diary entry.
- The server can still see: the account email, how many rows an account has, their sizes, and when they
  were last changed.
- At sign-up each user chooses what happens if they forget their password:
  - **Recovery code (most private):** only the user can ever open their data. Without the password and
    the code, the data cannot be recovered; the user can erase it and start again.
  - **Reset by email (easier):** the `key-escrow` function keeps a backup of the user's data key, locked
    with `ESCROW_SECRET` (held only in the function's secrets, not in the database). After an email
    reset the function hands the key back to that signed-in user. For these users the operator could
    technically open the data, and the privacy policy must say so.
- `ESCROW_SECRET` must be a long random value, kept safe, and never changed: changing it breaks email
  reset for every existing user who chose it.

Code: `js/crypto.js` (encryption), `js/app.js` (app and accounts), `supabase/migrations` (database).

## Accounts in Money

Every Money entry and every bill belongs to an account: Personal, or a business the user has added. The
Money page shows a card per account with money in, money spent and what is left across all time, so
spending is deducted from the right business. An account can be added from the page or typed in while
adding an entry.

## Business money

An optional section for people who run more than one business. Each business gets its own card on one
page, showing money in, money spent, what should be left, and anything still owed, with its latest
entries underneath. Tapping a business opens its day-by-day record and where the money went. These
entries are separate from the Money section and are not counted there.

## Languages and countries

The app currently shows English only. Pashto, Dari (Afghan Persian), Arabic and Urdu are translated and
support right-to-left layout, but are switched off: set `LANGS` to `ALL_LANGS` in `js/app.js` to bring them back. Translations live in `js/i18n.js`, one row per phrase; a phrase missing there falls
back to English. The Pashto, Arabic and Urdu wording should be reviewed by a native speaker before launch.

Each user picks a country in settings. It sets the currency symbol and the list of bill types (the UK
list includes road tax, MOT, PCN, HMRC and council tax; other countries get a general list).

## Version number

The app shows its version in settings and on the sign-in screen, and checks `version.json` to say whether
a newer one is available. On every release, change the number in three places together: `VERSION` in
`js/app.js`, `version.json`, and the `?v=` on the script tags in `index.html`.

## Setup

1. Create a Supabase project and run `supabase/migrations/0001_init.sql` in it.
2. In Supabase Auth settings, add the site address to the allowed redirect URLs.
3. Put the project URL and publishable key in `js/config.js`. With both empty the app runs in demo
   mode and saves nothing.
4. Host the folder on any static host (GitHub Pages works: Settings > Pages > deploy from `main`).

## Status

Working: accounts, encryption, both recovery choices, five languages, country and currency, light and dark themes, section picker, bills,
money, diary, loans, Ibadah checklist, data export, account deletion, offline shell.

Not built yet: shared households (partner sees the same bills), phone notifications, App Store and
Google Play packaging, privacy policy and terms.

Before public launch: independent security review, and legal review of the privacy policy.
