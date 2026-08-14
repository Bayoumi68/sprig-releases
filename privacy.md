---
title: Sprig — Privacy Policy
---

# Sprig — Privacy Policy

Last updated: 14 August 2026

Sprig is a study companion. This policy describes exactly what the app stores,
what leaves your phone, and what it does not. It is written from the code
rather than from a template, and it is deliberately specific: where something
is a trade-off, it says so.

## The short version

Almost everything Sprig does happens on your phone and nowhere else. Two
features need a server: signing in, and study rooms. If you never sign in, no
personal data leaves your device at all.

## What stays on your phone only

These are stored on your device and are never uploaded by Sprig:

- Your subjects, timetable, tasks, projects and notes
- Your study room conversations, in readable form
- Your room keys — the secrets that make a room readable
- Photos, voice notes, documents and any other files you attach or save
- Your profile photo
- Your step count and the garden

If you use the app's optional encryption, this data is also encrypted at rest
with a passphrase only you know. We cannot recover that passphrase.

## What is sent to a server, and why

Sprig uses Google Firebase (Authentication and Cloud Firestore). The operator
of the Sprig project can see the data below; Google, as the hosting provider,
processes it on our behalf.

**When you sign in**

- Your email address, and a Google account identifier if you sign in with
  Google. This is what gives a room a reliable idea of who wrote what.

**When you use a study room**

- **Message contents, encrypted.** Every message, picture, voice note and file
  is encrypted on your phone with a key held only by the members of the room.
  The server stores ciphertext and cannot read it. Neither can we.
- **Who wrote in which room, and when.** Your account identifier and the local
  part of your email address (the bit before the `@`) are attached to each
  entry, unencrypted, because the server has to check that the sender is who
  they claim to be. This is a deliberate trade: the server learns that you
  posted in a room at a time, and never learns what you said.
- **Room membership**, including who owns and administers a room, and who has
  been removed from one.
- **When you last opened a room, and when your phone last received its
  messages.** This is what draws the delivery and read ticks.
- Files sent to a room are deleted from the server once every member's phone
  has collected them. They are not kept.

**If you use "Save to account"**

- A copy of your tasks, notes, timetable, subjects, projects and garden, so a
  new or wiped phone can get them back. This copy **excludes** your
  conversations, your room keys and your files, by design.

## Adverts

Sprig shows banner adverts, served by **Google AdMob**. Two things about them
are set in the app rather than left to a setting somewhere:

- **They are never personalised.** Sprig tells AdMob to treat every user as
  below the age of consent, which switches off personalised advertising. No
  advert is ever chosen using what you studied, wrote, attached or searched
  for. Nothing about your work is sent to an advertiser.
- **They are rated G** — the same bar as a film anyone can watch.

Google may use an advertising identifier held by your phone to limit how often
you see the same advert and to detect fraud. You can reset or delete that
identifier at any time in Android settings under Privacy → Ads, and Sprig will
carry on working.

Google's own handling of advertising data is described at
<https://policies.google.com/technologies/partner-sites>.

## What Sprig does not do

- No analytics. No crash reporting. No tracking of how you use the app.
- No personalised advertising, ever — see above.
- Your data is never sold, and never shared with anyone beyond the hosting and
  the advertising described above.
- Sprig does not read your contacts, your location, or anything else on your
  phone that it does not need for a feature you asked for.

## Permissions, and what each is for

- **Camera** — only when you take a photo to attach or scan.
- **Microphone** — only when you record a voice note or use speech to text.
- **Notifications** — to tell you a message arrived, or that a class is due.
- **Physical activity** — for the step counter, if you use it.
- **A folder you choose** — Sprig can save your materials to a folder you pick,
  including one in a cloud service you already use. Sprig is given access to
  that folder alone, and you can withdraw it from Android's settings at any
  time. Sprig does not request access to all files on your device.

## Children and families

Sprig is intended for students aged 13 and over. It collects no analytics and
asks for no personal information beyond an email address if you choose to sign
in.

The adverts it shows are configured to be safe for a family whatever the
viewer's age: G-rated content only, and never personalised.

## Keeping and deleting your data

- Everything on your phone is removed when you uninstall Sprig, except any
  materials you saved into a folder you chose — those are yours and stay put.
- "Clear my data" in Settings empties the app on that device.
- To delete what is on the server: leave your rooms, then contact us to remove
  your account backup and account. We will do it, and confirm when it is done.

## Getting in touch

Questions, or a request to delete your data: **bayoumi68@gmail.com**

## Changes

If this policy changes, the date at the top changes with it, and the current
version is always published alongside the app.
