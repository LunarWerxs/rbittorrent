# Commercial licensing

`rbittorrent` is proprietary software owned by **LunarWerx LLC** (All Rights Reserved). It is available under **either**:

1. the free tier in [`LICENSE`](LICENSE), solely for **personal/home non-commercial use** or non-commercial internal use by a **qualified non-profit organization**, or
2. a paid **commercial licence** from LunarWerx LLC for any commercial, business, for-profit, freelance, or government use.

Most individuals running it at home owe nothing.

## Who actually needs the commercial licence

One rule separates them: whether your use is personal/qualified non-profit non-commercial use, or commercial/business/government use.

Under [`LICENSE`](LICENSE), the free tier covers only:

- personal/home use (study, experiment, testing, hobby projects, and private entertainment, with no paid work or commercial advantage); and
- internal non-commercial use by qualified non-profit organizations: registered charities, accredited schools and educational institutions, and non-profit public research institutions.

You do **not** need a commercial licence to:

- run `rbittorrent` at home for personal non-commercial use on your own machines;
- study it, experiment with it, test it, or build a non-commercial hobby project on it; or
- run it inside a qualified non-profit charity, school, educational institution, or non-profit public research body for non-commercial purposes.

You **do** need a paid commercial licence for any commercial, business, for-profit, freelance, or government use. The cases that actually come up:

- a seedbox or managed-download provider running it for paying customers;
- a company using it as part of how it delivers its own product or service;
- a hardware, NAS, or appliance vendor shipping it in something it sells;
- a business running it for its own staff (that is commercial use even though nothing is resold, and it is the case people most often expect to be free — it is not);
- a freelancer or contractor using it for paid work; or
- a government office, agency, or public-sector body.

`rlibtorrent` and `rlibusenet` carry the same proprietary licensing terms in their own repositories, each with its own commercial licence.

## What the commercial licence is priced by

**In the shop: per installation.** The commercial plan at <https://rbt.lunarwerx.com/checkout> covers one installation of rbittorrent, however many people use it. Buy one for each installation. The key from the purchase email goes in Options, Licence; the app sends it to the shop once, then checks about once a day that the subscription is still running.

**A licence id agreed with us directly: active slots, never registered users.** Everything below is about those ids, not about shop keys. An active slot is a distinct authenticated user that has made an authenticated request in the last 24 hours, counted across every daemon reporting under one licence id; a daemon with no such user counts as one slot itself. A business running three daemons for twelve people who all used them today holds twelve slots. An idle daemon holds one. Tiers are bands of active slots, not head counts, so a seat that nobody used costs nothing.

Going over the limit never stops a download, a seed, an add, or an API call. The software says you are over, gives a grace period (14 days by default), and asks you to upgrade. The periodic ping (only sent when a commercial licence id is configured; a free installation sends nothing) sends the licence id, the instance id, the active-slot count, and the version over HTTPS to `licence.lunarwerx.com` — never a torrent name, a file, a hash, or a customer identity.

## Why proprietary and not AGPL

This repository was `AGPL-3.0-only` until 2026-09-20. AGPL closes the hosted-service hole by requiring source, not by requiring a commercial licence, which meant a provider willing to publish its changes could build a commercial service and owe nothing. The owner decided on a proprietary licence instead: free for personal and qualified non-profit non-commercial use, paid for commercial, business, and government use.

The shift landed **before the first release**, while the repository was private, so there is no AGPL-licensed rbittorrent release in the world to keep track of and nobody's deployment to grandfather.

## Contributor rights

Dual-tier licensing only works if the project holds sufficient rights to offer the commercial half. Today it does, completely: every line of this repository is LunarWerx LLC's own work, and no outside contribution has ever been merged. Contributor terms must therefore be in place **before the first one is**.

## Contacting us

See <https://rbt.lunarwerx.com/business> and <https://rbt.lunarwerx.com/checkout>, or contact LunarWerx LLC directly at <https://lunarwerx.com/#contact> (`contact@lunarwerx.com`).

## The standing caution

This is product and engineering reasoning, not legal advice. A software-licensing attorney should review the licence, the contributor agreement, the dependency set, and any compatibility adapters before any public distribution.
