# Tasks — Treebex Platform

**Sources:** `docs/PRD.md` · supplied Treebex brand guide · milestone plan  
**Status:** Execution breakdown · **Updated:** 2026-12-01

> This is the task-level breakdown of the milestones. Estimates and assignees are intentionally omitted. Every task marked **UI** is gated by the brand contract in §1.

## 1. Brand contract — non-negotiable for all UI work

The supplied Treebex brand guide is the source of truth. If a screen, component, or template conflicts with it, the guide wins.

### 1.1 Palette

| Token | Value | Use | Guardrail |
| --- | --- | --- | --- |
| `--tb-ink` | `#0B0F1A` | Primary text on light, dark surfaces, logo ink | Body text on dark uses `--tb-paper` |
| `--tb-blue` | `#3B82F6` | Accent, focus ring, active nav, charts, large highlights | Never normal-size text on light; never white text at small sizes |
| `--tb-action` | `#2563EB` derived | Primary buttons and links on light | Only a shade of the brand blue; no new hue |
| `--tb-action-hover` | `#1D4ED8` derived | Hover and pressed states | Same hue family only |
| `--tb-mist` | `#E5E7EB` | Borders, dividers, muted surfaces | Never body text |
| `--tb-paper` | `#F4F7FE` | App background and light surfaces | Matches the guide background |
| `--tb-white` | `#FFFFFF` | Cards, dialogs, inputs | Must keep AA contrast with text |
| `--tb-muted` | `#4B5563` derived | Secondary text on light | Check AA on `--tb-paper` |
| `--tb-ink-raised` | `#121826` derived | Cards, popovers, elevated dark surfaces | Not a new brand color |
| `--tb-dark-line` | `#2A3140` derived | Borders and dividers on dark | Not a new brand color |

- **Blue rules:** `#3B82F6` is an accent, not a text color. On light, primary actions use `#2563EB` with white text. On dark, primary actions use `#3B82F6` with `--tb-ink` text. This is required for WCAG AA.
- **Semantic colors** (success, warning, danger) are functional only. They never decorate a screen, never replace the brand blue, and must be documented with accessible shades.
- No decorative purple, teal, green, orange, or alternate blue may enter the product UI. Semantic status colors are functional only. No neon, glow, or gradient chrome.
- Every color must be consumed through a token. Hardcoded hex values in components fail review.

### 1.2 Typography

- **Sora** is the brand typeface for all Latin UI: headings, body, buttons, labels, tables, and numbers. Weights 400, 500, 600, 700.
- Replace the scaffold's Geist and Arial usage. No Inter, Roboto, Geist, or system-default sans in product UI.
- Arabic requires a companion family because Sora has no Arabic coverage. Choose and document one in M0-04; provisional choice is IBM Plex Sans Arabic. No silent system fallback.
- Type scale: 12, 14, 16, 18, 20, 24, 30, 36, 48, 64. Display line-height 1.15–1.25; body 1.5–1.65.
- Use tabular numerals for prices, analytics, counts, and timers.
- Sentence case for UI labels. The tagline “Share. Connect. Grow.” is brand copy, not a button label or repetitive heading.

### 1.3 Logo usage

- Use the supplied Treebex lockup exactly. Do not redraw, recreate, trace, or approximate the mark.
- Preserve the guide's clear space and minimum size. Export SVG, PNG, favicon, and PWA icons from the approved source.
- Approved variants only: full-color on light, inverse on dark, mono ink. Do not recolor, add gradients, shadows, outlines, or rotation.
- Keep the wordmark casing “Treebex”. Product descriptor: “Digital Cards & QR Codes Platform”.
- Never place the logo on a busy photo or a low-contrast surface without the approved backing treatment.
- The logo is not a decorative pattern. Do not tile, crop, or animate it.

### 1.4 Visual language

- **Geometric, grid-based, high-contrast, clean.** Derive spacing, radii, and alignment from the logo construction grid rather than inventing a parallel system.
- Use an 8-point spacing scale. Generous whitespace. One primary action per view.
- Platform chrome is flat and bordered with `--tb-mist`; shadows only for overlays and popovers. Glass, neon, bevels, and heavy blur are not platform chrome.
- Radius scale must be tokenized. Do not mix arbitrary values across screens.
- Brand-blue gradients are allowed only in marketing hero artwork, OG images, and empty-state illustrations, never behind body text or form controls.
- Icons use the shadcn/Lucide set at one consistent stroke width. Do not mix icon families. Mirror directional icons in RTL.
- Illustration is geometric and abstract, derived from the mark and grid. No generic stock photography in product surfaces.
- Motion is subtle and functional: 150–250 ms, ease-out, and respects `prefers-reduced-motion`.

