# Moving LikeAPPro off Firebase: a decision record

- **Author:** Yan Duarte
- **Last updated:** 2026-08-26
- **Written:** 2026-08 (retrospective, from the decisions made during the 2025 migration)
- **Status:** Shipped. The old stack is retired.
- **Product:** LikeAPPro, a subscription photo and video editing app for iOS and Android. Professional photographers and influencers create presets, users subscribe, and a fixed share of subscription revenue is paid back to the creators.

I am a co-founder and partner. I ran engineering until 2022 and have been non-operational since, so this migration was planned and executed on my own time, outside any employment relationship, and handed to the incoming team afterwards. That constraint shaped most of what follows: every choice here was made by someone with a few hours a week, no dedicated observability, and no appetite for operational surface.

---

## Context

The product ran on Firebase: Firestore for data, Firebase Auth for identity, Cloud Storage for assets, Cloud Functions for the backend, and BigQuery for reporting. It served a monthly active base in the low tens of thousands, a scale that had been flat for a while, with growth handled by partners rather than by engineering.

That stack was the right call at launch and stayed fine for years. What broke it was not scale. It was the shape of the questions we started asking.

## The problem

Three things were pulling in the same direction.

**Search cost more than it was worth.** A LIKE-style search on a document store meant denormalizing title fragments into token arrays inside each document, so every write had to maintain a search index by hand and every schema change had to remember to. The cost was paid on write, forever, for a feature that had not been proven.

**Reporting had already left the database.** Queries by period, or with any grouping, performed badly enough that the back office had been moved to BigQuery. That worked, but it meant every new question required a new scheduled query, and questions over the full history were slow enough that nobody asked them casually. Two systems, one of them a warehouse export, to answer "how much does this creator get paid this month".

**Creator payouts were manual.** A fixed share of subscription revenue is split across creators in proportion to how much their presets were used, which makes usage a financial record rather than an analytics number. Computing that meant exporting from BigQuery, opening a spreadsheet, building a pivot table by creator, writing a statement for each one, sending it over WhatsApp, waiting for an invoice, and paying. One to two hours per cycle, every cycle, done by a partner rather than by the system.

None of these was urgent on its own. Together they described a data model that no longer matched what the product was being asked to do.

## Options considered

**Stay on Firestore and keep working around it.** Cheapest today, and honest to consider: nothing was on fire. Rejected because every workaround already in place (token arrays, the BigQuery export, the spreadsheet) was a permanent tax on a small team, and the list was growing rather than shrinking.

**Managed Postgres plus separate auth, storage and compute.** Maximum flexibility, and the choice I would probably make with a team behind me. Rejected because it replaces one bundled platform with four services to wire, secure and operate, and I do not have the hours. Operational surface is a cost like any other, and for a product maintained on a few hours a week it is the dominant one.

**Supabase.** Postgres with real indexing and a real query planner, plus auth and storage in the same bundle. This is what made it the right answer rather than merely a good one: it replaced the whole Firebase package in a single move instead of reassembling the pieces, so the migration was one decision rather than four.

Backend moved from Cloud Functions to NestJS on a single EC2 instance behind nginx.

## Decision

Move to Supabase. Model the schema relationally by hand from the existing Firestore structure, then use AI assistance for the DDL and index work. Migrate incrementally, never in one cutover, and keep the old system authoritative until the new one has proven itself under real traffic.

## Data model

I drew the full relational model by hand before writing any code, working from the document structures rather than translating them mechanically. The parts that mattered most were the ones Firestore had been hiding: presets belong to packs, packs carry a creator partnership that can pair a photographer with an influencer, usage events attribute to presets, and payouts aggregate usage into a per creator, per period balance. In the document model those relationships lived in denormalized copies and application code. In the relational model they are foreign keys, and the payout query became a query instead of a pipeline.

One detail in that model matters more than the rest. A use is recorded only when a preset was applied and the photo actually exported, and it carries a uniqueness key on preset plus user plus photo, so a user tapping export repeatedly counts once. Idempotency on that event is not a nicety: it is what stops a double tap from moving money.

## How the migration ran

**Backfill through private endpoints.** I built endpoints in the new NestJS service that read from Firebase and wrote normalized rows into Postgres. They ran locally and were never exposed.

**Reference data and transactional data treated differently.** Packs and presets change rarely, and only when the team closes a new partnership, so they were a one time load. User data (profiles, payments, subscriptions) changes continuously and needed a different mechanism.

**Idempotent, resumable backfill for user data.** The script processed users in batches ordered by oldest `updated_at` first, checking existence and upserting. Safe to re-run, safe to interrupt, and naturally convergent, which matters when the person running it has an hour on a weeknight rather than a maintenance window.

