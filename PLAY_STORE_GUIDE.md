# Expertia — Google Play Store Guide

Simple steps. Do them in order. Play review takes a few days.

## 0. Important rule (payments)
Google Play does NOT allow selling digital things (like Pro) by bank transfer / Easypaisa inside an app.
- Safe plan: the Play version is FREE and does not show the "How to pay" screen. Pro stays on the website only.
- Later you can add Google Play Billing for Pro inside the app.
- Tell me when you are ready and I will add a switch that hides the payment screen in the Play version.

## 1. What you need
- Google Play Developer account (one-time $25) — https://play.google.com/console
- App icon 512x512 (use icon-512.png) — done
- Feature graphic 1024x500 — I can make this
- 2–8 phone screenshots — take them from https://expertia-app.web.app on your phone
- Privacy policy link: https://expertia-app.web.app/privacy.html
- Terms link: https://expertia-app.web.app/terms.html
- Support email: call.drahmed@gmail.com

## 2. Make the Android file (AAB)
Easiest: PWABuilder (no coding)
1. Open https://www.pwabuilder.com
2. Enter https://expertia-app.web.app and press Start
3. Press "Package for stores" → Android → Google Play
4. Package ID: `app.expertia.homeo` (cannot be changed later)
5. Download the ZIP. Keep the signing key file and its password SAFE (backup in 2 places). If you lose it you cannot update the app.
6. The ZIP contains the .aab file and a `assetlinks.json` text.
7. Send me the assetlinks.json text. I put it at `/.well-known/assetlinks.json` on the site and deploy. (This removes the address bar inside the app.)

## 3. Store listing text

**App name (max 30):** Expertia – Homeopathy Repertory

**Short description (max 80):**
Repertory, remedy guide and case tools for homeopathic practitioners.

**Full description (max 4000):**
Expertia is a clinical assistant for homeopathic practitioners and students.

What you can do:
• Repertorize a case — type symptoms in plain words and get ranked remedies.
• Guided questions — the app asks the next useful question to narrow the case.
• Remedies A–Z — keynotes, modalities and key symptoms for each remedy.
• Compare remedies side by side.
• Modalities — better/worse conditions for quick differentiation.
• Masters' Advice — practical teachings from classical masters.
• Patient records and follow-up tracking.
• Printable prescription.

Built for working practitioners: fast, simple and works on a phone.

Important: Expertia is a reference and decision-support tool for qualified practitioners. It does not replace medical diagnosis or emergency care. In serious or emergency conditions, consult a doctor or hospital.

**Category:** Medical (or Health & Fitness)
**Tags:** homeopathy, repertory, materia medica
**Contact email:** call.drahmed@gmail.com
**Website:** https://expertia-app.web.app

## 4. Forms in Play Console (answers)
- App type: App. Free.
- Ads: No ads.
- Target audience: 18 and over (not for children).
- Content rating questionnaire: no violence, no gambling, no user chat. Medical info = yes (reference).
- Data safety: collects email and name (account), patient notes saved in the user's own account; data encrypted in transit; user can request deletion by email.
- Health apps declaration: choose "Medical reference / education". Add the disclaimer above.
- Account deletion: give the email call.drahmed@gmail.com (a delete button inside the app is better — ask me to add it).

## 5. Release
1. Create app → upload .aab to "Internal testing" first → test on your phone.
2. Then "Production" → send for review.
3. (Check in Play Console, rules change.) New personal developer accounts have had to run a CLOSED TEST with at least 12 testers for 14 days before Production. Start this early — ask 12 friends/colleagues to join with their Gmail.

## 6. Cost
$25 Play account (one time). PWABuilder is free.