### 1.5 Accessibility

- WCAG AA minimum across app, public cards, emails, and admin.
- Visible 2 px focus ring in `--tb-blue` with offset; on blue surfaces use white.
- Minimum 44×44 px touch targets.
- Status is never conveyed by color alone; pair with icon and text.
- Check contrast in both light and dark before merging any UI task.

### 1.6 Where brand rules apply

- **Always brand:** auth, dashboard, editor chrome, QR studio, billing, analytics, admin, status pages, emails, legal pages, OG images, PWA icons.
- **Template exception:** public card templates may use their own palettes and fonts because customization is a product requirement. The surrounding product chrome, Treebex badge, share/QR modal, and status pages remain brand-controlled.
- Every template family must ship a default preset using the Treebex palette and Sora.
- Free-tier branding, upgrade prompts, and plan-locked states use brand tokens, not template colors.

### 1.7 Definition of done for every UI task

- Tokens only; no off-brand hex, font, icon set, radius, or shadow.
- Sora applied; Arabic companion applied correctly.
- Verified in light and dark, `en`/`fr`/`ar`, LTR and RTL.
- Keyboard, focus, screen-reader labels, and touch targets verified.
- Responsive at 360, 768, 1024, and 1440 px.
- Screenshots attached for light, dark, and Arabic RTL.
- Design review against the supplied guide signed off.

---

## 2. Execution rules

- IDs are stable. Reference them in PRs and issues.
- `Depends` lists only cross-task blockers; within a milestone, rows run top-down unless stated otherwise.
- `UI` tasks include the full §1.7 gate. `QA` tasks verify it.
- A task is done only when its “Done when” statement is demonstrably true.
- No UI task may introduce a new color, typeface, icon family, or visual motif without written brand approval.
- Backend tasks expose typed contracts; UI must not read the database directly.

## 3. Milestone map

| Milestone | Focus | Gate |
| --- | --- | --- |
| M0 | Delivery foundation | Branded app shell boots with infra and CI |
| M1 | Identity and workspaces | Auth, terms, personal/team workspaces, roles enforced |
| M2 | Card core and lifecycle | Create, rename, publish, archive, delete, restore, purge |
| M3 | Block engine and editor | Build and publish a complete card from all MVP blocks |
| M4 | Templates and customization | 25–30 distinct looks pass QA and switch safely |
| M5 | Public experience and SEO | Fast, accessible, localized, shareable public cards |
| M6 | QR and NFC | Durable codes, exports, rotation, and NFC write |
| M7 | Billing and entitlements | All payment channels converge; lapse never breaks codes |
| M8 | Analytics and privacy | Accurate, plan-gated, cookie-less measurement |
| M9 | Trust, safety, and admin | Report, moderate, suspend, audit |
| M10 | Hardening and launch | NFRs verified, operations ready, launch signed off |
| M11 | V1.1 | Print, leads, AI translation, 2FA, block analytics |
| M12 | Later | Brand Kits, domains, wallet, pixels, ecosystem |

---

## 4. M0 — Delivery Foundation

**Goal:** a deployable modular monolith and worker with the design system, infra, tests, and CI every later milestone depends on.  
**Gate:** `npm run dev` boots the branded shell with Postgres, Redis, and object storage; CI is green; staging is live.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M0-01 | Establish modular app and worker layout | Infra | — | `src/app`, `src/modules`, `src/worker`, `src/lib` boundaries documented; app and worker build independently |
| M0-02 | Intake brand assets and build the token pipeline | UI | — | Approved SVG/PNG/favicon/PWA assets live under `public/brand`; the guide is archived under `docs/brand`; clear space and variants are documented; no default Next.js branding remains |
| M0-03 | Initialize shadcn/ui with the Treebex theme | UI | M0-02 | Button, Input, Card, Dialog, Sheet, Tabs, Table, Form, Chart are themed through tokens; gallery page passes light/dark/RTL review |
| M0-04 | Replace scaffold typography with Sora | UI | M0-02 | Sora loads via `next/font`; Geist/Arial removed; Arabic companion chosen, documented, and rendered without fallback gaps |
| M0-05 | Local infrastructure and env validation | Infra | — | One command starts Postgres, Redis, and MinIO; `.env.example` exists; invalid env fails fast with a readable error |
| M0-06 | Prisma baseline, migrations, and seed | BE | M0-05 | Schema, initial migration, seed script, and database scripts run from a clean checkout |
| M0-07 | App shell, locale routing, theme, and direction | UI | M0-03, M0-04 | `/en`, `/fr`, `/ar` render with correct `dir`; theme toggle works without flash; shell uses brand tokens |
| M0-08 | Email and storage adapters | BE | M0-05 | Resend/SMTP abstraction sends a test email; S3 presigned upload works against MinIO; both covered by tests |
| M0-09 | Worker and job conventions | Infra | M0-05 | BullMQ connects; job registry, retries, backoff, dead-letter handling, and one smoke job are documented and tested |
| M0-10 | CI quality gates | Infra | M0-01 | PRs run lint, typecheck, unit/integration tests, and production build as required checks |
| M0-11 | Test harness baseline | QA | M0-01 | Vitest, Playwright, and visual-regression setup each have one passing smoke test; CI runs them |
| M0-12 | Observability and security baseline | Infra | M0-05 | Error tracking, structured logs, health checks, security headers, rate-limit primitive, and secrets policy are active in staging |
| M0-13 | Staging deployment and runbook | Infra | M0-10, M0-12 | Staging deploys from the main branch; migrations run; health checks and rollback are documented |

