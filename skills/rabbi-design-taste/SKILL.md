---
name: "rabbi-design-taste"
description: "Use before designing or reviewing any UI, app screen, website, poster or slide for Rabbi Hossain Ltd, VintoxBd, KuchuPuchu, SPV or other Rabbi projects, to match his visual taste."
---

# Rabbi's design taste

Built from references he collected (reading-app redesign before/after, nested-radius tip, uiux.build process series, uxbrainy "junior vs senior" auto-layout fixes). Apply on every visual task. His stated rules always win over anything here.

## Hard rules (his own words)
- Compact, modern, distinctive. Must not look "AI-generated".
- No purple. No petrol teal. Navy only sparingly.
- Controlled palette. Icons over text buttons.
- No decorative 01 / 02 / 03 numbering. No pulsing dots. No large empty space.
- Preserve brand spelling: "VintoxBd IT Institute", "Rabbi Hossain Ltd".
- Flutter for apps unless Flutter can't.
- Screenshot-based visual QA after UI work.
- Never use outlines: no borders or outline strokes around buttons, cards, inputs, pills or nav. Separate things with soft fills, shadows and spacing.
- Every design is responsive for both mobile and desktop, each with its own layout system (not one layout stretched or squeezed).
- Never static: every design has animation, chosen per content/element, and not the same animation everywhere. No plain zoom in/out, fade, blinking or slide.

## Overall direction: calm, editorial, decluttered
- Remove before adding. If two elements say the same thing, keep one.
- Merge controls: search bar inline under the title (with filter icon inside), not separate icons in a crowded top bar. Notification badge can sit on the avatar.
- One primary action icon in header (e.g. +), one FAB-free layout where possible.
- Replace loud gradient banners with quiet cards that state the fact plainly: "24 of 30 minutes today" + small secondary line, not "7 Day Streak!! Keep going!!".
- Show the most useful data, not raw percentages alone: "62% · 1 h 10 min left".
- Prefer one large featured item + horizontal peek of the next, over three equal tiny cards.

## Typography
- Pair: elegant serif for page titles and section headings (e.g. Libre Baskerville, Fraunces, Newsreader, DM Serif) with clean grotesk sans for UI/body (Inter, Geist, Manrope).
- For posters/infographics: very heavy tight grotesk headline (all caps, tight tracking), regular sans subline with one bold keyword ("Map out HOW users will navigate.").
- Small mono or spaced caps for meta labels.
- Strong size contrast; few weights.

