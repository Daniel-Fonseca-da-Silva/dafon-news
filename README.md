# DafonNews

A regional news portal and local-business showcase MVP — built to monetize an existing high-authority social media audience through advertising, sponsored content, and interactive polls.

## Executive Summary

DafonNews is a regional news portal MVP whose primary goal is not organic traffic, but the monetization of a qualified audience already built up on an existing high-authority local social media page. Revenue is generated through ad banners, interactive polls, and sponsored content (blog/advertorial).

The business model is recurring monthly revenue (MRR), with low-ticket contracts sold consultatively to a deliberately limited group of 10–15 local businesses. Traffic acquisition in the initial phase is exclusively paid, via Meta Ads.

## Context & Problem

- The partner social page has a strong, well-established local audience and authority, but monetization so far has been minimal (one-off posts priced around €50–100).
- Local businesses want digital exposure but currently only have access to print newspapers or low-quality regional websites — there is no reference local portal in the market.
- Prospective clients often lack ready graphic artwork/material, which today blocks deals from closing — creative production is bundled into the offering to remove this objection.
- Advertisers ask for performance numbers that cannot currently be presented in a structured way.

## Goals & MVP Success Criteria

- Validate the monetization model (banners + sponsored blog + polls) before investing in a native app.
- Close and retain 10–15 monthly contracts with local businesses.
- Deliver advertisers reliable metrics (clicks, impressions, dwell time) as proof of value.
- Keep operations delegable: once structured, day-to-day content management is handed to the operating partner.

## Business Requirements

| ID | Requirement | Notes |
|----|-------------|-------|
| RN-01 | Recurring monthly revenue (MRR) via low-ticket contracts | Formal contract per client; 3–6 month cycles |
| RN-02 | Intentional cap of 10–15 advertiser clients | Scarcity as strategy; no open self-service sales |
| RN-03 | Consultative, targeted sales | No automated checkout; offered to businesses that already seek the service |
| RN-04 | Tiered commercial plans | E.g. Start Plan (banner) and Launch Plan (sponsored blog) |
| RN-05 | Setup fee charged only in the 1st month and on renewal | Renewals every 3/6 months |
| RN-06 | Art/content creation included in the offer | Removes the main current sales objection |
| RN-07 | Standalone offers landing page, launched ahead of the portal | Already live for early contract pre-sales |
| RN-08 | Low operational load for the founder | Day-to-day operation delegated to the partner once structured |

## Functional Scope — Public Portal

| ID | Requirement | Detail |
|----|-------------|--------|
| RF-01 | Main rotating hero banner | Max 3–5 advertisers per slot; spaced rotation (~1 min between repeats of the same client) |
| RF-02 | Static intermediate banners | Fixed ad positions throughout the page |
| RF-03 | Local-topic poll widget | Manually updated; high-engagement topics (health, politics, local stories) |
| RF-04 | Discreet popup poll | Appears in a screen corner; quick, easy dismissal |
| RF-05 | City news feed | Primary organic journalistic content |
| RF-06 | "Latest News" section + 2 highlights | Defined editorial hierarchy on the homepage |
| RF-07 | Sponsored blog (advertorial) | Business stories, openings, and paid institutional content blended with organic content |
| RF-08 | Paid-traffic campaign support | Trackable URLs (UTM); pages optimized for qualified visits from Meta Ads |

## Functional Scope — Admin Panel

| ID | Requirement | Detail |
|----|-------------|--------|
| RA-01 | Banner management | Advertiser registration, rotation control, 5-per-slot limit |
| RA-02 | Manual poll management | Create, replace, and close polls |
| RA-03 | News and blog publishing/editing | Content editor for daily operation |
| RA-04 | Client & contract management | Plans, contract term (3–6 months), renewal status |
| RA-05 | Advertiser metrics dashboard | Clicks, impressions, dwell time (~10s of attention as reference). Critical requirement — this is the proof of value clients demand |

## Non-Functional Requirements

| ID | Requirement | Rationale |
|----|-------------|-----------|
| RNF-01 | Mobile-first | Traffic mostly originates from social networks, opened in a mobile browser |
| RNF-02 | Minimal infrastructure cost | This is a validation MVP |
| RNF-03 | SEO secondary, but not neglected | Focus on paid traffic; consider optimizing for conversational/AI search (long queries, 8+ words) |
| RNF-04 | Architecture ready for a future native app | Decoupled (headless) backend/API for reuse in a future app (~6 months), including push notifications |
| RNF-05 | High loading performance | Dwell time is a metric sold to advertisers; slowness destroys this KPI |
| RNF-06 | Professional, credible design | Declared differentiator against existing local sites, perceived as low quality |

## Compliance Note

Because the portal tracks visitor behavior (clicks, impressions, dwell time) and runs paid acquisition campaigns with UTM-tagged links (Meta Ads), it must comply with GDPR and EU/ePrivacy cookie consent rules: a consent banner before non-essential tracking, a documented legal basis for analytics/ad tracking, and clear labeling of sponsored/advertorial content as paid.

## Decisions & Constraints

- A website was chosen over a native app at this stage, solely to validate the model. A native app is the confirmed direction if the model is validated (higher conversion, push notifications, and physical lead capture via QR codes at kiosks/points of sale).
- Meta Ads is the sole initial channel. Google Ads was ruled out for now (high CPC and strong competition in the news niche).
- No dependency on email marketing in the MVP.
- Known commercial risk: some advertisers may question an audience generated by paid traffic. Mitigation: the metrics dashboard with dwell time (RA-05).

## Roadmap

| Milestone | Timeline | Description |
|-----------|----------|--------------|
| Contract pre-sales | Now | Early sales via the offers landing page |
| Portal go-live | Target month | Main site operational |
| Billing start | ~30 days after go-live | First charges on closed contracts |
| Native app evaluation | ~6 months | Go/no-go decision conditioned on MVP validation |

## Tech Stack

- PHP 8.3
- Laravel 13
- Tailwind CSS v4
- Pest v4 (testing)

## Getting Started

```bash
git clone <repository-url>
cd DafonNews

composer install
npm install

cp .env.example .env
php artisan key:generate

php artisan migrate

composer run dev
```

`composer run dev` starts the app server, queue listener, log viewer, and Vite dev server together.
