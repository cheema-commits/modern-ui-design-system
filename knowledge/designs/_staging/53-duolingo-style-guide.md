# Design #53 — Duolingo Style Guide (Design System Showcase Page)

**Source:** User paste, batch 1, item 53 of 55 (originally numbered #55; deduped — Duolingo content was pasted twice)

---

## Fonts

- Primary: 'Nunito' from Google Fonts (weights: 400, 500, 600, 700, 800, 900)
- Display/heading: 'Feather Bold' from `https://db.onlinewebfonts.com/c/14936bb7a4b6575fd2eee80a3ab52cc2?family=Feather+Bold`
- Font stack fallback: `'Nunito', 'DIN Round Pro', -apple-system, BlinkMacSystemFont, sans-serif`

## Color Variables (CSS custom properties)

- `--green: rgb(88, 204, 2)` (#58CC02)
- `--green-hover: rgb(75, 178, 0)` (#4BB200)
- `--green-shadow: #61B800`
- `--dark-blue: rgb(16, 15, 62)` (#100F3E)
- `--blue: rgb(28, 176, 246)` (#1CB0F6)
- `--gray-text: rgb(75, 75, 75)` (#4B4B4B)
- `--gray-light: rgb(119, 119, 119)` (#777777)
- `--border-color: rgb(229, 229, 229)` (#E5E5E5)
- `--nav-text: rgb(175, 175, 175)` (#AFAFAF)
- `--footer-green: #4EC604`
- `--red: #FF4B4B`
- `--orange: #FF9600`
- `--golden: #FFC800`

## Structure & Layout

### Fixed Navbar (64px height, white background, bottom border)
- Left side: Duolingo logo image (`https://d35aaqx5ub95lt.cloudfront.net/images/splash/f92d5f2f7d56636846861c458c0d0b6c.svg`, 140x33px), 1px vertical divider (24px tall), then "STYLE GUIDE" label (11px, uppercase, letter-spacing 1.5px, gray)
- Right side: Horizontal nav links - "Colors", "Type", "Buttons", "Cards", "Components" (13px, bold, uppercase, 0.5px letter-spacing, gray, with green hover/active states)
- Max-width: 1440px, centered

### Hero Section (centered, green-to-white gradient background)
- Headline: "duolingo design" in Feather Bold font, 52px, green color (#58CC02), lowercase
- Description: 17px, gray-light color, max-width 520px, 1.5 line-height
- Two buttons: Primary "GET STARTED" button (green, white text, 12px border-radius, 4px green box-shadow for 3D effect, uppercase bold) + Secondary "I ALREADY HAVE AN ACCOUNT" button (transparent with 2px gray border, blue text, 4px gray box-shadow for 3D effect)
- Both buttons: 48px height, 24px horizontal padding, 15px font-size, 700 weight, uppercase
- Active state: box-shadow removed, translateY(4px)
- Padding: 56px top, 40px sides, 40px bottom

### Main Grid (2-column grid, no gap, max-width 1440px)
Each panel has 36px vertical and 40px horizontal padding, bottom border and right border. Even panels have no right border.

Each panel has a section label: 11px, 800 weight, uppercase, 2px letter-spacing, gray (nav-text), with a 1px line extending to the right via ::after pseudo-element.

### Panel 1: Color Palette (light)
12 color swatches in grid (auto-fill, minmax(100px, 1fr), 12px gap). Each swatch: aspect-ratio 1, 12px border-radius, 1px border rgba(0,0,0,0.06). Hover: scale(1.05) with deeper shadow. Below swatch: name + hex value.

Colors: Green, Green Hover, Blue, Dark Blue, Red, Orange, Golden, Footer Green, Gray Text, Gray Light, Nav Text, Border.

### Panel 2: Typography (light)
Vertical stack with 20px gap. Each row: meta column (80px wide, right-aligned) with size in blue (11px bold) + weight label (10px, nav-text), then sample text.

Rows:
- 48px / Feather Bold — "Display" — green
- 32px / Bold 700 — "Heading One" — gray-text
- 28px / Feather Bold — "heading two" — green
- 18px / Medium 500 — Body text paragraph
- 14px / Bold 700 — "CAPTION LABEL" — uppercase
- 12px / Semi 600 — Small utility text

### Panel 3: Button Variants (light)
Vertical stack with 16px gap. Each row: 80px label + buttons with 12px gap.

Rows:
- "Primary" — 3 buttons: "GET STARTED" + "SMALL" + "DISABLED"
- "Secondary" — 3 buttons: "LEARN MORE" + "SMALL" + "DISABLED"
- "Danger" — 2 buttons: "DELETE" (#FF4B4B bg, 4px #CC3C3C shadow) + "REMOVE" (small)
- "Ghost" — 1 button: "VIEW ALL" (no bg/border/shadow, green text)

### Panel 4: Dark Theme Buttons (dark-blue background)
Two rows: "GET STARTED" primary + "TRY 1 WEEK FREE" (white bg, dark-blue text, 4px #88879F shadow, hover bg #c8f040), plus small variants.

### Panel 5: Cards (light)
2-column grid, 16px gap. Each card: white bg, 2px border, 16px border-radius. Hover: translateY(-4px), shadow.

Card 1: Image (Pexels) + "NEW" tag + "Spanish for Beginners" title + description + footer "12 UNITS" / "START"
Card 2: Image + "POPULAR" tag (blue) + "French Conversations" + "8 UNITS" / "CONTINUE"

### Panel 6: Dark Theme Cards (dark-blue background)
2-column grid, no images. Cards have bg rgba(255,255,255,0.06), border rgba(255,255,255,0.08).

Card 1: "SUPER" tag (golden) + "Unlimited Hearts" + "PREMIUM" / "UPGRADE"
Card 2: "PRO" tag (orange) + "Mastery Quizzes" + "ADVANCED" / "TRY NOW"

### Panel 7: Components (light)
Vertical stack 20px gap.

- **Badges:** "COMPLETED" (green), "IN PROGRESS" (blue), "FAILED" (red), "STREAK" (orange), "PREMIUM" (golden)
- **Input + Button:** Email input + Primary "SUBSCRIBE" button
- **Toggle:** Two 48x28 toggle switches with white circle thumbs. First checked by default ("Sound effects"), second unchecked ("Animations")
- **Progress:** 3 progress bars — 85% green, 60% blue, 35% orange
- **Tooltips & Streak:** "Hover me" trigger with tooltip bubble + 🔥 streak counter "42"

### Panel 8: Dark Theme Components (dark-blue background)
- **Language Pills:** Spanish (ACTIVE), French, German, Japanese — each with flag image (24x18px) and label
- **Avatar Group:** 4 overlapping 36px avatars (Pexels) + "+5" count badge + "8 learners active"
- **Progress (Dark):** 2 bars — 72% golden, 45% green
- **Badges (Dark):** "MASTERED" (green), "REVIEW" (blue), "CROWN" (golden)

## Responsive Breakpoints

900px and below: Grid becomes single column, hero h1 36px, nav links hidden, cards single column, hero buttons stack
600px and below: hero h1 28px, panel padding 28px 20px, color grid 3 columns, type meta hidden, display 32px

---

**Notable signatures:**
- **Duolingo brand replication** — uses Duolingo's actual logo (CDN'd from d35aaqx5ub95lt.cloudfront.net), actual color palette (#58CC02 green, #1CB0F6 blue, #100F3E dark blue), actual font (Feather Bold + Nunito), actual flag SVGs (from Duolingo's vendor CDN). Brand homage / unauthorized replica.
- **Feather Bold font** — Duolingo's custom display font. Loaded from third-party onlinewebfonts.com CDN. First brand-specific font in batch.
- **Style guide as deliverable** — first design system showcase in batch. Not a marketing site, not a product UI — a meta-page documenting tokens.
- **8 panels in 2x4 grid** — alternating light/dark to show theme variations
- **3D button effect** with `box-shadow: 0 4px 0 green-shadow + translateY(4px) on active` — Duolingo's signature button physics
- **Pill badges + toggles + progress bars + tooltips + streaks** — comprehensive component catalog
- **Avatar overlap with -8px margin** — standard avatar group pattern
- **Flag SVGs from Duolingo's vendor CDN** — language pills with actual country flags
- **No video, no Framer Motion** — pure CSS hover states. Style guide doesn't need motion.
- **Pexels CDN** for card images and avatars — placeholder content
- **Component coverage:** colors, type, buttons (4 variants), cards (light + dark), badges, inputs, toggles, progress, tooltips, streaks, language pills, avatars
- **Saturated multi-color palette** — green + blue + dark blue + red + orange + golden — Duolingo's lively kids/education vibe. Counter to most batch's restraint.
