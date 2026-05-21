---
layout: default
title: Privacy Policy — FamilyGuard
permalink: /privacy
---

# Privacy Policy

**Effective:** 21 May 2026
**Last updated:** 21 May 2026

This Privacy Policy explains what data FamilyGuard ("we", "us", "the app")
collects, how we use it, who we share it with, and what rights you have.
It applies to the FamilyGuard iOS and Android apps, the FamilyGuard
backend (hosted on Google Firebase), and this website.

## Summary

- FamilyGuard is a parental control app. Parents use it to supervise the
  device usage of their own minor children.
- We collect only what is necessary to provide that service: account
  information, the child's device usage data, app limits set by the
  parent, push-notification tokens, and (on Android, if the parent
  enables it) periodic screen snapshots.
- We **never** sell your data. We **never** share it with advertisers,
  ad networks, or data brokers. We **never** use device or usage data
  obtained through Apple's Family Controls Framework for any purpose
  other than providing family controls.
- The child is told what the app does. On Android, snapshots show a
  persistent notification while active.
- You can request access to or deletion of your data at any time by
  emailing **[miantaha548@gmail.com](mailto:miantaha548@gmail.com)**.

## Who we are

FamilyGuard is operated by an independent developer. For privacy
inquiries, exercise of your rights, or any other contact regarding this
policy, write to **[miantaha548@gmail.com](mailto:miantaha548@gmail.com)**.

## Who FamilyGuard is for

FamilyGuard is intended for use by:

1. **Parents and legal guardians** ("parents") who want to supervise the
   device usage of their own minor children.
2. **Children** ("children") whose parent has set up the app on the
   child's device with the child's knowledge.

FamilyGuard must not be used to monitor adults, employees, partners, or
anyone other than the user's own minor child. FamilyGuard is not an
enterprise mobile-device-management (MDM) product.

## What data we collect

### Account information (parent and child)

- Email address (used for sign-in)
- Display name
- Role: "parent" or "child"
- Push-notification token (for delivering time-request and approval
  notifications)

We use **Firebase Authentication** (Google) to handle sign-in. We do not
store passwords ourselves.

### Family linking data

- A one-time, six-character join code that links a child's device to a
  parent's family
- The relationship between parent and child accounts

### Child profile

- Display name
- Age (used solely to gate age-appropriate features)
- Device type ("ios" or "android")

### Usage and supervision data

- App-time limits and app-block toggles set by the parent
- Daily screen-time usage per app (Android only, read via the Android
  `UsageStatsManager`; iOS does not expose comparable data to
  third-party apps)
- Bedtime mode and school-hours settings
- Homework streak history and milestone unlocks
- Time-extension requests and the parent's approve / decline response

### Activity snapshots (Android only, opt-in)

If the parent enables snapshots on an Android child device, the app
captures the contents of the screen every 30 minutes using Android's
`MediaProjection` API. Each snapshot is uploaded as a JPEG to private
Firebase Cloud Storage and shown only to the linked parent.

- A persistent Android system notification is displayed at all times
  while snapshots are active. The child cannot be surprised by an
  unannounced capture.
- A four-step in-app consent flow is shown to the child on first
  launch.
- Snapshots are **disabled by default** and require explicit action by
  the parent.
- Snapshots are not available on iOS — Apple's frameworks do not allow
  third-party apps to capture screen content, and FamilyGuard does not
  attempt to do so.

### Device and diagnostic information

- We do not collect advertising identifiers (IDFA, GAID).
- We do not embed any third-party analytics, advertising SDK, or
  attribution SDK.

## How we use the data

We use the data above **solely to provide family-control functionality**:

- Authenticate parents and children
- Link a child device to a parent's family
- Show the parent which apps the child is using, for how long, and
  against which limits
- Apply the parent's limits and schedules on the child device
- Deliver push notifications for time-extension requests and parent
  responses
- Display the homework streak and milestone rewards
- Store and display the snapshots the parent has opted into

We **do not** use data collected through the app to:

