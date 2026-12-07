---
title: Privacy policy
description: What gets recorded when you use Dotrino, for how long, and who else touches it. No accounts, no cookies, no tracking.
---

# Privacy policy

Last reviewed: **9 November 2026**.

This page says **what gets recorded, for how long, and who else touches it**. If you're
looking for the why, that's in [How your things are protected](/empezar/privacidad/).

## In short

**You don't have an account with us.** Your identity is a key that lives on your device, not
a row in our database. There's no password you trust us with, no email you hand over, no
profile of yours we could lose — because we don't have one.

Of the little that does get recorded, almost all of it serves two purposes: counting visits
in aggregate, and stopping someone from knocking the servers over.

## What we do NOT collect

- **No accounts and no passwords of ours.** No email, no phone, no name.
- **No cookies.** None at all, not even session ones.
- **No third-party code.** No Google Analytics, Meta, Hotjar or ad networks. No app loads
  JavaScript from someone else's company. The only outside piece is Google's notification
  service inside the Android app, and only for that ([see below](#the-android-apps)).
- **We don't sell or share anything**, and there are no ads. The project doesn't live on that.
- **We don't join up what you do across apps.** There's nothing to join it with: no
  identifier of yours ever reaches our servers.

## What does get recorded, and for how long

### When you visit a page

We use our own counter, hosted on our server. **It does not store your IP address** — there
isn't a single place where it gets written. It stores:

| What | Detail |
|---|---|
| Your country | the country only |
| Which page was seen and which link led there | nothing that identifies you |
| Browser, system, screen size, language | aggregated, to know what we must support |

So the same person isn't counted twice on the same day, a temporary code is derived on the
fly and **rotates by itself**; you can't work backwards from it.

**How long:** an individual visit, **one day**. After that only the per-day count remains,
which points at nobody.

### When your apps talk to each other

Messages pass through a relay server. There:

- **Your IP address is counted for 30 days**, and only to tell an attack apart from a person
  using the app. After that it's forgotten. It isn't written to any log.
- **If the other side is offline, the message waits up to 24 hours** and is then deleted.
- That server sees **that two keys are talking and when**, even though it can't read what
  travels sealed. That's unavoidable in any system that delivers messages.

### When you write to us

The contact form is **forwarded by email and not stored** on any server of ours. What you
tell us stays in that email.

### The Android apps

This covers **Dotrino** (`com.dotrino.app`) and **Dotrino Identity**
(`com.dotrino.identity`). **Terminal** has its own section right below.

**Dotrino Identity does not connect to the internet.** It doesn't even have permission to
(since version 0.2.7; it doesn't use the camera either). It keeps your keys in the phone's own
safe and your profile on the phone, and lends them only to Dotrino apps signed by us. Nothing
it keeps leaves the device through it.

**Dotrino** shows the same pages as the web, so everything above applies to them. On top of
that:

- **Phone notifications.** So your vault can tell you there's something to approve, the app
  uses Google's notification service (Firebase Cloud Messaging). Google gives the phone a
  **notification code**, and the app registers it on our relay server next to your phone's
  public key. The vault's notification **carries no content**: it only says "there's
  something new", and the app then fetches the request itself the usual way. The code is kept
  while it keeps working. Google sees that a notification reached that phone,
  and when. We use Firebase for nothing else: no statistics and no crash reports.
- **Camera.** Only when you open it, to read a QR code (for example, when pairing the phone).
  The image is processed on the phone and is neither stored nor sent.
- **Your profile and your accounts** (name, contact details if you add them, the vaults you
  paired the phone with) are kept on the phone, inside Dotrino Identity. If you choose to copy
  them to your own vault, they travel encrypted and we can't read them.

**Google Play** also knows you installed the app, as with any app in its store. That's
governed by [Google's privacy policy](https://policies.google.com/privacy), not this one.

**To delete everything:** uninstall both apps. Your keys and your profile go with Dotrino
Identity. The notification code stops working when you uninstall Dotrino, and our server
deletes it the next time it tries to notify you and Google answers that it no longer exists.

### Terminal (Android)

**Terminal** (`com.dotrino.terminal`) opens consoles on **your own machines**, the ones running
the Terminal agent. What you type and what the console shows travels **sealed between your
phone and your machine**: directly when possible, and otherwise through our relay server, which
can't read it. We keep nothing from your consoles.

- **Images.** Only the one you choose to attach. It travels sealed to your machine, like what
  you type. It never reaches a server of ours in the clear and isn't stored there.
- **Camera.** Only when you open it, to read a QR code. The image is processed on the phone and
  is neither stored nor sent.
- **Fingerprint or face.** Only if you turn it on, to confirm it's you. The phone checks it: the
  app gets a yes or a no.
- **Your keys and your profile** live in Dotrino Identity, as with the other apps.
- **No notifications, no statistics and no crash reports.** Terminal uses neither Firebase nor
  any other third-party service.

**To delete everything:** uninstall the app. The consoles stay on your machines, which are
yours: close them there or stop the agent.

### Notes (Android and iPhone)

**Notes** (`com.dotrino.notes`) keeps your notes **encrypted on the phone itself**. It works
offline and needs no account.

- **If you link the phone to your vault**, your notes are copied to it **sealed**, along the
  usual path (direct when possible, otherwise through our relay server, which can't read them).
  If you don't link it, they never leave the phone.
- **Camera.** Only if you open it, to read the code that pairs it with your vault. The image is
  processed on the phone and is neither stored nor sent.
- **Your keys and your profile** live in Dotrino Identity (Android) or in the space the Dotrino
  apps share (iPhone), as with the other apps.
- **No notifications, no statistics and no crash reports.** Notes uses neither Firebase nor any
  other third-party service.

**To delete everything:** delete your notes in the app (the deletion also reaches your vault and
your other devices) and uninstall it.

### Songbook (Android and iPhone)

**Songbook** (`com.dotrino.songbook`) keeps your songs **encrypted on the phone itself**. It
works offline and needs no account.

- **Web search.** When you search for or open a song from Cifra Club, Ultimate Guitar or
  LaCuerda, **your phone** downloads the page straight from that site, without going through
  Dotrino. That site sees the visit like any other (your internet address), without your cookies.
- **If you link the phone to your vault**, your songs are copied to it **sealed**, along the
  usual path (direct when possible, otherwise through our relay server, which can't read them).
  If you don't link it, they never leave the phone.
- **Camera.** Only if you open it, to read the code that pairs it with your vault. The image is
  processed on the phone and is neither stored nor sent.
- **Your keys and your profile** live in Dotrino Identity (Android) or in the space the Dotrino
  apps share (iPhone), as with the other apps.
- **No notifications, no statistics and no crash reports.** Songbook uses neither Firebase nor
  any other third-party service.

**To delete everything:** delete your songs in the app (the deletion also reaches your vault and
your other devices) and uninstall it.

### The iPhone and iPad apps

This covers **Dotrino** (`com.dotrino.app`) on the App Store. On iPhone and iPad there is no
separate identity app: the app itself keeps your keys and your profile.

**Dotrino** shows the same pages as the web, so everything above applies to them. On top of
that:

- **Phone notifications.** So your vault can tell you there's something to approve, the app
  uses Apple's notification service, which comes with the phone. Apple gives the phone a
  **notification code**, and the app registers it on our relay server next to your phone's
  public key. The notification **carries no content**: it only says "there's something new",
  and the text you see is put together by the phone after it fetches the request the usual
  way. The code is kept while it keeps working. Apple sees that a notification reached that
  phone, and when.
- **Camera.** Only when you open it, to read a QR code (for example, when pairing the phone).
  The image is processed on the phone and is neither stored nor sent.
- **Face ID or Touch ID.** Only if you turn it on, to confirm it's you before approving. The
  phone does the check: the app gets a yes or a no, never your face or your fingerprint.
- **Your keys** are created in the phone's security chip and never leave it. **Your profile
  and your accounts** (name, contact details if you add them, the vaults you paired the phone
  with) are kept on the phone, in a space only Dotrino apps share. If you choose to copy them
  to your own vault, they travel encrypted and we can't read them.

**The App Store** also knows you installed the app, as with any app in its store. That's
governed by [Apple's privacy policy](https://www.apple.com/legal/privacy/), not this one.

**To delete everything:** remove each account from the Requests tab (press and hold its name)
and uninstall the app. The notification code stops working when you uninstall it, and our
server deletes it the next time it tries to notify you and Apple answers that it no longer
exists.

## Who else touches something

A server provider, a content delivery network, the hosting for the pages, the service
that sends the contact form emails and, for the phone apps, Google or Apple (the store and
the notification service). We name them, with what each one sees, in the
[full list](https://github.com/imdotrino/dotrino-vault/blob/main/docs/flujos-de-datos.md) —
it's the same technical document we use ourselves, with no watered-down version.

What **none** of them sees: whatever travels after the `#` in a link, because the browser
doesn't send it to anyone.

## What you share

When you share something, the shareable part travels **after the `#`** in the address: that
part never reaches a server. It isn't stored and can't be found on Google.

**The honest limit:** no app looks after what its owner decides to show. From the moment you
share, your decision is in charge, not the code.

## Your rights

Since we don't hold an account of yours, **there's nothing to ask us to delete**: your things
are on your device and you delete them yourself. If you'd still like to ask something about
this policy, write to **info@dotrino.com**.

If you find a security flaw, there's a separate channel:
[how to report it](https://github.com/imdotrino/.github/blob/main/SECURITY.md).

## Minors

The apps don't ask for personal data, so none is collected from anyone — whatever their age.
There are no advertising profiles and no targeted content either.

## If this changes

This page carries its review date at the top and lives in a public repository: **every change
stays in the history**, along with what it said before. You don't have to take our word.

## You can check

All the code is open (MIT) at [`imdotrino`](https://github.com/imdotrino). What this page
claims about what is stored comes from reading the code and the databases, not from a
promise: the technical detail is in the
[data flow map](https://github.com/imdotrino/dotrino-vault/blob/main/docs/flujos-de-datos.md).
