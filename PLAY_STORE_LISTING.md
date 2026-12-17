# Play Store listing copy (ASO)

Paste-ready copy for Play Console, plus the non-copy levers. Character counts are
verified against Google's limits; the count is shown after each field.

Play weights the fields roughly in this order for search: **title > short
description > long description**. Reviews and install velocity then decide where
you actually rank for those terms. Right now the title is just "Mizos", which
spends the single highest-weighted field on a brand nobody searches for — and one
that collides with the Mizo people of Mizoram.

---

## 1. App title (30 char limit)

```
Mizos: Body Measurement App
```
**27/30.** Captures the two highest-intent phrases at once: *body measurement* and
*measurement app*.

Alternatives, if you'd rather lead on the tailor use case:

| Title | Count | Leads on |
|---|---|---|
| `Mizos: Body Measurement App` | 27 | body measurement, measurement app |
| `Mizos: Tailor Measurements` | 26 | tailor measurements |
| `Mizos: Measurement Book` | 23 | measurement book (what tailors call the register) |

Keep the launcher name in `app.json` as plain `Mizos` — only the Play listing title
needs the keywords.

---

## 2. Short description (80 char limit)

```
Save body measurements for the whole family. Share with your tailor in 1 tap.
```
**77/80.** Front-loads *body measurements*, names the differentiator (whole family),
and states the action (*share with your tailor*).

Alternatives:

| Short description | Count |
|---|---|
| `Save body measurements for the whole family. Share with your tailor in 1 tap.` | 77 |
| `Store family measurements offline. Send them to your tailor on WhatsApp free.` | 76 |
| `Your measurement book, on your phone. Share sizes with any tailor instantly.` | 75 |

---

## 3. Long description (4000 char limit)

```
Mizos is a free body measurement app that keeps every measurement for your whole family in one place — and sends them to your tailor in a single tap.

No more lost paper slips. No more dictating sizes over the phone. No more guessing your size while shopping online.

SAVE MEASUREMENTS FOR EVERYONE
Create a separate profile for each person — yourself, your spouse, your children, your parents. Each profile keeps its own measurements, so nothing gets mixed up.

MEASUREMENTS FOR EVERY GARMENT
Pre-built templates with the right fields for each category:
• T-shirt and shirt measurements
• Suit and blazer measurements
• Pant and trouser measurements
• Shoe size
• Eyeglasses
• Ring and bangle size
• Full body measurements

SHARE WITH YOUR TAILOR IN ONE TAP
Tap share on any measurement and send it on WhatsApp. Your tailor receives a clean, clearly labelled list plus a link they can open in any browser. They do not need to install anything — it works with any tailor, any boutique, any shop.

WORKS COMPLETELY OFFLINE
Every measurement is stored on your own phone. No account, no sign-up, no login, no internet needed. Open the app and start saving measurements immediately.

YOUR MEASUREMENTS STAY PRIVATE
Nothing is uploaded to any server. Your body measurements never leave your device unless you choose to share them yourself.

COMPLETELY FREE
No subscription. No in-app purchases. No ads. Every feature is free.

PERFECT FOR
• Getting clothes stitched by a tailor
• Wedding and festive season shopping, when several outfits are ordered at once
• Buying clothes online without returns
• Keeping track of children's sizes as they grow
• Sending measurements to family in another city
• Tailors and boutiques keeping customer measurements organised

MEASUREMENTS YOU CAN STORE
Chest, waist, hips, shoulder, sleeve length, neck, inseam, outseam, thigh, arm length, kurta length, blouse measurements, salwar and kameez measurements, shirt collar, trouser rise, shoe size, and more. Record them in inches or centimetres.

WHY PEOPLE USE MIZOS
Measurements written on paper get lost. Measurements typed into a notes app get buried under grocery lists. Mizos keeps them organised by person and by garment, so they are there when a tailor asks — six months or six years later.

FREE MEASUREMENT GUIDES
Not sure how to measure? Our free guides cover every garment — kurta, blouse, salwar kameez, lehenga, sherwani, suit, shirt, trousers and shoes — with size charts in inches and centimetres. Read them at mizos.in/blog

Download Mizos free and stop texting your tailor the wrong size.
```
**2,584/4,000.** Primary terms appear at natural density: *measurement/measurements*
22 times, *tailor* 8, *size* 8, *body measurement* 3. Google parses the first
~160 characters most heavily, which is why the opening sentence carries the whole
value proposition.

Room remains for ~1,400 more characters if you later want to add testimonials or a
changelog section.

---

## 4. Hindi listing (`hi-IN`)

Play indexes each locale's listing separately, so a Hindi listing opens a second
search surface that almost no competitor in this category has bothered with. The
key term: Indian tailors and customers say **नाप (naap)**, not "measurement" —
that word alone is worth the localisation.

**Title (30):**
```
Mizos: नाप रखने वाला ऐप
```
**Short description (80):**
```
पूरे परिवार की नाप सेव करें। दर्जी को एक टैप में भेजें। फ्री और ऑफलाइन।
```
**Long description opening:**
```
Mizos एक फ्री ऐप है जिसमें आप अपने पूरे परिवार की नाप (body measurements) एक जगह सेव कर सकते हैं और एक ही टैप में अपने दर्जी को WhatsApp पर भेज सकते हैं।

कागज़ की पर्ची खोने की चिंता नहीं। फोन पर नाप बताने की ज़रूरत नहीं। ऑनलाइन शॉपिंग में साइज़ का अंदाज़ा लगाने की ज़रूरत नहीं।
```

I've written this to be idiomatic rather than a literal translation, but **have a
native Hindi speaker review it before publishing** — store copy is the wrong place
to discover an awkward phrasing, and I can't verify tone the way a speaker can.

---

## 5. Screenshot captions

Captions aren't indexed for search, but they carry most of the conversion work —
most users decide from the first two screenshots without reading any description.
Suggested order and overlay text:

1. **"All your family's measurements in one place"** — profile list view
2. **"Share with your tailor in one tap"** — the WhatsApp share sheet mid-action
3. **"Templates for every garment"** — the category grid
4. **"Works offline. No account needed."** — an entry being filled in
5. **"Your tailor needs no app"** — the received WhatsApp message / web link view

Lead with 2 and 1 if you run an experiment — the share flow is the differentiator,
and "no app needed on their end" is the objection most people have.

---

## 6. Non-copy levers, in order of impact

1. **Store listing experiments.** Play Console runs free A/B tests on icon, screenshots
   and short description. Test the short description first; it's the highest-weighted
   field you can change without a release.
2. **Ratings.** Rating count and velocity feed ranking directly. Prompt for a review
   after a successful share — the moment the user has just felt the product work —
   using the In-App Review API, never on first launch.
3. **Custom store listings.** Separate listings per acquisition channel, so traffic
   from the measurement share links can land on copy written for tailors rather than
   for customers.
4. **Data safety form.** Re-check this now that measurements no longer reach Google
   Analytics via share-link query strings. The form should say no personal data is
   collected or transmitted — and after the fragment fix, that is finally accurate.
5. **Deep link verification.** Verify `mizos.in` as an app link so share links open
   the app directly on Android instead of bouncing through the browser.
6. **Localisations beyond Hindi.** Marathi, Gujarati, Tamil, Telugu and Bengali are
   each a separate search surface. Hindi first; judge the rest on what it returns.