---

## 5. M1 — Identity, Workspaces, and Access Control

**Goal:** users can sign up, accept terms, enter a personal workspace, and collaborate under enforced roles.  
**Gate:** signup → personal workspace → invite → role-scoped action works; every role boundary has a negative test.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M1-01 | Better Auth email/password core | BE | M0-06 | Signup, verification, reset, secure cookies, and password policy work end-to-end |
| M1-02 | Google OAuth and magic link/OTP | BE | M1-01 | Google sign-in and magic link work; no SMS OTP; endpoints are rate-limited |
| M1-03 | Terms and Acceptable Use acceptance | Full | M1-01 | Version and timestamp are recorded; the app blocks access until acceptance |
| M1-04 | Personal workspace bootstrap | BE | M1-01 | Every verified user gets exactly one personal workspace and Owner membership, idempotently |
| M1-05 | Team workspaces and invitations | Full | M1-04 | Create, invite, accept, remove, and leave work with email delivery and duplicate protection |
| M1-06 | Permission matrix and policy layer | BE | M1-04 | Owner/Admin/Editor/Viewer enforced server-side for billing, deletion, members, settings, cards, and QR; full matrix tested |
| M1-07 | Sessions and account lifecycle | Full | M1-01 | Sessions can be listed and revoked; export and deletion requests complete with confirmation emails |
| M1-08 | Entitlement interface seam | BE | M1-04 | `getEntitlements(workspace)` exists with a stub plan; no feature reads subscription state directly |
| M1-09 | Auth screens and flows | UI | M1-01, M1-02, M1-03, M0-07 | Sign-in, signup, verify, reset, magic link, and terms screens pass §1.7 with loading, error, and success states |
| M1-10 | Workspace switcher, members, and settings | UI | M1-05, M1-06 | Switcher, member table, invite dialog, role editor, and settings pass §1.7 and mobile/RTL review |
| M1-11 | Transactional email templates | UI | M1-01, M0-08 | Verification, reset, invite, and deletion emails use brand header/footer, Sora with safe fallback, and EN/FR/AR copy |
| M1-12 | Auth and workspace E2E | QA | M1-01 to M1-11 | Signup, invite, role action, revoke, export, and deletion pass; unauthorized actions fail |

---

## 6. M2 — Card Core and Lifecycle

