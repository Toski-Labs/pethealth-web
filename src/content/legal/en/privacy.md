---
title: Privacy Policy
lead: Your data and your pets’ data belong to you. Here’s what Pawta keeps, why, and what you can do about it, in plain words.
updated: "December 10, 2026"
---

## Who we are

Toski Labs is the app lab behind Pawta and is responsible for the data described here. Contact: [toskilabs@gmail.com](mailto:toskilabs@gmail.com).

## What we collect

Only what the app needs to work and, on the free plan, to show ads:

- **Account**
  The name and email Apple or Google share when you sign in. If you hide your email with Apple, we only get a relay address.
- **Your contacts**
  The contacts you add, such as your vet, clinic or pet shop: name, type, phone and address. They belong to your account and apply to all your pets.
- **Your pets**
  What you enter: name, species, breed, birth date, weight, vaccines, medicines, vet visits and reminders.
- **Subscription**
  Your plan status, as reported by Apple. We never receive your card details.
- **Diagnostics**
  Crash reports (Firebase Crashlytics) and usage statistics without an advertising identifier (Google Analytics for Firebase). The statistics show how the app is used: screens and actions, your plan and summaries of your pets, such as how many you have and which species. They don’t include names or anything you write. You can turn them off, see Usage statistics, below.
- **Free trial**
  When a Plus free trial starts, the app keeps a mark in the iPhone Keychain with just two things: which trial was used and the day it started. It has no name, email or account, never leaves the device and doesn’t go to iCloud. It keeps the same iPhone from getting the trial again after deleting and reinstalling the app.
- **Ads**
  Free plan only. The Google AdMob SDK collects technical device identifiers, your interactions with ads and, if you allow it, the iPhone advertising identifier (IDFA). Details are in the Ads section.

## How we use it

To store and sync your data across devices, send the reminders you set up, unlock your plan’s features, fix crashes, answer you when you ask for help and, on the free plan, show ads.

We don’t sell your data, and we don’t use your pets’ information for advertising.

## Usage statistics

Usage statistics (Google Analytics for Firebase) help us understand which parts of the app work and which need improving.

- **On by default**
  You can turn them off at any time in the app, under Settings › Data and privacy › Usage statistics. Collection stops right away.
- **Only the statistics**
  Turning them off doesn’t change crash reports (Firebase Crashlytics), which keep running so we can fix crashes, or the ads on the free plan, which have their own choice.
- **Per device**
  The choice is stored on the iPhone, with or without an account, and doesn’t carry over to your other devices.

## Sales and pricing tests

Pawta tests different ways of offering Plus. With Firebase Remote Config and Firebase A/B Testing (Google), each new install of the app is randomly assigned to a group, which may change how Plus is offered, the free plan’s limits or the price tier. The assignment uses the installation identifier Firebase creates, with no link to your name or email.

The group is stored on the iPhone and sent with the usage statistics, so we can compare groups. Deleting the app deletes the group: a new install is assigned again. If you already subscribe, you keep the plan you bought.

## Where your data lives

The app keeps everything on your iPhone first. A copy is stored in Google Firebase (Cloud Firestore), on servers in São Paulo, Brazil, so you don’t lose anything when you switch devices. Reminders are scheduled on the iPhone itself.

## Ads

On the free plan, with or without an account, the app shows subtle ads, never on the home screen, in health actions, in forms or during the app’s initial setup. The iPhone advertising identifier (IDFA) is used only for ads, and only if you allow it. Other technical device identifiers go to Google to show and measure the ads. Plus subscribers see no ads.

