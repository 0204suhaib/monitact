# Security

Monitact holds people's financial records, so security reports are taken seriously and answered
quickly.

## Reporting a problem

Please **don't open a public issue** for a security problem. Use GitHub's private reporting
instead: open the **Security** tab of this repository and choose **Report a vulnerability**.
Only the maintainer can see the report.

Please include:

- the Monitact version (More → Check for updates shows it);
- your Android version and phone model;
- what you did, what happened, and what an attacker could gain;
- steps or a proof of concept, if you have one.

You'll get a reply within a few days. Once a fix is released, you can be credited in its release
notes if you'd like.

## Supported versions

Only the latest release gets security fixes. Please update before reporting, in case the problem
is already fixed.

## What's in scope

- The Monitact Android app, as released on this page.
- Anything that lets someone else read, change or delete a user's data: through another app on
  the phone, a link, a backup file, the local network, or the update process.
- Weaknesses in backup encryption, App lock or desktop pairing.

Out of scope: problems that need a phone that is already rooted or unlocked in someone else's
hands, and issues in the third-party services listed in the README.

## How Monitact protects data

- No Monitact server or account. Data lives in the app's private storage on the phone.
- Android cloud backup is switched off for Monitact's data. Moving phones uses Monitact's own encrypted
  backup (AES-256-GCM; key from PBKDF2-HMAC-SHA256, 210,000 rounds).
- Passwords for bank statements are kept in the Android keystore-backed secret store, never in plain
  preferences.
- Desktop pairing only connects to a private address on your own network, needs your confirmation,
  and encrypts and authenticates every message (AES-256-GCM with HMAC-SHA256 and replay protection).
- Updates are downloaded over HTTPS from this repository's releases, and Android refuses any update
  not signed with Monitact's certificate (fingerprint in the README).
- Release builds are not debuggable.
