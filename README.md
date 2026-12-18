# WEDA — Sainik School & RMS Landing Page

One-page landing site for **WEDA – The Winning Edge Defence Academy**, promoting Sainik School
and Rashtriya Military School entrance preparation for Class 6th and Class 9th.

Built to match the branding of `thewinningedge.co.in` — the palette, type and layout language
were read directly off the live site (red `#e11d2e`, ink `#0c0c0e`, warm paper `#f8f5ef`;
Anton / Archivo / IBM Plex Mono).

---

## What it is

| | |
|---|---|
| **Frontend** | One static `index.html`. No build step, no framework, no bundler. |
| **Backend** | None. Four HTML pages, one stylesheet, images. |
| **Leads** | Every call-to-action opens the WEDA CRM enquiry form, so the lead is recorded in the CRM. |
| **Weight** | One HTML file + Google Fonts. No payment script, no form library, nothing third-party on load. |

The spec asked for React + Tailwind "if supported by the existing project". There was no existing
project, and the traffic is Meta/Instagram/WhatsApp ads on mobile — so a single static page that
needs no hydration and no build is both faster and easier for the academy to edit. Everything the
spec needed from components is handled by one design-token block at the top of the stylesheet.

---

## 1. Configure (5 minutes)

### Contact details, video and social links

Open `index.html`, find the `const WEDA = { … }` block near the bottom. Everything is there:

```js
whatsapp:     "917417656633",          // country code, no "+", no spaces
whatsappShow: "+91 74176 56633",
phone:        "+917417920356",
phoneDisplay: "+91 74179 20356",
youtubeUrl:   "https://youtu.be/BDSPUf4ycBo",
crmFormUrl:   "https://crm.thewinningedge.co.in/form.html",
privacyUrl:   "privacy.html",  termsUrl: "terms.html",  refundUrl: "refund.html",
waMessages:   { admission: "..." }     // pre-fills the footer WhatsApp chat
```

Both numbers and all social links were read off `thewinningedge.co.in`, so they match the main
site.

The video is a click-to-load facade: no iframe, no player and no YouTube request until the visitor
clicks the card, and then it plays in place.

### Photographs

Drop these four files into `assets/`. Each slot shows a designed dark placeholder with the WEDA
mark until its file exists, so the page never shows a broken image and never looks unfinished.

| File | Where | Suggested size |
|---|---|---|
| `assets/hero-cadets.webp` | Hero, right side | 1600 × 1200 |
| `assets/video-thumb.jpg` | Video thumbnail | present (the YouTube frame for the video above) |
| `assets/sainik-cadets.webp` | Sainik School section | 1500 × 1000 |
| `assets/rms-cadets.webp` | RMS section | 1500 × 1000 |

Export as WebP (or AVIF) at ~75% quality. Nothing else needs to change — the page detects the file
and swaps it in automatically.

---

## 2. The CRM enquiry form

Every **Enquire**, **Apply for Admission** and **Register Now** button opens one link in a new tab:

```js
crmFormUrl: "https://crm.thewinningedge.co.in/form.html"
```

That is the public enquiry form of the WEDA CRM (`weda-crm`). The parent fills in name, phone,
email, date of birth and what they are interested in, and the lead is written straight into the
CRM with the source `Enquiry Form`. To point every button somewhere else, change that one line.

**No payment is taken on this site and no fee is shown on it.** There is no payment link, no
checkout and no payment code. A counsellor settles any fee with the parent off the page.

The only WhatsApp link left is the number in the footer, which opens a chat with the admission
message already typed.

---

## 3. Deploy

```bash
npm i -g vercel
vercel          # preview
vercel --prod   # production
```

Nothing needs environment variables: the site is static and has no serverless functions. Any
static host works the same way.

---

## 4. Test

Open the page and check:

- [ ] Sticky nav, smooth scrolling, every CTA
- [ ] Every APPLY FOR ADMISSION button opens the CRM enquiry form in a new tab
- [ ] ENQUIRE FOR CLASS 6 / 9 open the same CRM form
- [ ] REGISTER NOW opens the same CRM form — no payment page anywhere
- [ ] The footer WhatsApp link opens WhatsApp with the message pre-filled
- [ ] The video card plays the video in place on the first click
- [ ] Mobile: no horizontal scroll, sticky bottom bar, both buttons usable one-handed

---

## 5. `online-course.html` — the online course page

A second landing page for the online pre-foundation course: Sainik School & RMS entrance
for Class 6th and Class 9th entry. With `cleanUrls` it serves at `/online-course`.

It is the same single-file build as `index.html` — the same design tokens, the same icon
sprite, the same nav, ticker, reveal-on-scroll and sticky mobile bar — so the two pages stay
visually identical. It has its own `const WEDA = { … }` block near the bottom.

```js
whatsapp:   "918279860459",               // online course enquiry number
crmFormUrl: "https://crm.thewinningedge.co.in/form.html",
```

**It is deliberately evergreen.** No batch date, start date, year, duration or fee appears
anywhere on it — not in the copy, not in the title, not in the structured data. The same
page therefore serves every intake and never goes stale, which is why it is named for the
course and not for a batch. The counsellor gives the parent the dates on the call.

**No fee, amount, discount or payment plan appears on this page** either, exactly as on
`index.html`. Every button — Register Now, Enquire for Class 6 / 9 — opens the CRM enquiry
form.