- Show advertisements, target advertisements, or measure advertising
- Build user profiles for marketing
- Train machine-learning models
- Sell or rent to any third party

### Apple Family Controls compliance

To use Apple's Family Controls Framework on iOS, we agree that data
received through the framework may **only** be used to provide family
controls. FamilyGuard will not share such device or usage data with any
third party other than the linked parent, and will not use it for
advertising, advertising measurement, or sharing with data brokers, in
keeping with Apple's terms.

## Children's privacy

FamilyGuard is designed for use by minor children with the consent and
direction of their parent or legal guardian.

- The parent creates the family, generates the join code, and configures
  what is supervised. The parent is the controller of the child's data
  for the purposes of laws like the U.S. Children's Online Privacy
  Protection Act (COPPA), the EU's GDPR-K, and the UK Age Appropriate
  Design Code.
- We do not knowingly collect personal information from a child for any
  purpose other than the family-control service requested by the parent.
- A child does not have to provide personal information beyond a display
  name and (optionally) an age, neither of which is required to be the
  child's real name.
- A child or their parent can request deletion of the child's account
  and associated data at any time. See **Your rights** below.

If you believe a child has been added to FamilyGuard without parental
consent, please email
**[miantaha548@gmail.com](mailto:miantaha548@gmail.com)** and we will
investigate and delete the account.

## Who we share data with

We share data only with the infrastructure providers strictly necessary
to operate the service:

| Provider | Purpose | Data |
|---|---|---|
| Google Firebase (Authentication, Firestore, Cloud Storage, Cloud Messaging) | Account auth, data storage, push delivery | All app data described above |
| Apple Push Notification service (iOS only) | Delivering push notifications to iOS devices | FCM token + notification payload |
| Google Cloud Messaging (Android only) | Delivering push notifications to Android devices | FCM token + notification payload |

These providers process data as our subprocessors under their own data
processing agreements (Google Cloud and Apple). We do not share data
with advertising networks, analytics vendors, data brokers, or any
other third party.

## Where data is stored

Firebase resources are hosted in Google Cloud data centers. The default
region is selected at project creation time and may include data centers
in the United States and the European Union. By using FamilyGuard you
consent to your data being transferred to and processed in these
regions, subject to Google's standard contractual clauses for
international transfers.

## Security

- All connections between the app and Firebase use TLS encryption.
- Firestore is protected by security rules that restrict each
  family's data to the parent who created it and the child it belongs
  to.
- Snapshots in Firebase Storage are private; only the linked parent's
  authenticated session can read them.
- Passwords are managed by Firebase Authentication and are not visible
  to us.

No system is perfectly secure. If you discover a vulnerability, please
report it to **[miantaha548@gmail.com](mailto:miantaha548@gmail.com)**.

## Data retention

- Account data is retained for as long as the account is active.
- Usage statistics are retained for 90 days, after which they are
  aggregated or deleted.
- Snapshots are retained for 30 days from capture, after which they are
  automatically deleted from Firebase Storage.
- On account deletion, all associated data — including snapshots,
  streaks, and time-request history — is deleted within 30 days.

## Your rights

Regardless of where you live, you can:

- **Access** the data we hold about you or your child
- **Correct** inaccurate data (most fields are editable in the app)
- **Delete** the account and all associated data
- **Withdraw consent** for optional features like snapshots at any time
- **Export** your data in a machine-readable format

To exercise any of these rights, email
**[miantaha548@gmail.com](mailto:miantaha548@gmail.com)**. We will
respond within 30 days.

If you are in the European Economic Area, the United Kingdom, or
California, you have additional rights under the GDPR, UK GDPR, and CCPA
respectively, including the right to lodge a complaint with your local
data protection authority.

## Changes to this policy

We will post material changes to this policy here and update the
"Last updated" date at the top. For significant changes, we will also
notify active users via in-app notice or email.

## Contact

For any questions about this policy or how FamilyGuard handles data,
write to **[miantaha548@gmail.com](mailto:miantaha548@gmail.com)**.