**Goal:** cards are durable, workspace-owned records with a complete lifecycle and stable public identity.  
**Gate:** create, rename, duplicate, publish, archive, soft-delete, restore, and purge all work with correct authorization.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M2-01 | Card schema and relations | BE | M0-06, M1-04 | Card, ReservedSlug, Asset, and audit-base models exist with indexes and workspace ownership |
| M2-02 | Versioned card JSON schema | BE | M2-01 | Zod schema covers template, variant, tokens, locales, and blocks; versioned fixtures prove additive block fields need no migration |
| M2-03 | Card CRUD and duplication | BE | M2-01, M1-06 | Create, read, update, duplicate, and list work through authorized server actions; duplicate deep-clones content |
| M2-04 | Lifecycle state machine | BE | M2-03 | Draft, published, archived, soft-deleted, restored, and purged transitions are enforced; invalid transitions are rejected |
| M2-05 | Slugs, reserved words, and rename redirects | BE | M2-03 | Normalized unique slugs; reserved list blocked; rename leaves a working 301/307 redirect; tests cover collisions |
| M2-06 | Vanity handle groundwork | BE | M2-05, M1-08 | Handle field, validation, and reservation exist behind an entitlement check; no public route is enabled yet |
| M2-07 | Asset uploads and processing | BE | M0-08, M2-01 | Presigned upload, type/size limits, image dimensions, scan hook, orphan cleanup, and alt-text storage work |
| M2-08 | Soft delete and 30-day purge | BE | M2-04, M2-07 | Restore works within 30 days; scheduled purge removes rows and assets; both are audited |
| M2-09 | Autosave and concurrency primitives | BE | M2-02 | Versioned writes reject stale saves; conflict response is typed; no lost-update path remains |
| M2-10 | Dashboard shell and card list | UI | M2-03, M0-07 | Brand dashboard with empty state, create CTA, status badges, filters, and responsive/RTL layout passes §1.7 |
| M2-11 | Card settings and lifecycle UI | UI | M2-04, M2-05, M2-06 | Name, slug, locale, status, duplicate, archive, delete, and restore flows have validation and confirmations |
| M2-12 | Asset uploader UI | UI | M2-07 | Drag/drop, preview, crop, progress, errors, alt text, and limit messaging pass §1.7 |
| M2-13 | Card domain test suite | QA | M2-01 to M2-09 | Lifecycle, slug, JSON versioning, purge, upload, and authorization paths are covered by integration tests |

---

## 7. M3 — Block Engine and Editor

**Goal:** a user can compose a complete MVP card from blocks, edit it in a live preview, and publish it.  
**Gate:** every MVP block type can be added, edited, reordered, hidden, localized, previewed, and published.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M3-01 | Block registry and schemas | BE | M2-02 | All MVP block types are a discriminated union with per-type validation and versioning |
| M3-02 | Shared renderer and theme provider | Full | M3-01 | One renderer serves editor preview and public card; no duplicated block markup |
| M3-03 | Core block renderers | UI | M3-02 | Profile, link, socials, contact/vCard, text, and divider/spacer render accessibly in both themes |
| M3-04 | Business block renderers | UI | M3-02 | Hours with open/closed status, location, gallery, products, menu, and CTA render with locale-aware formatting |
| M3-05 | Editor state and persistence | Full | M3-01, M2-09 | Add, edit, remove, reorder, and hide persist through autosave; conflicts are recoverable |
| M3-06 | Block library and add flow | UI | M3-01, M3-05 | Categorized core/business picker with search and previews passes §1.7 |
| M3-07 | Block property panels | UI | M3-05 | Per-type forms validate URLs, hours, prices, menu sections, and media; errors are inline and accessible |
| M3-08 | Reorder and visibility interactions | UI | M3-05 | Drag-and-drop works with mouse, touch, and keyboard; RTL direction is correct; screen-reader announcements exist |
| M3-09 | Per-locale content editing | UI | M3-01, M0-04 | Locale tabs, fallback indicators, untranslated flags, and copy-from-default pass §1.7 |
| M3-10 | Live phone-frame preview | UI | M3-02 | Device sizes, light/dark, LTR/RTL, and scroll sync update without layout jank; passes §1.7 |
| M3-11 | Onboarding persona wizard | UI | M3-05, M3-06 | Persona selection creates an editable starter card for professional, creator, and café/business |
| M3-12 | Publish flow and revalidation | Full | M3-05, M2-04 | Publish validates content, revalidates the public path, handles failure, and reports status |
| M3-13 | Editor QA and render parity | QA | M3-02 to M3-12 | Visual tests prove preview/public parity; keyboard and mobile/RTL editor tests pass |

---

## 8. M4 — Template Library and Customization

