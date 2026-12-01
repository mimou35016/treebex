# PRD: Digital Cards & QR Codes Platform

**Status:** Final draft after discovery (Q1-Q14) · **Date:** 2026-12-01 · **Product name:** TBD (working title: "the Platform")

---

## 1. Overview

### 1.1 Vision
A web app for creating **Digital Cards** (Linktree-style bio/business pages with rich, distinctive, fully customizable templates) and **QR Codes / NFC links** that open them. One block-based engine serves individuals (free, viral) and small businesses/agencies (paid core).

### 1.2 Problem
- Link-in-bio tools look alike and offer shallow customization.
- Printed QR codes break or cannot be edited or measured.
- Local businesses (cafés, salons, shops) need menu, hours, location, and booking on one scannable page, in multiple languages including Arabic (RTL).
- Payments in Algeria are poorly served by Stripe-only products.

### 1.3 Goals
1. Let a user publish a polished card and download a QR code within minutes.
2. Make templates the differentiator: distinct layouts, not color swaps.
3. Make QR/NFC codes durable: dynamic redirect, editable target, never broken by plan lapse.
4. Full EN/FR/AR support with true RTL/LTR and Light/Dark modes from day one.
5. Monetize via Free / Pro / Business with Stripe, Chargily, and manual admin activation.

### 1.4 Non-Goals (MVP)
- Free-form canvas editor (Canva-like).
- Selling or fulfilling NFC hardware or print products.
- Video/music embeds, contact forms, countdowns, reviews.
- Lead capture, Wallet passes, custom domains, verified badges, AI translation, marketplace of third-party templates.
- Native mobile apps (web/PWA only).

---

## 2. Users and Personas

- **Individual / Professional:** freelancer, sales, executive. Needs vCard, socials, booking link. Free tier, may upgrade for templates/branding.
- **Creator:** link-in-bio with socials and links. Free tier, growth channel.
- **Small business owner (paying core):** café, restaurant, salon, retail. Needs menu, hours, location, gallery, product list, many QR codes (tables, windows, flyers), multilingual content, analytics.
- **Agency / team (Business):** manages many cards for clients; needs workspaces, roles, Brand Kits (post-MVP).
- **Platform admin (internal):** moderation, user support, manual billing.
- **Visitor:** scans a QR/taps NFC/opens a link on a phone, often inside Instagram/WhatsApp browsers.

---

## 3. Release Plan

### MVP
- Auth, workspaces, roles, card lifecycle, slugs.
- Block-based card editor with live preview; ~25-30 template looks.
- Dynamic QR (+static export), styling, PNG/SVG export, NFC write helper.
- Public card with SEO, OG images, vCard, PWA, status pages.
- First-party analytics with plan gating.
- Billing: Stripe, Chargily Pay, manual admin activation; entitlements.
- EN/FR/AR UI and per-locale card content.
- Trust & safety tooling and Platform Admin dashboard.

### V1.1
- Print-ready PDF layouts (business card back, table tent, sticker sheet, A4 flyer).
- Two-way lead capture with leads inbox and CSV export.
- AI-assisted translation suggestions.
- Optional 2FA.
- Per-block click-tracking views and block scheduling (if not already available from analytics).

### Later
- Brand Kits, custom domains, Apple/Google Wallet passes, owner tracking pixels (GA/Meta), verified badges.
- Print-on-demand / NFC fulfillment partners (hooks prepared in MVP).
- Video/music embeds, contact form, countdown, reviews blocks.
- Template marketplace / community templates.

---

## 4. Technical Constraints and Stack

