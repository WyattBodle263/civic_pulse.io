---
title: Civic Pulse Privacy Policy
layout: default
---

# Privacy Policy

**Effective date:** December 2, 2026

Civic Pulse ("Civic Pulse," "we," "us") is a mobile app that shows how members
of the U.S. Congress vote and lets you record whether you support or oppose
those votes. It is operated by Wyatt Bodle ("the operator").

We built Civic Pulse to collect as little as possible. There is no sign-up, no
name, no email, no phone number, no advertising, no analytics, and no tracking
across other apps or websites. We do not sell or rent personal information,
and we do not share it for advertising.

This policy explains what the app handles, why, who else receives it, and the
choices you have.

## 1. Summary

| Information | Stored on our servers? | Linked to your anonymous ID? | Why |
|---|---|---|---|
| Your street address and ZIP | **No.** Used once, then discarded | No | To find your congressional district |
| Your precise location (only if you choose to verify) | **No.** Used once, then discarded | No | To confirm you are inside your district |
| Your congressional district and state | Yes | Yes | To show your representatives and count your reactions for your area |
| Verification status and dates | Yes | Yes | To mark your reactions as from a verified constituent |
| Your Support/Oppose reactions | Yes | Yes | To remember your choices and add them to area totals |
| A random anonymous ID | Yes | (It is the ID) | To keep your data separate from everyone else's |

## 2. Information we handle

### 2.1 Anonymous account

When you first open the app, Google Firebase Authentication creates a random,
anonymous account ID for your installation. It contains no name, email, phone
number or other contact details. If you delete the app or use "Delete all my
data," that ID is no longer used.

### 2.2 Your address

To find your representatives, you enter a street address and ZIP code. The app
sends it over an encrypted connection to our server function, which looks it
up with:

- the **U.S. Census Bureau Geocoder** (geocoding.geo.census.gov), and
- only if the Census Bureau cannot match it, **OpenStreetMap Nominatim**
  (nominatim.openstreetmap.org), operated by the OpenStreetMap Foundation.

We keep only the result: your congressional district, state, and the
district's name. **We do not store your address on our servers.** The matched
address is saved **only on your device**, so the app can show it in Settings.
Those services receive the address you typed and our server's network address,
not yours, and handle it under their own policies. If our servers cannot be
reached, the app may send your address directly from your device to the
Census Bureau Geocoder, which then receives your device's IP address.

### 2.3 Your precise location (optional)

Verification is optional. If you tap **Verify with my location**, the app asks
for permission to use your location while the app is in use, reads your
current position once, and sends the coordinates to our server function. The
function asks the U.S. Census Bureau which congressional district contains
those coordinates, compares it with your district, and **discards the
coordinates.** We store only whether verification succeeded, when, and when
it expires (after 90 days). We never collect your location in the background
and never build a location history.

### 2.4 Your reactions

When you tap **Support** or **Oppose** on a vote, we store the vote it
relates to, your choice, your district and state, whether you were verified,
and the time, linked to your anonymous ID.

Your reactions can reveal your political opinions, so we treat them as
sensitive:

- **Individual reactions are private.** No other user can see them, and the
  database rules block anyone except you from reading them.
- **Only totals are shown,** per district (House votes) or per state (Senate
  votes), as support and oppose counts.
- We do not send reactions to elected officials, campaigns, parties, data
  brokers, or anyone else.

### 2.5 Information collected automatically

- **Network and security data.** Like any internet service, our hosting
  provider (Google Cloud / Firebase) receives your device's IP address and
  basic request data when the app talks to our servers, and keeps short-lived
  operational logs. We use these only to run, secure and debug the service.
- **App integrity checks.** We use Firebase App Check, which asks Google Play
  Integrity (Android) or Apple DeviceCheck (iOS) to confirm requests come from
  the genuine app. This helps stop automated abuse that could distort the
  public totals.
- **Public data downloads.** To show votes and members, your device downloads
  public data directly from clerk.house.gov, senate.gov, congress.gov, and
  unitedstates.github.io (member list and photos, hosted by GitHub). The app's
  fonts may be downloaded from Google Fonts. These sites receive your device's
  IP address as part of a normal web request.

We do **not** use advertising IDs, analytics SDKs, crash-reporting SDKs,
cookies, or tracking pixels.

## 3. How we use information

We use the information above only to:

1. find your representatives and show their votes,
2. verify that you are a constituent, if you choose to,
3. record your reactions and calculate public totals,
4. protect the service from fraud, abuse and manipulation, and
5. comply with the law.

We do not use your information for advertising, profiling, or automated
decisions with legal or similarly significant effects.

## 4. Who receives information

- **Google (Firebase and Google Cloud)** hosts our database and server code
  as our service provider, in the United States.
- **U.S. Census Bureau** and **OpenStreetMap Foundation** receive the address
  or coordinates sent for lookup, as described above.
- **Apple** and **Google** process app-integrity checks.
- **Authorities**, if we are required to by law, or need to protect the
  rights, safety or property of users, the public, or the operator.
- **A successor**, if the app is transferred as part of a merger, acquisition
  or sale of assets. This policy would continue to apply to the information.

We do not sell personal information or share it for cross-context behavioral
advertising, as those terms are defined in U.S. state privacy laws.

## 5. How long we keep information

| Information | How long |
|---|---|
| Address and precise location | Not kept. Discarded once the lookup finishes |
| District, verification, reactions | Until you delete them in the app, or ask us to |
| Public totals | Kept. They cannot be traced to any individual, and your reactions leave them when deleted |
| Duplicate-prevention records | 7 days |
| Server logs | Up to 30 days, unless needed longer to investigate abuse |

## 6. Your choices and rights

- **Delete everything:** Settings → **Delete all my data** permanently deletes
  your district, verification, reactions and anonymous account from our
  servers and your device, and removes your reactions from public totals.
- **Delete reactions only:** Settings → **Clear my reactions**.
- **Location:** Verification is optional. You can turn off location access in
  your phone's settings at any time.
- **Requests:** You can ask us to access, correct, or delete your
  information, or ask about this policy, by emailing **wyatt.bodle@icloud.com**.
  Because we do not know who you are, we may ask you to send the request from
  within the app, or to use the in-app deletion option.

Depending on where you live (for example California, Colorado, Connecticut,
Virginia, Texas, Oregon and other U.S. states), you may have rights to know,
access, correct, delete, and obtain a copy of personal information, and to opt
out of sale, targeted advertising and profiling. We do none of those three. We
will not discriminate against you for using your rights. You may use an
authorized agent, and you may appeal a decision by replying to our response.

## 7. Children

Civic Pulse is not directed to children under 13, and we do not knowingly
collect personal information from them. If you believe a child under 13 has
used the app, email wyatt.bodle@icloud.com and we will delete the related data.

## 8. Security

Data is encrypted in transit (HTTPS/TLS) and at rest by Google Cloud. Database
rules let each anonymous user read only their own record and reactions, and
only our server code can set districts, verification and totals. No method of
transmission or storage is perfectly secure, so we cannot guarantee absolute
security.

## 9. United States only

Civic Pulse is intended for use in the United States, and information is
processed and stored in the United States.

## 10. Changes

If we change this policy, we will post the new version here and update the
effective date above. For material changes, we will also give notice through
the app or its store listing before the change applies to you.

## 11. Contact

Wyatt Bodle
Email: wyatt.bodle@icloud.com