## Colour
- Base: warm off-white / paper (#F5F3EE-ish), white cards, near-black text, warm grey secondary text.
- ONE accent, deep and muted (reference used crimson/burgundy ~#9B1B3A) for progress, active tab, key icons. Never multiple bright accents.
- Monochrome is welcome for diagrams, wireframes, system docs.
- Moodboard-style earthy secondaries allowed sparingly: beige, sage, terracotta, charcoal.
- Avoid saturated gradients and neon.

### 60-30-10 rule
Every palette is split: 60% main (backgrounds, large surfaces), 30% second (cards, sections, nav), 10% accent (primary buttons, active states, key numbers). Never let the accent spread past small touches.
Palettes from his references, pick the one that fits the project:
- **Charcoal / Sage / Tangerine:** charcoal 60% main, sage green 30% second, tangerine #FF7A3D 10% accent. Dark, warm, calm.
- **Cloud White / Cobalt / Sunshine:** cloud white 60% main, cobalt blue 30% second, sunshine yellow #FFC83D 10% accent. Light, bright, confident.
- **Paper / Near-black / Crimson:** warm off-white 60%, near-black text and dark buttons 30%, deep crimson 10% (the reading-app style).

## Shape, spacing, depth
- Nested radius rule: outer radius = inner radius + padding (inner 16 + padding 8 = outer 24). Never same radius on nested shapes.
- Spacing scale 4 / 8 / 12 / 16 / 24 / 32.
- Soft, large, low-opacity shadows or a soft surface fill for separation; never borders or outlines; no heavy drop shadows.
- Pills for filters/chips (filled dark for active, light grey fill for rest, no outline).
- Thin outline icons (Lucide-style), consistent stroke.

## Fewer boxes, group with space
- Don't put every item in its own bordered box. Too many boxes fight for attention and make the screen heavy.
- Let content and spacing make the structure: related items close (about 8-16 px), separate groups far apart (about 32-40 px). Close = related, far = separate. No borders needed between groups.
- Add a surface (soft grey fill) only to the one thing that matters most in a block, for example the stats row in a profile card. One surface, one focus.

## Layout behaviour (build like a senior, not a junior)
Components must survive real content and real screen sizes. Never hard-code a gap or width to make one mock look right.
- Space-between, not fixed gap: when a title sits at one end and an icon at the other (list rows, headers), use space-between / Spacer / `justify-content: space-between`, never a fixed gap number. Rows of different text length must line up.
- Min width on buttons: short labels (OK, Yes) get a min width so paired buttons look balanced (e.g. min 96 px). Hug content above that.
- Wrap: chip/tag rows wrap to the next line instead of overflowing or scrolling sideways.
- Float badges: notification dots and count badges are absolutely positioned on the icon's top-right corner, slightly overlapping (Stack/Positioned or `position:absolute`), not placed as a sibling in the row.
- Overlapping avatars: avatar stacks use negative spacing (about -10) with the first avatar on top, a light ring around each, and a "+N" count after.
- Truncate long text: product names and titles get max lines (usually 1, sometimes 2) with ellipsis, so cards keep one height and price stays visible.
- Test every component with the longest real text and the smallest phone width before calling it done.

## UX states every screen must handle
From the ux_snacks pattern series. Build these in by default, not as extras. Style them with the project's own accent and the calm rules above. Do not copy the references' pink highlight bars, sparkle emoji, doodle strokes or numbering.
- Loading: skeleton screens that match the real layout (grey rounded blocks for avatar, title, lines, thumbnail, button), with a soft shimmer. No full-screen spinner for lists and cards.
- Multi-step flows: a stepper at the top (done step shows a check, current step filled with the accent, next steps grey, connecting line coloured up to the current step), step title and one helper line, then Back (soft grey fill) and Continue (filled) at equal width.
- Forms: validate inline as the user types or leaves the field. Error = faint red tint fill on the field (no border), small red icon in the field, one plain line under it saying how to fix it. Valid = calm green check icon (no border); skip "Looks good!" style text unless it helps.
- Password fields: show/hide eye icon, strength bar in segments with a word (Weak / Okay / Strong), and a live checklist of rules that tick as they are met.
- Destructive actions: confirmation dialog with a centred icon in a soft circle, question title ("Delete this item?"), consequence line ("This can't be undone."), Cancel soft grey fill and the destructive button filled, equal width.
- Help text: an (i) icon next to the label opens a dark tooltip with a bold title and one or two lines. Keeps the screen clean.
- Search: autocomplete list under the field, matched part in bold, rest regular, highlighted row for keyboard selection, search icon on each row.
- Empty states: simple illustration or icon, a clear title ("No orders yet"), one helpful line, and one primary action. Never a blank screen.
- Errors and no-results: icon, plain title, what to try, a primary retry action and a quieter secondary option (for example browse popular items).
- Stat cards: big number, small trend line below (up arrow + change + "vs last month"), green or red only on the trend text.
- On VintoxBd these colours stay on text, borders and icons only, never as tinted tiles (see the VintoxBd rules).

## Button labels
A button says exactly what happens when you press it. Applies in English and in Bangla.
- Use the action verb, never generic words: Delete (not OK), Leave (not Yes), View invoice (not Click here), Create account (not Continue), Send ৳500 (not Confirm).
- Name the result, with the amount when money moves: "Pay ৳2,400" instead of "Submit".
- Drop Yes / No in dialogs. Use Cancel plus the action verb ("Leave without saving?" -> Cancel / Leave).
- One or two words. "Delete account", not "Yes, delete my account forever". The dialog title and body carry the explanation.
- Destructive action button uses the danger red; Cancel stays a quiet grey filled button, never outlined. Same width, side by side.

## Pick from his references, don't invent
His words: for the same screen he gives many references; Claude chooses the one that fits his design best and does not create its own style. Applies to all his systems (VintoxBd, KuchuPuchu, SPV, MyBase, Rabbi Hossain Ltd and new ones).
- Before building any screen or component, OPEN the actual reference images and look at them (his "skills" channel files under design-references/; for example 2026-12-13/ed6c70ff = Library before/after, 2026-12-14d/07d290ce = iconly sidebar). The text in this skill is not enough: a build from the words alone scored 3.4/10 ("nijer moto korcho"). Copy the reference's structure, spacing and proportions, then change only content, colours and fonts.
- Mobile and desktop both, every time: design a separate layout system for each (phone 360-400 px and desktop), not one layout stretched. Start from the phone, then build a real desktop layout, and check both. Default screen = white background, soft warm-grey cards, serif title, floating tab bar, like the Library "after".
- Find its type in the catalogue below and follow that pattern.
- When several references cover the same thing, pick the one that best fits his rules (calm, one accent, plain counts, no tinted tiles) and adapt colours and fonts to the project. Do not copy brand names, logos or demo text.
- Only if nothing in the catalogue matches, combine the closest entries. Never invent a new visual style.
- When reporting, name the pattern used (for example "sidebar: icon rail + command search pattern").

### Catalogue (chosen best fits)
- **Mobile screen header:** large serif title left, one + action and avatar (badge on avatar) right; search field under the title with filter icon inside. (Library "after")
- **Featured / continue card:** cover image left, serif title, author, thin accent progress bar, meta line "62% · 1 h 10 min left"; next card peeks from the right.
- **Goal / progress row:** progress ring with number inside, "24 of 30 minutes today" + one grey line, chevron right.
- **Bottom navigation:** compact floating glass bar, icons only, active icon in a clear glass bubble with corner reflection (see Components).
- **Web / admin sidebar:** slim icon rail on the far left plus a main nav panel. Top: app or workspace switcher (logo or avatar, name, one meta line like "23 members", chevron). Then a search / command field with a "/" shortcut hint. Rows: outline icon + label, right side shows a plain grey count, a + or a chevron. Section label in small grey caps with … and + on the right. Collapsible group opens indented sub-items without icons. Active row = soft grey rounded fill, dark text. Counts stay plain grey numbers, never coloured tiles; "New" tag only as small neutral text if needed.
- **Profile / account dropdown:** header with avatar, name and one meta line (plan, role or email); divider; icon + label rows with soft grey hover/active; plan row ("Basic plan · 12,000 views") with a quiet Upgrade button; theme switch as a 3-part segmented control (Dark / Light / System); divider; Log out last, in red text and icon.
- **Dialogs:** title as a question, one consequence line, Cancel (grey) + specific action verb (red when destructive), equal width.
- **Forms, loading, empty, error, search, tooltips, stat cards:** follow "UX states every screen must handle".
- **Lists with long text, badges, avatar groups:** follow "Layout behaviour".
- **Diagrams, flows, IA, docs:** monochrome boxes on faint grid, heavy grotesk headline (uiux.build style, without numbering).

## Motion (his rule)
- Every design has animation; never a static, plain page.
- Not the basic set: no plain zoom in/out, fade, blinking or slide.
- Animation follows the content and element: for example a progress ring fills, numbers count up, a price or count ticks over, a card lifts and tilts toward the pointer, a list staggers in by its shape, an icon morphs or draws its stroke, a chart draws its line, the active nav bubble moves between icons.
- Vary it: different elements and sections get different motions, not one animation repeated everywhere.
- Keep it smooth and short (about 200-600 ms, eased), and respect prefers-reduced-motion.

## Poster / social-slide style (reference)
- Near-black background, very heavy condensed all-caps headline in light grey, tight leading.
- Small spaced mono labels for meta and the handle.
- Before/after or wrong/right comparison as two white rounded cards side by side, with a small red cross label and green tick label above. The only colour is in those two tiny labels.
- Alternate slide on warm paper background: heavy condensed title plus elegant serif list items with thin divider lines and mono tags on the right.
- Leave out slide counters and 01/02 numbering (his no-numbering rule).

## Components seen and liked
- Progress ring with number inside + title/subtitle + chevron row.
- Featured content card: cover image left, serif title, author, thin accent progress bar, meta line.
- Floating rounded bottom nav bar in glass style (his rule): no background tint, 10px blur, soft light reflection on the corners (not an outline), icons only with no text labels, small and compact; only the active icon gets the glass bubble and reflection, the others stay plain.
- Large grid of real imagery (covers/photos) with minimal metadata below.
- Diagram style: rounded boxes, 1.5px dark strokes, grey fill for parent nodes, white for children, orthogonal connectors, on faint grid background.

## Process he values
Persona -> competitor analysis -> user flow -> information architecture -> low-fi wireframe -> moodboard -> design system (tokens, type scale, spacing, components) -> hi-fi. For bigger design jobs, briefly cover the relevant steps before styling.

## Checklist before delivering
1. Any purple, petrol teal, heavy navy, or multiple accents? Fix.
2. Any decorative numbering, pulsing dots, big empty areas? Remove.
3. Header cluttered? Merge into title + search + one action.
4. Nested radii follow outer = inner + padding?
5. Serif/sans pairing and one accent applied consistently?
6. Copy calm and factual, no exclamation spam?
7. Layout behaviour: space-between instead of fixed gaps, min width on short buttons, wrapping chips, floating badges, truncated long titles, tested with long text and a small phone.
8. States: loading skeleton, empty, error, inline validation, confirm on delete, tooltips where a label needs explaining. Every button label is a specific verb of one or two words.
9. Any outline or border anywhere? Remove. Separate layouts for mobile and desktop, both checked? Motion present, matched to each element, varied, and no plain zoom/fade/blink/slide?
10. Take screenshots and check visually.
11. Run the VintoxBd checks below when the work is for the VintoxBd website or admin.

## Learned from the VintoxBd website rounds (his own corrections)
These came from his repeated feedback on the live site. Treat them as hard rules for VintoxBd and as defaults for his other websites.

### Keep it simple, no coloured marks
- No red or green tinted tiles, pills, badges or arrow tiles (date tiles, seats-left pills, step arrows, office tags). Use white or light grey surfaces with dark text and no border. His words: "emon hobe na, simple thakbe".
- Brand colours stay only on real brand marks (WhatsApp green, Facebook blue) and primary buttons.
- Check every page, not just the one in the screenshot: if he points at one tinted element, scan the whole site for the same pattern.

### Icons
- Use Lucide icons everywhere on the site. Plain thin black icons, no coloured tile behind them.
- Play icons must be centred inside their circle. FAQ toggles use a down-arrow chevron, not +/-.

### Pages and layout
- Inner pages start directly at the banner. No intro hero block (eyebrow, title, lead, meta chips) above it.
- Do not add summary stat cards (for example the four cards on About) unless he asks. If he removes something, do not bring it back on another page.
- Event and seminar cards use a real cover image, date and place as quiet text, not a coloured date tile.
- Homepage sections can be light or white. Avoid heavy dark or glass effects on phones.
- A map must show a live preview, not a static drawing.

### Floating buttons
- Customer-support floating buttons must be visible on dark photos and black backgrounds (white pill with a soft shadow, no border).
- Hide them in the inbox, dashboards and any screen with a message composer.

### Content must be real
- No demo or placeholder content on the live site: real contact data, real banners, real videos (upload or link). If a section needs content he has not given, show a calm "coming soon" line instead of sample media.
- Everything on the site must be editable from the admin panel. If a section has no admin control, add one.
- Every admin list should be able to add, edit and change status where it makes sense. Keep payment and application records protected.

### How to work and report
- He writes in Bangla or Banglish. Reply in Bangla, short and plain, with no tutorials.
- Fix, push to main and verify on the live site, then say which points are confirmed live and which were only tested locally.
- When he points at a screenshot, fix that item and then look for the same issue elsewhere on the site.