Eligibility is written by class, not by year ("currently in Class 3" → Class 6 entry,
"currently in Class 6" → Class 9 entry), so it stays true for every batch.

Six sections, kept deliberately short: hero → who can join → course features → online
support → admission → final call. The feature cards are icon and title only; the numbers
that matter (39+ weekly tests, 13 monthly, 5 mocks, 5 past papers) sit in the strip below
them rather than being repeated in prose.

There is no video section: the course broadcast listed a "Course Overview" video but gave
no link. Drop one in by copying the `.video-card` block out of `index.html`.

---

## 6. `crash-course.html` — the 40-day crash course page

A campaign page for the 40-day online crash course for the **Sainik School Class 6th**
entrance. With `cleanUrls` it serves at `/crash-course`. Same single-file build and same
design system as the other two pages.

**This page is dated on purpose**, and is the exception to the rule that governs
`online-course.html`. A crash course is sold on its start date, so the dates are the
offer, not decoration. They live in three fields at the top of the config block:

```js
batchStartShow: "21 December",                 // shown on the page
batchStartISO:  "2026-12-21T00:00:00+05:30",   // drives the countdown
liveShow:       "19 December",                 // the YouTube live session
```

Change those for the next run and the hero, the countdown and the live card all follow.
The three dated strings written into the copy (hero image tag, the join steps, the live
card) still need editing by hand.

**The WhatsApp keyword is the whole funnel.** The campaign asks parents to send the words
*21 December*, so every WhatsApp button on the page opens a chat with exactly that text
already typed:

```js
whatsapp:  "917417656633",
waKeyword: "21 December",
```

Keep `waKeyword` identical to the words in the campaign creative — the office sorts leads
by that word. There is no CRM form and no fee on this page; a counsellor settles both on
the call back.

**The countdown expires safely.** Once `batchStartISO` passes, the countdown removes
itself and a line appears in its place reading "This batch has started — WhatsApp us about
the next one", so a page left up after the batch begins never counts down to a date that
is gone.

Five sections: hero → what the 40 days cover → the live session → how to join → final
call.

---

## 7. `gurukul-kurukshetra.html` — the Gurukul Kurukshetra entrance page

A campaign page for the **Gurukul Kurukshetra entrance examination 2027**, at
`/gurukul-kurukshetra`. The only page here that is not about Sainik School or RMS, kept in
this repo because it is the same WEDA admissions site and the same single-file build.

Evergreen, like `online-course.html` and unlike `crash-course.html`. The campaign
broadcast gave a batch running 4 January to 15 March 2027, a ₹16,500 fee, a ₹12,500 early
bird and a payment plan — **none of it is on the page**. There is no start date, no end
date, no duration, no countdown and no amount anywhere, so the same page serves every
intake. A counsellor gives the parent the dates and the fee on the call.

Only the timings survive in the config block, because they do not change between batches:

```js
classTime: "4:00 PM – 6:00 PM",
classDays: "Monday to Friday",
crmFormUrl: "https://crm.thewinningedge.co.in/form.html",
```

**Two batches, not two pages:** Class 6 & 7 and Class 8 & 9 are shown as a pair of cards in
one section.

Every CTA is **Book a Free Call** (`data-admit`, opens the CRM enquiry form) or
**WhatsApp** (`data-wa`) — see the CTA rule below. No payment is taken on the page.

Six sections: hero → the two batches → what you get → schedule → admission → final call.

---

## Structure

```
index.html                  the whole page — config block near the bottom
online-course.html          online course page — evergreen, its own config block
crash-course.html           40-day crash course — dated on purpose, WhatsApp keyword
gurukul-kurukshetra.html    Gurukul Kurukshetra entrance — evergreen, no fee
privacy.html  terms.html  refund.html
assets/                     hero-cadets · sainik-cadets · rms-cadets · video-thumb
vercel.json  package.json
```

### Two CTAs, and only two

**Every button on every page reads "Book a Free Call" or "WhatsApp". Nothing else.**
Not "Register Now", not "Apply for Admission", not "Enroll". This is a standing rule from
the academy and it has had to be applied twice, so check it before shipping a new page —
a page copied from another one tends to drag the old labels along:

```
grep -nE 'Register|Apply|Enroll' *.html
```

| Button | Where | Goes to |
|---|---|---|
| **Book a Free Call** (`data-admit`) | nav, hero, cards, final CTA, mobile bar | CRM enquiry form |
| **WhatsApp** (`data-wa`) | nav, hero, cards, final CTA, mobile bar, footer | WhatsApp, pre-filled |

### No price, anywhere

**No page shows a fee, discount, saving or payment plan**, even when the campaign
broadcast leads with one — as the Gurukul and online-course broadcasts both did. A
counsellor settles the fee with the parent on the call. Check with:

```
grep -nE '₹|&#8377;' *.html
```

There is no enquiry form on the page itself and no Contact Us button: the page collects nothing,
it hands the visitor to the CRM form.

> **Worth knowing:** the online payment page and the server-side payment code (`api/`, `test/`,
> `.env.example`) were removed. They are still in the history of `sainik-rms-2026` if online
> payment is ever wanted back.

### What the page does not claim

No success percentages, selection counts, achievements or testimonials appear anywhere: the brief
ruled them out and none were supplied. Trust is carried by the structure of the programme, the
Col Amardeep SM (Retd) video and the demo offer. No fee or amount is stated on the page at all,
and the demo is never described as free — a counsellor settles that with the parent off the page.