**Goal:** templates become the differentiator: eight distinct families, deep tokens, and safe switching.  
**Gate:** 25–30 looks pass the full template QA gate; switching preserves content.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M4-01 | Template model and registry | BE | M3-02 | Family, preset, tokens, fonts, access tier, and locale support are modeled; registry is typed |
| M4-02 | Token resolver and safe defaults | BE | M4-01 | Overrides are sanitized; incompatible tokens fall back safely; forced vs visitor theme works |
| M4-03 | Layout families 1–2 | UI | M4-02 | Two families have unique layout, header, and surface structure; pass mobile, light/dark, RTL/LTR |
| M4-04 | Layout families 3–4 | UI | M4-02 | Two families have unique layout, header, and surface structure; pass mobile, light/dark, RTL/LTR |
| M4-05 | Layout families 5–6 | UI | M4-02 | Two families have unique layout, header, and surface structure; pass mobile, light/dark, RTL/LTR |
| M4-06 | Layout families 7–8 | UI | M4-02 | Two families have unique layout, header, and surface structure; pass mobile, light/dark, RTL/LTR |
| M4-07 | Presets for every family | UI | M4-03 to M4-06 | 3–4 presets per family, visually distinct, with an accessible default Treebex preset |
| M4-08 | Template gallery and preview | UI | M4-07, M1-08 | Use-case/style filters, live thumbnails, Free/Pro locks, and preview pass §1.7 |
| M4-09 | Customization panel | UI | M4-02 | Palette, font, background, surface, button, header, avatar, and list/grid controls update preview and pass §1.7 |
| M4-10 | Premium preview and upgrade gate | UI | M4-08, M1-08 | Own content previews in premium templates; publish stays locked until entitled; no dark patterns |
| M4-11 | Template switching and carry-over | Full | M4-02, M4-07 | Content survives switching; compatible overrides map; incompatible ones fall back without breakage |
| M4-12 | Latin/Arabic font pairing and RTL QA | UI | M4-03 to M4-07, M0-04 | Every template has both pairings; no overflow, clipping, or unmirrored icons in Arabic |
| M4-13 | Template visual QA gate | QA | M4-03 to M4-12 | All 25–30 looks pass mobile, light, dark, EN/FR, and AR RTL; CI snapshots are required |

---

## 9. M5 — Public Experience, SEO, and Localization

**Goal:** visitors get a fast, accessible, multilingual public card with correct sharing, indexing, and status behavior.  
**Gate:** published cards meet performance and accessibility targets and revalidate without a redeploy.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M5-01 | Public card route and data loader | Full | M2-04, M3-02 | `/c/{slug}` renders published cards with SSR/ISR, cache tags, and correct unpublished/deleted handling |
| M5-02 | Language resolution and switcher | Full | M5-01, M0-07 | Path/query override, browser preference, card default, visible switcher, and language-neutral QR URL work |
| M5-03 | SEO metadata and indexing | BE | M5-01 | Title, description, canonical, `hreflang`, and plan-aware index/noindex are correct in rendered HTML |
| M5-04 | Dynamic OG and Twitter images | UI | M5-01, M0-02 | Branded OG images render name, logo/avatar, and template colors with a safe fallback and cache |
| M5-05 | Public card visual system | UI | M3-02, M4-07 | Template rendering, Treebex badge, footer, share affordance, light/dark, and RTL pass §1.7 |
| M5-06 | Localized status pages | UI | M5-01, M0-07 | Unpublished, suspended, and deleted cards show neutral branded pages, never raw 404s |
| M5-07 | vCard and visitor actions | BE | M5-01 | vCard download, tel, mailto, and map links work with correct encoding and escaping |
| M5-08 | Share and in-card QR modal | UI | M5-01, M6-08 | Copy link, Web Share, QR preview, and download pass §1.7 |
| M5-09 | PWA manifest and icons | UI | M0-02, M5-01 | Manifest, icons, theme colors, install prompt, and offline shell use brand assets |
| M5-10 | Revalidation on publish/update | BE | M5-01, M3-12 | Publish, update, and suspend invalidate the card and OG cache within one second |
| M5-11 | Performance and image budget | Full | M5-01, M5-04 | Public card is under 2 s on mid-range 4G; LCP, CLS, and image budgets are enforced |
| M5-12 | Accessibility and in-app browser matrix | QA | M5-05 to M5-11 | WCAG AA, keyboard, screen reader, Instagram, WhatsApp, iOS 15, and Android 8 checks pass |

---

## 10. M6 — QR and NFC

