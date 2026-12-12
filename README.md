# Zajel: a case study

**A Chrome extension for publishing and scheduling Facebook group posts:** write one advert, generate variants that keep your prices and phone numbers, organise your groups into lists, and run paced campaigns that hand back the link and status of every post.

**Status:** live product with a free tier and a paid tier, distributed through the Chrome Web Store and as a sideloaded build. The source is private; this repository documents what it is, how it is built and what it taught me. Happy to walk through the code on a call.

## Screens

![Publish screen: one advert, three variants, the group list and the post preview](https://github.com/user-attachments/assets/180e37ec-d9ec-42f8-8d0b-4d664832348e)

**Publish.** One advert, three variants (A, B, C), the target groups and a preview per variant, with the campaign counter running in the header.

![Copy studio: generating five variants with the facts locked](https://github.com/user-attachments/assets/3ce089a2-6588-4f64-a145-a7349ff59636)

**Copy studio.** Five variants from one draft. The studio rewrites the wording around prices, numbers and contact details it will not touch.

![Group lists with per-group publish status](https://github.com/user-attachments/assets/84259a67-f5ad-409c-9b4e-3a38df91be18)

**Groups.** Synced groups with lists and filters, and a status per group: fine, waiting for admin approval, rejected.

![Campaign tracking with countdown, pacing and per-post links](https://github.com/user-attachments/assets/bf01aaca-c226-4fc0-b209-3a3658afc997)

**Campaign tracking.** Live countdown, per-group status, pacing controls, and the link to each published post.

---

## The problem

Selling in Egypt often means Facebook groups. A seller joins thirty groups for one neighbourhood or one category, then posts the same advert into each of them, every day, by hand. The posting itself is tedious but simple. The part that breaks people is writing thirty versions of one advert that all still say the same price and the same phone number, and doing it without the account getting restricted for posting identical text everywhere at once.

Zajel is built for that loop, for one seller or a small marketing team, inside the browser where the work already happens.

## What it does

| Area | What the user gets |
| --- | --- |
| Copy studio | Write one draft, get up to five variants (A to E) plus Spintax sentence alternatives, with prices, numbers and contact details locked to the source text. Optional brand memory keeps tone and wording consistent. |
| Groups | Pull the user's groups out of Facebook, classify them (public, private, buy and sell), and save targeted lists per project or area. |
| Campaigns | One-off or recurring schedules (daily, weekly, monthly), a staggered first comment, and follow-up comments with images. |
| Pacing | Randomised intervals between groups with an automatic slow-down, variant rotation across the campaign, optional posting through a tab with simulated typing, and an immediate stop if the platform raises a warning. |
| Results | Per-post links, status tracking including posts still waiting for admin approval, and CSV or Excel export of the campaign report. |
| Accounts | Switch between a personal profile and any Page the user manages, with up to three separate Facebook accounts on the paid tier. |
| Plans | A free tier (six groups per campaign, a daily cap on successful posts, one active schedule, one account, three AI requests a day) and a paid tier that removes the group cap, adds Pages, recurring schedules, variant rotation, cloud backup and a much larger AI allowance. |

Interface is Arabic and English.

## How it is built

| Layer | Choice |
| --- | --- |
| Client | A Chrome extension for Chromium browsers on desktop (Chrome, Edge, Brave) on Windows, macOS and Linux |
| Local storage | `chrome.storage.local` and IndexedDB for drafts, media, publishing history and settings, with sensitive records sealed using AES-256-GCM bound to the extension runtime |
| Backend | Supabase: account authentication (email and Google OAuth), entitlement and licence state, and a per-user workspace synced under row-level security |
| AI | A server endpoint for the copy studio by default, or the user's own key (Gemini, OpenAI, Groq or a local endpoint) encrypted locally and sent only to the provider they chose |
| Licensing | Instant activation codes issued after purchase, redeemed inside the extension |

### The shape of it

```
┌──────────────────────────── browser ────────────────────────────┐
│  Extension                                                      │
│   • composer and copy studio ──────────────► AI endpoint        │
│   • group sync and lists                                        │
│   • campaign scheduler and pacing engine                        │
│   • Facebook session (read locally, never uploaded)             │
│   • chrome.storage.local + IndexedDB, sensitive records sealed  │
└───────────────┬─────────────────────────────────────────────────┘
                │ HTTPS
┌───────────────▼─────────────────────────────────────────────────┐
│  Supabase                                                       │
│   • auth (email, Google OAuth)                                  │
│   • entitlements and quotas                                     │
│   • workspace sync: templates, group lists, Spintax sets,        │
│     campaign configuration, protected by row-level security      │
└─────────────────────────────────────────────────────────────────┘
```

The split is deliberate: the things that would hurt if they leaked (the Facebook session, media, the publishing history, a personal API key) never leave the machine. The server only knows who the user is, what they paid for, and the small text settings that let them reinstall without losing their templates.

## Decisions worth explaining

**The model is not allowed to write the facts.** Left alone, a model asked for five versions of an advert will change the price, drop the phone number or invent a discount. So prices, numbers and contact details are extracted from the source text and re-inserted after generation; the model only varies the wording around them. The constraint does more work than the instruction, and it is testable.

**The session stays local.** The extension reads and switches the Facebook session inside the browser to publish what the user asked for. Nothing about that session is transmitted. This is a trust decision as much as a privacy one: a seller will not hand their Facebook login to a server they have never heard of.

**Pacing matters more than volume.** The product's promise is not "post to two hundred groups", it is "post without getting blocked". That is why intervals are randomised, the campaign slows down on its own, variants rotate across groups, and a warning from the platform stops everything immediately rather than continuing politely.

**Entitlements without a billing integration.** Purchase issues an activation code that the extension redeems. It is a shortcut: it keeps the client simple and works for customers who pay through local methods, but it puts a manual step between payment and access, and it is the first thing I would replace with a real billing and webhook flow.

## What building it taught me

- **A business user is not paying for fluency, they are paying for the guarantee that the facts survived.** That is what turned the copy studio from a text generator into a product.
- **The risky part of an automation is not the automation, it is the account it runs on.** Every feature that touches posting had to be judged by "does this make a block more or less likely", not by how much it posts.
- **Trust is a visible architecture.** Being able to say "your session never leaves your browser" closes more sales conversations than any feature list.

## Honest notes

- Zajel automates publishing on accounts the user controls and is not affiliated with or endorsed by Meta. It is a productivity tool for people who already do this work by hand.
- The AI studio sends the draft text the user submits. Nothing else.
- The source is private because this is a product I sell, not a sample. Ask and I will walk through the code, the schema or the pacing logic directly.