- **UI:** Next.js (App Router) + TypeScript; **shadcn/ui** + Tailwind CSS. Use official shadcn/ui components and design tokens only; no ad-hoc custom UI primitives. Compose from shadcn primitives (Dialog, Sheet, Tabs, Form, Table, Chart, etc.).
- **RTL/LTR:** logical CSS properties (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start`, `end`), `dir` set per locale, mirrored directional icons.
- **Themes:** Light and Dark across app and public cards; cards may follow visitor theme or force a card theme.
- **i18n:** `next-intl` with `/{locale}` routing for the app.
- **Data:** PostgreSQL (relational + JSONB), Prisma ORM.
- **Auth:** Better Auth, self-hosted.
- **Storage:** S3-compatible (Cloudflare R2 or MinIO), image optimization, plan-based upload limits.
- **Cache/queue:** Redis; background worker (BullMQ).
- **Email:** Resend or SMTP-compatible abstraction.
- **Architecture:** modular monolith + worker, Docker/VPS-first (regional/European VPS), portable to managed cloud. Public-card and redirect modules structured so they can be split out later.

---

## 5. Functional Requirements

### 5.1 Accounts, Workspaces and Roles
- **Sign-in (MVP):** email + password (verification, reset), magic link/OTP, Google OAuth. Apple and others extensible. No SMS OTP.
- **Workspaces:** every user gets an automatic personal workspace; users may create/join team workspaces.
- **Roles:** Owner, Admin, Editor, Viewer with defined permission matrix (billing and deletion: Owner; members and settings: Owner/Admin; edit cards/QR: Owner/Admin/Editor; read-only: Viewer).
- **Security:** session management (list/revoke sessions), data export, account deletion. 2FA in V1.1.
- **Terms:** explicit acceptance of ToS and Acceptable Use Policy at signup.

### 5.2 Cards
- A workspace has many cards. Each card has a unique slug at `/c/{slug}`.
- **Vanity handles** (`/{handle}`) are a paid/business capability.
- **Reserved words:** `admin`, `api`, `login`, `dashboard`, `pricing`, `q`, `c`, plus brand-sensitive and system names. Format and uniqueness validated.
- **Slug/handle change:** old value redirects (301/307) to the new one.
- **Lifecycle:** `draft`, `published`, `archived`, `duplicate`, `soft-deleted` (30-day retention, then permanent purge).
- **Onboarding:** ask user/business type first, then pre-fill a fitting starter template and blocks (café: menu + hours; creator: profile + links; professional: profile + vCard), all editable.

### 5.3 Card Data Model (JSON)
Each card stores: `templateId`, `layoutVariant`, `themeTokens` (overrides), `defaultLocale`, `locales[]`, and an ordered `blocks[]`. Each block has `type`, `id`, `visible`, per-locale `content`, `style` overrides, and (future) `schedule`. The schema must remain extensible for custom CSS, Brand Kits, custom domains, and new block types without migration of existing cards.

### 5.4 Blocks (MVP)
- **Core:** Profile header (avatar/logo, name, title, bio); Link button (label, URL, icon); Social icons row; Contact / Save vCard (+ tap-to-call/email); Text/heading; Divider/spacer.
- **Business:** Opening hours (with open/closed status); Location (address + map link, no embedded map); Gallery/image; Product/service list (name, price, photo); Menu (structured sections or PDF); Booking/CTA (external link, call, or WhatsApp).
- **Capabilities in MVP:** visibility toggle per block; per-language block content; drag-and-drop reorder.
- **Deferred:** video/music embeds, contact forms, countdowns, review widgets, per-block click-tracking views, block scheduling.

### 5.5 Templates and Customization
- **Customization depth (MVP):** theme tokens + layout variants + block reordering.
  - Tokens: color palettes (Light/Dark or forced card theme), font pairings, backgrounds (solid, gradient, pattern/image), surface styles (glass, flat, bordered, elevated), button shapes/styles.
  - Layout variants: header style, avatar/logo placement, list vs. grid for blocks.
- **Library:** ~8 distinct layout families × ~3-4 style presets (~25-30 looks), grouped by use case (personal/professional, creator, food/café, beauty/services, retail) and visual style (minimal, bold, glass, dark-first).
- **Distinctiveness rule:** each family must have a unique layout, header, and surface structure, not just a palette swap.
- **Quality gate per template:** passes mobile, Light, Dark, RTL (`ar`), LTR (`en`/`fr`) checks, and ships Latin and Arabic font pairings.
- **Access:** Free gets ~4 starter templates; Pro/Business unlock all. Premium templates can be live-previewed with the user's own content before upgrading.
- **Switching templates:** content and blocks are preserved; compatible token overrides carry over with safe fallbacks for incompatible ones.
- **Editor:** live phone-frame preview with Light/Dark and RTL/LTR toggles.
- **Authoring:** first-party templates only in MVP; schema ready for community templates.

### 5.6 QR Codes and NFC
- **Model:** every card gets a dynamic QR via the redirect endpoint `/q/{code}`. Targets are editable at any time without reprinting. A static QR export is available for permanent, no-dependency use (direct vCard, Wi-Fi, etc.).
- **Content types (MVP):** Card URL (primary), plus standalone URL, vCard, Wi-Fi, plain text, WhatsApp/Email quick links.
- **Styling:** foreground/background colors with contrast/scannability validation, dot and eye styles, center logo upload, optional CTA frames ("Scan me").
- **Export:** PNG and SVG in MVP; print-ready PDF in V1.1.
- **NFC (Option B):** same `/q/{code}` used for NFC taps; source attribution (`?src=nfc` vs. QR default) in analytics. Built-in Web NFC "Write to tag" flow (Android Chrome) with an optional lock-tag warning; step-by-step instructions and copy-URL tools for iOS.
- **Security and recovery:** owners can deactivate, rotate, or reassign any `/q/{code}` immediately (lost or stolen cards) without breaking the card.
- **Durability rule:** a lapsed plan never kills a live code (see 5.9).
- **Hooks:** webhook/handoff hooks and pre-assignable codes so a print shop or partner can later receive approved artwork and code URLs.

### 5.7 Public Card Experience
- **SEO:** per-card title and description; `index`/`noindex` toggle (default noindex for Free personal cards, index for Pro/Business); canonical URLs; `hreflang` for multilingual cards.
- **Social previews:** auto-generated OG/Twitter images (name, avatar/logo, template colors).
- **Sharing:** copy link, Web Share sheet, in-card QR modal.
- **Visitor actions:** one-tap vCard, tap-to-call/email/map, PWA / Add to Home Screen.
- **Branding:** subtle "Made with [brand]" badge on Free; removable on Pro/Business.
- **Status pages:** localized, neutral pages for unpublished, suspended, and deleted cards (not raw 404).
- **Language resolution:** explicit path/query override, else visitor browser preference, else card default; visible language switcher; QR URL always language-neutral.
- **Quality:** WCAG AA contrast and accessibility baseline (keyboard, screen-reader labels); strict mobile-first performance budget; verified rendering in Instagram and WhatsApp in-app browsers.
- **Rendering strategy:** cached SSR/ISR with on-demand revalidation on publish/update/toggle.

### 5.8 Localization
- **UI languages at launch:** English (`en`), French (`fr`), Arabic (`ar`), with `/{locale}` routing; `ar` is RTL, `en`/`fr` LTR.
- **Card content:** stored per locale; fallback to the card's default language; the editor flags untranslated blocks/fields.
- **Plan gating:** number of active content languages per card (e.g. 1-2 on Free, more on Pro/Business).
- **Formatting:** locale-aware numbers, dates/hours, prices, and currencies.
- **Fonts:** every template defines a Latin and an Arabic pairing.
- **Translation workflow:** manual entry in MVP; AI-assisted suggestions in V1.1.

### 5.9 Plans, Billing and Entitlements
**Working plan structure** (confirm limits before build):
- **Free:** 1 card, 1 dynamic QR code, ~4 starter templates, visible brand badge, scan/view counter only, limited languages per card.
- **Pro:** multiple cards, unlimited styled QR codes, all templates, detailed analytics (90 days), no badge, vanity handle, more languages.
- **Business:** everything in Pro plus team seats and roles, higher card volume, 12-month analytics with CSV export; Brand Kits and custom domains when released.
- **Trial:** 14-day Pro trial where applicable. Monthly and yearly cycles (yearly discounted).

**Payment channels:**
- **Stripe** for international payments.
- **Chargily Pay** for Algeria (CIB and Edahabia) with webhook verification and idempotent updates.
- **Manual admin activation/extension** for cash/offline payments: payment method, reference/receipt note, duration, and an immutable audit log (who, what, when).

**Unified entitlements:** all three channels write to a single subscription/entitlement state that the app reads for gating.

**Graceful downgrade (hard rule):** on lapse or downgrade, published cards and dynamic QR/NFC codes keep working. Premium features lock, the brand badge returns, excess cards/QR codes become read-only/unpublishable-to-new rather than deleted, and the owner is notified with a path to restore.

### 5.10 Analytics and Privacy
- **Collection (first-party, cookie-less):** no third-party tracking cookies; visitor approximation by hashing IP + User-Agent with a rotating salt; raw IPs never stored; country-level location only.
- **Events:** QR/NFC scans logged server-side at `/q/{code}` asynchronously; card views and per-block clicks via a lightweight client beacon; bot/crawler filtering.
- **Gating:** Free: totals only. Pro: time series, top blocks, devices/OS, countries/referrers, 90 days. Business: ~12 months, CSV export, workspace/team views.
- **Retention:** raw events 90 days, then daily aggregates kept per plan retention.
- **Privacy:** privacy-notice link in the card footer; data export and deletion honoring GDPR and Algerian data-protection expectations. Owner-supplied GA/Meta Pixel IDs are post-MVP (consent responsibility on the owner).
- **UI:** charts built with shadcn/ui chart components.

### 5.11 Trust, Safety and Platform Admin
- **Link safety:** check destination URLs (e.g. Google Safe Browsing) on save and via periodic re-checks; flagged URLs are blocked and the owner notified.
- **Audit:** every change to a dynamic QR/NFC destination is logged.
- **Interstitial:** a warning page is shown selectively (flagged/suspicious destinations, risky changes), never for normal traffic.
- **Reporting:** "Report" on every public card feeds an admin moderation queue; dedicated abuse/legal contact channel.
- **Actions:** suspend a card, disable/rotate a QR code, suspend a workspace/account, each rendering a neutral notice page.
- **Signup protection:** email verification, Turnstile/CAPTCHA, rate limiting, disposable-email blocking, reserved/sensitive handle blocking, Free-tier limits.
- **Platform Admin (MVP):** strictly authorized internal area with full audit logs: moderation queue, user/workspace search, suspensions, manual plan activation. Verified badges deferred.
- **Policies:** Terms of Service, Acceptable Use Policy, Privacy Policy, abuse contact.

---

## 6. Core Entities (high level)

- **User**, **Session**, **Workspace**, **Membership** (role).
- **Card** (slug, handle, status, templateId, layoutVariant, themeTokens, defaultLocale, JSONB blocks).
- **CardLocaleContent** (or embedded per-locale content in blocks).
- **Template** (family, preset, tokens, supported locales/fonts, access tier).
- **QRCode** (code, type, target, status, style, source tracking, owner workspace, created/rotated history).
- **QRDestinationChange** (audit).
- **Asset** (uploads, size, type, scan status).
- **Subscription**, **Entitlement**, **PaymentRecord** (channel: stripe/chargily/manual), **ManualActivation** (audit fields).
- **AnalyticsEvent** (raw, 90 days), **AnalyticsDaily** (aggregates).
- **Report**, **ModerationAction**, **AuditLog**.
- **ReservedSlug**.

---

## 7. Key User Flows

1. **Signup to first card:** sign up (email/Google) → accept terms → choose type → pre-filled template → edit blocks in live preview → publish → download QR.
2. **Edit and switch template:** change template; content preserved; overrides carried where compatible.
3. **Print-and-update:** print QR → later change target; audit entry; safety check; redirect updated instantly via cache invalidation.
4. **NFC card:** open Write-to-tag on Android Chrome (or follow iOS guide) → tag opens `/q/{code}?src=nfc`.
5. **Upgrade:** preview premium template with own content → pay via Stripe/Chargily → entitlements update; or pay cash → admin activates manually.
6. **Lapse:** plan expires → cards and QR keep working → premium locked → notification → restore on renewal.
7. **Abuse report:** visitor reports → moderation queue → admin suspends card/QR → neutral notice page.
8. **Lost physical card:** owner deactivates/rotates the code; the digital card is unaffected.

---

## 8. Non-Functional Requirements

- **Performance:** public card load under 2 s on mid-range mobile over 4G; `/q/{code}` redirect under 100 ms server-side (Redis-backed lookup, async non-blocking scan logging).
- **Availability:** 99.9% for public cards and redirects; uptime monitoring and alerts from day one.
- **Scale target (12 months):** ~10,000 users, ~50,000 cards, ~1M scans/month, with headroom and periodic review.
- **Backups/DR:** automated daily PostgreSQL backups (14-30 days retention), periodic restore verification, RPO ≤ 24 h, RTO a few hours.
- **Security:** OWASP baseline, secrets management, rate limiting, TLS everywhere, dependency scanning, upload type/size limits and scanning.
- **Observability:** error tracking, structured logs for redirects, webhooks, auth, billing; real-time alerts.
- **Compatibility:** latest major desktop/mobile browsers, iOS 15+, Android 8+, Instagram and WhatsApp in-app browsers; full RTL/LTR and Light/Dark verification; strict adherence to Next.js + official shadcn/ui.
- **Accessibility:** WCAG AA baseline across app and public cards.
- **Compliance:** GDPR and Algerian data-protection alignment; cookie-less default analytics; export/deletion flows.

---

## 9. Success Metrics

- **Activation:** % of signups who publish a card within 24 h and download/export a QR code.
- **Engagement:** scans/taps per active card, active cards per workspace, weekly returning editors.
- **Conversion/Revenue:** Free to Pro/Business, trial to paid, MRR, and revenue split by Stripe / Chargily / manual.
- **Quality/Safety:** card load time, redirect latency, abuse/takedown rate per 1,000 cards.

---

## 10. Risks and Mitigations

- **QR bait-and-switch / phishing:** link safety checks, audit logs, interstitials, fast takedown tools.
- **Domain reputation damage:** strict moderation and Safe Browsing monitoring; consider separating the redirect domain from the marketing domain.
- **Redirect outage breaks printed codes:** high-availability design, caching, monitoring; keep redirect module splittable.
- **Template quality/RTL regressions:** per-template QA gate across Light/Dark and RTL/LTR; visual regression tests.
- **Scope creep:** strict MVP boundary; deferred items tracked in the release plan.
- **Web NFC limits (Android Chrome only):** clear iOS fallback instructions.
- **Payment fragmentation:** unified entitlement layer with idempotent webhooks and audit trails.
- **Manual activation fraud/errors:** admin-only, fully audited, reference required.

---

## 11. Open Items to Confirm Before Build

1. Final product name, domain, and redirect-domain strategy.
2. Exact plan prices, limits (cards, QR codes, languages, storage), and trial rules.
3. Final template list and design direction for the ~8 layout families.
4. Image/upload limits per plan and allowed file types.
5. Safe Browsing (or alternative) provider and quota.
6. Hosting provider/region and budget; email provider choice.
7. Legal texts (ToS, AUP, Privacy) and abuse contact process, including response times.
8. Exact dynamic-QR behavior when a workspace is suspended vs. plan lapsed.