**Goal:** every card can be reached through a durable dynamic code that survives target changes, reprints, and plan lapses.  
**Gate:** printed codes survive target changes and rotation; exports scan correctly; redirect latency meets budget.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M6-01 | QR model and code generation | BE | M2-01 | QRCode entity, unique short codes, ownership, status, style, and timestamps exist |
| M6-02 | `/q/{code}` redirect | BE | M6-01, M0-05 | Redis-first lookup, safe database fallback, no open redirect, and sub-100 ms p95 under expected load |
| M6-03 | Target type handlers | BE | M6-01 | Card URL, standalone URL, vCard, Wi-Fi, plain text, WhatsApp, and email targets validate and resolve |
| M6-04 | Asynchronous scan logging | BE | M6-02, M0-09 | Scans are queued without blocking the redirect; source and coarse metadata are recorded |
| M6-05 | Rotation, deactivation, and audit | BE | M6-01, M2-01 | Deactivate, rotate, and reassign take effect immediately; old codes stop; every change is audited |
| M6-06 | Destination safety hook | BE | M6-01 | URL checks run on save and change; unsafe targets are blocked or flagged; owner notification is queued |
| M6-07 | Styling and scannability validation | BE | M6-01 | Contrast, dot/eye style, center logo, and CTA frame are validated; default is Ink on white; unscannable output is rejected |
| M6-08 | PNG, SVG, and static exports | BE | M6-07 | Exports decode correctly; resolution and size options work; static QR bypasses the redirect |
| M6-09 | QR studio | UI | M6-01, M6-07, M6-08 | Create, edit, style, preview, and export pass §1.7 with mobile/RTL support |
| M6-10 | NFC write and iOS fallback | UI | M6-02 | Android Chrome Web NFC write works with lock warning; iOS guide and copy-URL states are clear and branded |
| M6-11 | Partner pre-assignment and handoff hooks | BE | M6-01 | Codes can be pre-assigned; handoff webhook and docs exist for print partners |
| M6-12 | Redirect load and failover tests | QA | M6-02, M6-04 | p95, error rate, cache hit ratio, fallback, and scan logging under load are verified |

---

## 11. M7 — Monetization and Entitlements

**Goal:** all payment channels converge on one entitlement state; plan changes degrade gracefully without breaking cards or codes.  
**Gate:** Stripe, Chargily, and manual activation produce the same entitlements; lapse keeps cards and codes live.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M7-01 | Plan catalog and limits | BE | M1-08 | Free/Pro/Business limits, trial rules, and pricing periods are versioned configuration |
| M7-02 | Entitlement service | BE | M7-01 | One workspace entitlement state derives from subscription, trial, and manual activation; reads are cached and typed |
| M7-03 | Server-side gating | BE | M7-02 | Cards, QR volume, templates, languages, analytics, branding, and vanity handles enforce limits server-side |
| M7-04 | Stripe checkout and portal | BE | M7-02 | Checkout, customer creation, subscription, and customer portal work in test mode |
| M7-05 | Stripe webhook processing | BE | M7-04 | Signature verification, idempotency, out-of-order handling, retries, and audit are proven |
| M7-06 | Chargily Pay CIB and Edahabia | BE | M7-02 | Checkout, return flow, and webhook verification work in test mode |
| M7-07 | Chargily webhook processing | BE | M7-06 | Idempotency, amount/currency checks, retries, and audit are proven |
| M7-08 | Manual activation and extension | Full | M7-02, M1-06 | Admin-only activation requires method, reference, and duration; audit is immutable; extension works |
| M7-09 | Trial lifecycle | BE | M7-02 | 14-day Pro trial is once per workspace, expires correctly, and notifies the owner |
| M7-10 | Graceful downgrade engine | BE | M7-03, M7-05, M7-07, M7-08 | Lapse keeps cards and codes live; premium locks; badge returns; excess resources become read-only; restore path notifies |
| M7-11 | Unified payment records | BE | M7-05, M7-07, M7-08 | Stripe, Chargily, and manual payments share one queryable record with channel and reference |
| M7-12 | Pricing page | UI | M7-01 | Free/Pro/Business, monthly/yearly, trial, and FAQ pass §1.7 and are fully localized |
| M7-13 | Checkout and return states | UI | M7-04, M7-06 | Success, cancel, pending, failure, and redirect states are branded and recoverable |
| M7-14 | Billing settings | UI | M7-04, M7-11 | Plan, renewal, payment method, invoices, cancel, and restore pass §1.7 |
| M7-15 | Entitlement and upgrade UI | UI | M7-03, M4-10 | Locked states, upgrade prompts, premium preview, and restore messaging are clear and non-deceptive |
| M7-16 | Billing E2E and replay tests | QA | M7-01 to M7-15 | Webhook replay, downgrade, gating, manual audit, and restore paths pass |

---

## 12. M8 — Analytics and Privacy