- **Ad network**
  Ads come from Google AdMob. Google handles this data under the [Google Privacy Policy](https://policies.google.com/privacy) and explains [how it uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).
- **What goes to Google**
  Technical device identifiers, to show and measure the ads, and your interactions with them, such as seeing or tapping one. We never send your pets’ data or any health data.
- **iPhone advertising identifier (IDFA)**
  Used only for ads, and only if you allow it in the iOS tracking prompt.
- **Consent notice**
  After the app’s initial setup, the first time an ad is about to show, the app shows Apple’s tracking prompt and, when the law in your country requires it, Google’s consent notice.
- **Changing your choice**
  Tracking: in iPhone Settings, under Privacy & Security › Tracking › Pawta. Consent: anytime, in the app, under Settings › Ad privacy.

## Who we share it with

The services that make the app work and, on the free plan, our advertising partner:

- **Google (Firebase)**
  Sign-in, database, crash reports, usage statistics and remote configuration (Remote Config and A/B Testing).
- **Apple**
  Sign in with Apple, purchases and subscriptions.
- **Your calendar**
  If you turn on export (Plus), events go to the iPhone Calendar or Google Calendar you connected. Google Calendar details are in the Google user data section below.
- **Google AdMob (advertising partner)**
  Free plan only, to show and measure ads. It isn’t needed for the app to work. Details are in the Ads section above.

## Google user data (Google Calendar)

Pawta can bring your pet’s care reminders to Google Calendar. It’s an optional Pawta Plus feature: it only works if you turn it on yourself, in Settings › Connected calendars, and authorize it with your Google account.

- **A single permission**
  The app asks only for the `https://www.googleapis.com/auth/calendar.app.created` scope. With it, Pawta creates a calendar called "Pawta" in your Google account and creates, changes and deletes events only in that calendar. The app can’t see or read your other calendars or their events.
- **What the app sends to Google**
  The pet care items that go to your calendar: the title (the care item and the pet’s name, like "Flea treatment · Biscuit"), the date and time, the repeat rule and the time zone. The notes carry only the medicine dose or, for the predicted heat, the estimated dates. Each event also carries technical codes so the app can find it again. Visit reasons, clinics, weight and anything you write in notes are never sent.
- **What the app receives from Google**
  Only what’s in the Pawta calendar: the calendar’s code and the events in it, with their IDs, so the app can update and delete each one without duplicates. The events aren’t stored in the app or on our servers. Changes made directly in the Pawta calendar, and events added to it by hand, are replaced on the next update.
- **Where access is kept**
  Access to your Google account is kept only in your iPhone’s Keychain. The token and your Google account email never reach our servers. In your Pawta account we keep only the Pawta calendar’s code, the model and a code of the device that sends the events, the connection date and your choices of what goes to the calendar.
- **How we use it**
  Only to show your pet’s care in your Google Calendar and keep it up to date. Google user data is never sold, never used for ads, never shared with third parties and never used to train artificial intelligence models. Pawta doesn’t generate images or any other content with artificial intelligence.
- **How long it’s kept**
  The events stay in the Pawta calendar while the connection is on. If Plus ends, they stay there and stop being updated. Access stays on the iPhone until you disconnect, sign out of Pawta or delete your Pawta account.
- **Turning it off and deleting**
  In the app, go to Settings › Connected calendars and tap Disconnect on the Google Calendar row: the app deletes the Pawta calendar and its events from your Google Calendar, revokes access and removes the token from the iPhone. You can also revoke access at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions); in that case the Pawta calendar stays in Google Calendar and you can delete it there. When you delete your Pawta account, the app deletes the Pawta calendar from your Google Calendar and revokes access; if it can't reach Google at that moment (with no internet connection, for example), access is removed from the iPhone and the calendar may stay, and you can delete it in Google Calendar.

Pawta’s use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## How long we keep it

We keep your data while your account exists. Items you delete are permanently removed within 30 days. When you delete your account, we erase everything within 30 days. The free trial mark stays only on the iPhone, without identifying you, and remains there after you delete your account or the app, so the trial isn’t repeated.

## Your rights

Under Brazil’s LGPD (and similar laws where you live), you can ask to access, correct, export or delete your data, and to know who it’s shared with.

- **Delete your account**
  Right in the app, under Settings › Account › Delete account.
- **Request a copy or ask a question**
  Email [toskilabs@gmail.com](mailto:toskilabs@gmail.com).

## This website

The Pawta website (pawta.toski-labs.com.br) has no sign-in and uses no cookies, analytics or advertising tools.

- **Your preferences**
  The theme and language you choose are saved only in your browser, so the site remembers them next time. They never leave your device.
- **Special dates**
  To know when to show the look for dates like Halloween and Christmas, the site checks Firebase Remote Config (Google) at most twice a day, after the page loads. For that, Firebase creates a technical identifier in your browser, with no link to you or to your app account. The answer is saved only in your browser.
- **Hosting**
  The site runs on Firebase Hosting (Google), which may log technical access data, such as your IP address, for security and to keep the site running.

## Children

Pawta is made for adults who look after pets.

**In Brazil**, the app is for adults 18 or older only. It isn’t directed at children or adolescents, the two groups protected by Brazil’s Digital Statute of Children and Adolescents (ECA Digital, Law No. 15,211/2025), and we don’t knowingly collect data from anyone under 18.

**In the United States**, the app isn’t directed at children under 13, and we don’t knowingly collect their data, as COPPA requires. For now, version 1.0 is available only in Brazil.

The app doesn’t check the age of the people who use it. If you’re a parent or guardian and think a minor has used Pawta, email [toskilabs@gmail.com](mailto:toskilabs@gmail.com) and we’ll delete the data.

## Changes to this policy

If this policy changes, we update the date at the top and let you know in the app when the change matters.
