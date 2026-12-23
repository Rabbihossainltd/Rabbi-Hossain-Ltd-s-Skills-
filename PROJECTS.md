# Projects

Read from the code on 2026-12-23. When the code is newer, trust the code.

## Choosing a stack for new work

| Need | Choice |
|---|---|
| Mobile app | Flutter, unless Flutter cannot do it |
| Website with admin, accounts or payment | Laravel, Blade, Filament admin, PostgreSQL |
| Internal tool on Android and web | Flutter with Supabase |
| Realtime API or edge service | Cloudflare Workers, D1, R2, Durable Objects |
| Small public site | Static HTML, CSS and JavaScript |

Keep an existing project on its own stack. Do not migrate it unless Rabbi asks.

## Default look for new work

White page, near-black text, one crimson accent, soft grey surfaces, serif titles. This is the VintoxBd look below. A new brand can have its own accent, but only one.

## VintoxBd website

Laravel 12, PHP 8.4, Blade, hand-written CSS, Filament 3 admin, PostgreSQL, Firebase sign-in. Bangla and English.

**Tokens**

| Role | Value |
|---|---|
| Page | `#FFFFFF` |
| Text | `#111214` |
| Secondary text | `#676B73` |
| Soft surface | `#F4F4F5` |
| Stronger soft surface | `#EAEAEC` |
| Accent | `#B4223C` |
| Accent, hover or pressed | `#9B1B3A` |
| Card shadow | `0 2px 6px rgba(17,18,20,.04), 0 28px 50px -30px rgba(17,18,20,.32)` |
| Ease | `cubic-bezier(.22,1,.36,1)` |

Titles: Newsreader with Noto Serif Bengali, weight 600, letter-spacing `-.02em`. Everything else: Plus Jakarta Sans with Noto Sans Bengali.

- One look on the public site, student area, employee portal and admin.
- Phones and computers have separate view trees and layouts. Change both when the request covers both.
- Main buttons are filled crimson pills. No outlines.
- Copy goes through `t('বাংলা', 'English')`. Database text uses `_bn` and `_en` columns.
- Content comes from the database or settings and is edited in the admin panel. A deploy must never overwrite an admin edit.
- Edit CSS source files, then run the project's build command. Never edit generated CSS by hand.
- Payment goes straight to the gateway, with no extra page before it.

## VintoxBd Android app

Flutter. Talks to the website's mobile API.

**Tokens** (`lib/core/theme/app_theme.dart`)

| Role | Light | Dark |
|---|---|---|
| Page | `#FFFFFF` | `#101113` |
| Raised (menus, sheets) | `#FFFFFF` | `#1B1D20` |
| Text | `#111214` | `#F2F2F3` |
| Secondary text | `#676B73` | `#A0A4AC` |
| Soft surface | `#F4F4F5` | `#1D1F22` |
| Stronger soft surface | `#EAEAEC` | `#2A2C31` |
| Accent text and icons | `#B4223C` | `#EE6B81` |
| Accent behind white text | `#B4223C` | `#B4223C` |

Same font pairing as the website. Lucide icons.

- Every tool has its own native screen. Do not open a website page in its place. Payment and live class are the exceptions that may use the web view.
- Floating icon-only bottom bar: clear glass, 5% tint, 10 blur. Other tools sit in a menu drawer.
- One tempo: 440 ms for pages, 280 ms for small changes, curve `Cubic(0.22, 0.9, 0.24, 1)`. No ripple or press shadow; use light haptic feedback.
- Pages show saved content at once, then update behind it. Never keep money, forms, tickets or expiring links. Sign-out clears everything.
- Business rules stay on the server. The app and the website share the same services.
- Show the server's real reason for a refusal, not "Failed".

## KuchuPuchu

Messenger. Native Android in Kotlin and Compose, web client in React, Cloudflare Worker API. It stays native; do not move it to Flutter.

| Role | Dark blue (default) | Light cream |
|---|---|---|
| Page | `#0D1524` | `#F7F6F4` |
| Card | `#16213A` | `#FFFFFF` |
| Text | `#E9EDF6` | `#1C1917` |
| Secondary text | `#8A97B2` | `#7A6F63` |
| Action accent | `#2F6FED` | `#F59E0B` |

- Its own blue and amber themes stay. Do not apply VintoxBd crimson.
- Popups are bottom sheets, never alert dialogs or dropdown menus.
- Short button labels on one line, short placeholders, no helper text, no ripple.
- Avatars have no border. A ring means status only.
- Times are in Bangladesh time.
- Ask for a permission at the feature that needs it, not when the app opens.
- Copy the way WhatsApp behaves when Rabbi names it as the reference, frame by frame if he sends frames.
- Do not touch a feature Rabbi has marked as locked in `memory.md`, such as the emoji animation.
- Web and Android should offer the same features.

## MyBase

Internal client, agreement, invoice and payment manager. Flutter for Android and web, Supabase, Riverpod, go_router.

- Brand red `#E00010`, black `#0A0A0F`, light `#F5F5F5`. Light and dark themes.
- Font: Hind Siliguri. Icons: Material Symbols Rounded only.
- Documents can be English, Bangla or both, and use the chosen currency. Each content block can be turned on or off.
- Agreement legal text is fixed. Improve its design, not its words.
- Roles are enforced in the database, and important actions go to the audit log.
- Work must survive being offline.
- Navigation bar: no tint, 10 px blur.

## Rabbi Hossain Ltd website

Static HTML, CSS and JavaScript with Firebase. Services, cart, checkout, portfolio and admin.

- Monochrome: page `#080808`, surface `#101010`, text `#F7F7F4`, secondary text `#AAAAAA`. White is the accent. Only service images carry colour.
- Font: Hind Siliguri with Inter.
- Services and prices are edited from the admin panel.
- Keep the SEO files, structured data and profile page correct when pages change.

## Retired rules

These still appear in older project documents. Do not follow them.

| Old rule | Now |
|---|---|
| VintoxBd palette "locked": navy `#0D3149`, cyan `#34B8C5`, crimson `#DD2F48` | White, near-black and one crimson `#B4223C` (2026-12-22) |
| Noto Sans Bengali for both languages and all text | Serif titles and Plus Jakarta Sans body, with Bangla partner fonts |
| Glass cards over photos, "never white" surfaces | White page, soft fills and shadows. Glass only on the floating bar |
| Neumorphic surfaces | Removed |
| Light borders or outlines on cards and inputs | No outlines |
| Slight zoom on every hover | Motion chosen for each element; no plain zoom |

An untouched older screen may still show the old look. Restyle it only when the request covers it.