**Goal:** owners get trustworthy, plan-gated measurement without third-party cookies or raw IP storage.  
**Gate:** analytics reconcile with events, respect plan retention, and do not regress redirect latency.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M8-01 | Privacy-safe event model | BE | M6-04 | Event schema uses rotating-salt hashing, no raw IP, country-only location, and no tracking cookies |
| M8-02 | Scan event pipeline | BE | M8-01, M6-04 | `/q` emits queued scan events; dedupe and bot filtering apply before storage |
| M8-03 | View and block-click beacon | BE | M8-01, M5-01 | Lightweight endpoint records views and block clicks without PII or blocking render |
| M8-04 | Bot and crawler filtering | BE | M8-02 | Known bots, preview crawlers, and datacenter traffic are filtered with tests |
| M8-05 | Aggregation and retention | BE | M8-02, M8-03 | Daily rollups exist; raw events purge at 90 days; plan retention is enforced |
| M8-06 | Analytics query API | BE | M8-05, M7-03 | Totals, series, top blocks, devices, countries, referrers, and CSV scopes respect plan gating |
| M8-07 | Analytics dashboard shell | UI | M8-06 | Branded charts, date range, empty/loading/error states, mobile/RTL pass §1.7 |
| M8-08 | Plan-specific analytics views | UI | M8-07 | Free shows totals; Pro shows 90-day detail; Business shows 12-month and workspace views |
| M8-09 | CSV export | BE | M8-06 | Streaming export honors filters, plan limits, and audit |
| M8-10 | Privacy notice and data lifecycle | Full | M8-01, M1-07 | Privacy link, export includes analytics, and deletion purges analytics data |
| M8-11 | Accuracy and latency tests | QA | M8-01 to M8-10 | Aggregates reconcile with raw events; redirect latency is unchanged; retention is verified |

---

## 13. M9 — Trust, Safety, and Platform Admin

**Goal:** abuse can be reported, investigated, and actioned quickly, with every sensitive action audited.  
**Gate:** report → review → takedown works; suspensions render neutral pages; audit is immutable.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M9-01 | URL safety provider adapter | BE | M3-01, M6-01 | Provider interface checks save/change, handles timeouts, and applies a documented fail-closed policy |
| M9-02 | Periodic destination re-checks | BE | M9-01, M0-09 | Scheduled re-checks flag or block changed targets and notify owners |
| M9-03 | Report and moderation model | BE | M2-04 | Report, status, moderation action, and queue entities exist; report endpoint is rate-limited |
| M9-04 | Warning interstitial | UI | M9-01 | Flagged or risky destinations show a localized branded warning with continue/back; normal traffic never sees it |
| M9-05 | Suspension actions and notice pages | Full | M9-03, M5-06 | Card, QR, and workspace suspension take effect immediately; neutral pages render and cache is purged |
| M9-06 | Signup abuse protection | BE | M1-01 | Turnstile, rate limits, disposable-email blocking, reserved handles, and Free limits are active |
| M9-07 | Admin authorization model | BE | M1-06 | Platform admin is a separate least-privilege role; every admin route and action is checked server-side |
| M9-08 | Admin console shell | UI | M9-07 | Branded admin layout, navigation, global search, and responsive/RTL layout pass §1.7 |
| M9-09 | Moderation queue UI | UI | M9-03, M9-08 | Filters, report detail, evidence, actions, and notes pass §1.7 |
| M9-10 | User and workspace administration UI | UI | M9-05, M9-07 | Search, detail, suspension, and manual plan activation pass §1.7 |
| M9-11 | Immutable audit log viewer | UI | M9-05, M9-07 | Audit is append-only, filterable, exportable, and visible for QR and admin actions |
| M9-12 | Policy and legal pages | UI | M0-07 | Terms, AUP, Privacy, and abuse contact are localized, linked in the footer, and pass §1.7 |
| M9-13 | Abuse contact and notifications | Full | M0-08, M9-03 | Abuse alias, auto-acknowledgement, and owner/admin notification templates work |
| M9-14 | Trust and safety E2E | QA | M9-01 to M9-13 | Report, suspend, notice, safety block, and audit flows pass end-to-end |

---

## 14. M10 — Hardening and MVP Launch