**Dual-write during the transition.** The Apple and Android subscription webhooks, still running on Cloud Functions at that point, were changed to write to both Firebase and Postgres. Any new or changed subscription landed in both, so the new database never fell behind while the old one stayed authoritative.

**Analytics moved off BigQuery.** Private endpoints pulled usage data and payment distribution out of BigQuery into purpose built tables. The dashboard now reads relational data with real relations instead of a warehouse export, and BigQuery was retired.

**Strangler cutover for application logic.** The NestJS service went in front of the existing Cloud Functions, initially just calling through to them. A progressive rollout then moved an increasing share of users onto the new paths until the old ones were empty.

**Lazy auth migration.** On login, authenticate against Firebase, take the resulting profile, and provision the user in Supabase preserving their existing key. No forced password reset for the whole base and no bulk hash import. Apple and Google sign-in were added at the same time, which the app had not offered before. This is the one place where I rejected the approach an AI assistant proposed and used my own.

Running two auth systems for a few months was a deliberate cost, paid to protect the experience of active users. Once lazy migration had covered the active base, only emails were imported for the dormant tail, so a dormant user's first login after the cutoff triggered a reset. That confined the disruption to users who were not active anyway.

## Verification

Row counts per table against the source, plus the `updated_at` watermark so each incremental run picked up only what had changed rather than reprocessing everything. Combined with dual-write, reconciliation was continuous rather than a one time audit, and the new dashboard was cross checked against figures the partners already knew from the old process.

The honest limit: row counts catch missing rows, not corrupted fields. The cross check against known payout figures is what covered that, and it covered it for the numbers we happened to know, not for every field.

## Rollback

The design was the rollback plan. Because Firebase kept receiving writes throughout, it stayed current and authoritative for the whole transition, so reverting meant taking the rollout percentage back to zero. There was no downtime at any point.

## What I deliberately did not build

Creator share had historically included a weight for referral acquisition, built on Firebase Dynamic Links. When that product was discontinued the capability was lost, and my partners asked me to bring it back as part of the migration.

I shipped usage based share only, and told them why. The payout pool is heavily concentrated. For most creators a second weighting dimension would have moved an irrelevant fraction of their payout, and for the handful who earn most of the pool it would have added a new way to get a large number wrong, against the people whose income depends on it most. A wrong feature is a deploy away from fixed. A wrong payout is money that already left, and a conversation with a professional about it.

There was also a diagnostic argument for sequencing. Changing the allocation rule in the same move that changed the database underneath it means that if a payout comes out wrong, you cannot tell which change caused it.

The link weighting has since been built, on a redirect service another engineer on the team implemented on our own infrastructure to replace what Dynamic Links used to do. It passes tests and is still not enabled, pending validation against real payout cycles.

## What did not work

Search was one of the three things that justified the move, and as a user facing feature it did not land.

After the migration I shipped in-app search across creators, categories and tags, expecting people to look for something like "beach" and get the right presets back. The app sees somewhere between twenty-six and fifty-two searches a month, flat across months, against a monthly active base of more than ten thousand. That is a fraction of one percent. As a discovery feature it is not being used.

The same index did pay off on the back office side, where filtering by period and by creator is what the partners actually use when reviewing the numbers, and that half was worth building.

What I would do differently is validate the demand before building the affordance. The analytics were already in place and could have told me whether anyone was hunting for content at all before I assumed a search box was the answer. There is also an arithmetic argument I did not make at the time: around two hundred presets had any usage in the period, which is a catalogue small enough to browse end to end, so there was not much to search through. My read now is that people browsing a photo app scroll rather than type, and the same intent would have been better served by curated collections on the home screen.

## Outcome

BigQuery retired and the reporting pipeline collapsed into the primary database. Monthly infrastructure cost roughly halved. Zero downtime through the transition, and no forced password reset for any active user.

The payout cycle went from one to two hours of manual work to a self serve dashboard: subscription revenue arriving from Apple, Google Play and Stripe on three different settlement cycles is reconciled, allocated across creators in proportion to preset usage, and exposed as a running balance each creator can see at any time, upload their invoice against, and request payment for.

The reporting side also stopped being a warehouse export. Usage, distribution across creators and payout history are now queries against relational data with real relations, filterable by period and by creator, which is what the partners actually use when reviewing the month.

One more thing came out of the rollout. The setup originally ran behind a load balancer with room to scale horizontally. Real traffic never came close to justifying it and it was a visible line on the bill, so I removed it and consolidated onto a single instance. That is a single point of failure, and it is the right trade at this volume: short unavailability is acceptable for this product, putting the load balancer back is a known path because it already ran in production, and paying every month for availability the product does not need was the worse call.