**Goal:** meet non-functional commitments and make the platform safe to operate in production.  
**Gate:** load, restore, security, accessibility, and brand audits pass; launch checklist is signed.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M10-01 | Scale-target load test | QA | M5, M6, M8 | 10k users, 50k cards, and 1M scans/month profile meets card and redirect budgets with headroom |
| M10-02 | Redirect availability and split readiness | Infra | M6-02 | Redis failover, cache behavior, database fallback, and module separation are tested |
| M10-03 | Backups and restore drill | Infra | M0-06 | Daily backups, 14–30 day retention, and a successful restore meet RPO/RTO |
| M10-04 | Observability, alerts, and runbooks | Infra | M0-12 | Dashboards and alerts cover redirects, auth, billing, webhooks, queues, and errors |
| M10-05 | Security review and remediation | QA | M1, M7, M9 | OWASP baseline, dependency scan, upload scan, secrets review, and fixes are closed or accepted |
| M10-06 | Accessibility audit | QA | M0 to M9 | WCAG AA audit across app, public cards, and admin passes with fixes verified |
| M10-07 | RTL, theme, and locale audit | QA | M0 to M9 | All screens pass light/dark and EN/FR/AR; no overflow, clipping, or unmirrored icons |
| M10-08 | Brand consistency audit | UI | M0 to M9 | Logo clear space, palette, Sora, iconography, and component styling are consistent; no off-brand UI remains |
| M10-09 | In-app browser and device matrix | QA | M5 | Instagram, WhatsApp, iOS 15, Android 8, and major desktop browsers pass |
| M10-10 | Production infrastructure and launch | Infra | M10-01 to M10-09 | Domain, TLS, backups, monitoring, legal pages, and launch checklist are complete |
| M10-11 | Support and incident runbooks | Docs | M9, M10-04 | Admin, abuse, billing, and incident playbooks are written and reviewed |
| M10-12 | Performance budget enforcement | QA | M5-11 | CI blocks regressions in LCP, CLS, JS weight, and redirect latency |

---

## 15. M11 — V1.1

**Goal:** ship the first post-MVP value package without destabilizing the core.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M11-01 | Print-ready PDF layouts | UI | M6-08 | Business-card back, table tent, sticker sheet, and A4 flyer export with bleed, safe area, and brand quality |
| M11-02 | Lead capture block and storage | Full | M3-04 | Form block, spam protection, consent capture, and lead storage work |
| M11-03 | Leads inbox and CSV export | UI | M11-02 | List, detail, status, and CSV export pass §1.7 |
| M11-04 | AI translation suggestions | Full | M3-09 | Opt-in suggestions appear in the editor with review, cost limits, and no silent overwrite |
| M11-05 | Optional 2FA | Full | M1-01 | TOTP enrollment, recovery codes, and enforcement work with tests |
| M11-06 | Block analytics and scheduling | UI | M8-06, M3-05 | Per-block views and timezone-aware schedule controls pass §1.7 |
| M11-07 | V1.1 rollout and migration | QA | M11-01 to M11-06 | Feature flags, migrations, docs, and regression suite pass |

---

## 16. M12 — Later

**Goal:** expand the platform after the MVP and V1.1 are stable. Each item starts with a discovery spike before delivery.

| ID | Task | Type | Depends | Done when |
| --- | --- | --- | --- | --- |
| M12-01 | Brand Kits | Full | M4, M7 | Workspace-level tokens and fonts apply across cards with safe fallbacks |
| M12-02 | Custom domains | Infra | M5, M10 | Domain verification, TLS, routing, and revalidation work |
| M12-03 | Apple and Google Wallet passes | Full | M6 | Pass generation, signing, and updates work |
| M12-04 | Owner tracking pixels | Full | M8 | Consent-aware GA/Meta pixel injection works with documented owner responsibility |
| M12-05 | Verified badges | Full | M9 | Verification workflow, badge display, and revocation are audited |
| M12-06 | Fulfillment partner hooks | Full | M6-11 | Print/NFC partner handoff, status sync, and code assignment work |
| M12-07 | New block types | Full | M3-01 | Video/music, contact form, countdown, and reviews ship behind the registry |
| M12-08 | Template marketplace | Full | M4, M7 | Community submission, review, distribution, and revenue share work |

---

## 17. Sequencing notes

- M0 is first. The repo currently has no database, auth, i18n, tests, or CI, and the scaffold still uses Geist/Arial.
- M3 must not wait for the full template library. One brand-default template is enough to validate the editor.
- M5 and M6 are a pair. A public card without a durable code is incomplete; a code without a public card is untestable.
- M7 reads through the M1 entitlement seam. Do not scatter plan checks across features.
- M8 depends on stable event shapes from M5 and M6. Do not build charts before scan and view events are settled.
- M9 is not a cleanup phase. Safety hooks and audit entities should be designed alongside M6 and M7, even if the admin UI lands later.

## 18. Decisions blocking tasks

| Decision | Blocks |
| --- | --- |
| Hosting region, email provider, domain strategy | M0-05, M0-08, M0-13, M6-02 |
| Arabic companion font approval | M0-04, M4-12 |
| Final template family names and art direction | M4-03 to M4-07 |
| Plan prices, limits, trial rules | M7-01, M7-12 |
| Upload limits and allowed file types | M2-07, M7-03 |
| Safe Browsing provider and quota | M9-01 |
| Legal texts and abuse response process | M9-12, M9-13, M10-10 |
| Suspended-workspace vs. lapsed-plan QR behavior | M7-10, M9-05 |
