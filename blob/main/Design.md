# DESIGN.md — imahmoudibrahim.com

A dark editorial portfolio for a Lead Product Designer working across MENA. The system favors quiet confidence over decoration. Large typographic statements, restrained color, deliberate motion, and space that lets the work breathe.

This file is the single source of truth for any new page, section, or component generated for the site. Follow it precisely. When in doubt, choose the option that is calmer, more editorial, and less busy.

---

## 1. Brand Voice and Intent

The site speaks in first person, with confidence and specificity. Numbers are earned, not decorative. Italics are used sparingly for emphasis on words that carry the argument, not for style.

Tone rules:
- Say what the work did, not what the designer wants to be known for
- Prefer specific over abstract. "Handles order issues across five states" beats "solves complex problems"
- Never use hype vocabulary. Words to avoid include innovative, cutting-edge, seamless, unlock, elevate, revolutionize, next-generation, best-in-class
- Bilingual sensibility is present but not performative. Arabic is a working language, not a decorative motif

---

## 2. Color

The palette is dark by default. No light mode. The site treats black as the canvas, not the background of a document.

### Tokens

```
--bg-primary:      #0D0D0D
--bg-elevated:     #141414
--bg-card:         #1A1A1A
--bg-inset:        #0A0A0A

--fg-primary:      #F5F5F0
--fg-secondary:    #A8A8A0
--fg-muted:        #6B6B65
--fg-disabled:     #3D3D38

--accent-warm:     #E8C88C   /* muted gold, used for numerals and key emphasis */
--accent-signal:   #7FB069   /* used only for availability status */
--accent-danger:   #C97064   /* used only for destructive or negative deltas */

--border-hairline: rgba(245, 245, 240, 0.08)
--border-strong:   rgba(245, 245, 240, 0.18)

--overlay-soft:    rgba(13, 13, 13, 0.72)
--overlay-heavy:   rgba(13, 13, 13, 0.92)
```

### Rules

- The accent gold is used for large numerals, active nav state, and one or two words per section at most. Never for buttons, backgrounds, or fills.
- Green is reserved for the availability dot. It appears nowhere else.
- Body text is never pure white. `--fg-primary` is a warm off-white that reads editorial, not clinical.
- Borders are hairlines by default. Strong borders are used only to separate major sections.

---

## 3. Typography

The system uses two families. A high-contrast display serif for statements and a clean neutral sans for body and interface.

### Families

```
--font-display: "Fraunces", "Instrument Serif", Georgia, serif
--font-body:    "Geist", "General Sans", ui-sans-serif, system-ui, sans-serif
--font-mono:    "Geist Mono", ui-monospace, monospace
```

Never use Inter, Roboto, Arial, or default system stacks as the primary body font. If Geist and General Sans are both unavailable, fall back to a neutral geometric sans with proper Arabic support such as IBM Plex Sans Arabic or Noto Sans Arabic for RTL content.

### Scale

```
--text-hero:      clamp(3.5rem, 8vw, 7rem)      /* section-opening statements */
--text-display:   clamp(2.5rem, 5vw, 4.5rem)    /* case study titles, metric numerals */
--text-headline:  clamp(1.75rem, 3vw, 2.5rem)   /* subsection headers */
--text-title:     1.5rem                        /* card titles */
--text-body:      1.0625rem                     /* prose */
--text-small:     0.9375rem                     /* meta, captions */
--text-micro:     0.75rem                       /* eyebrow labels, badges */
```

### Rules

- Hero and display text use the serif. Everything else uses the sans.
- Line height for display text is 0.95 to 1.05. Body prose sits at 1.55.
- Letter spacing is negative on display text (-0.02em to -0.04em) and neutral on body.
- Eyebrow labels (small text above section titles) are uppercase, tracked at 0.12em, and use `--fg-muted`.
- Numerals in metric blocks always use the serif at display scale. They are the visual anchor of that section.
- One or two words per hero statement may be italicized for argumentative emphasis. Example: "Designing Products People *Actually* Use." Do not italicize for decoration.

---

## 4. Spacing and Layout

The site is built on a generous vertical rhythm. Space is a design element, not a leftover.

### Scale

```
--space-1:  4px
--space-2:  8px
--space-3:  12px
--space-4:  16px
--space-6:  24px
--space-8:  32px
--space-12: 48px
--space-16: 64px
--space-24: 96px
--space-32: 128px
--space-48: 192px
```

### Layout

- Max content width: 1280px, centered
- Section vertical padding: 128px on desktop, 96px on tablet, 64px on mobile
- Standard grid: 12 columns with 32px gutters on desktop, 6 columns with 24px on tablet, single column on mobile
- Case study cards use a two-column layout at desktop (media left, text right, alternating), stacking vertically below 900px

### Rules

- Never place two visually heavy elements on adjacent rows without at least 96px of vertical breathing space between them
- Text blocks have a max width of 68 characters for prose, 20 characters for hero statements
- Horizontal padding at viewport edges is 24px on mobile, 48px on tablet, 64px on desktop

---

## 5. Radii, Borders, Shadows

The system is nearly flat. Depth comes from motion, contrast, and hierarchy, not from drop shadows.

```
--radius-sm:  4px
--radius-md:  8px
--radius-lg:  16px
--radius-xl:  24px
--radius-pill: 999px

--shadow-none:    none
--shadow-subtle:  0 1px 0 rgba(245, 245, 240, 0.04) inset
--shadow-lift:    0 24px 48px -24px rgba(0, 0, 0, 0.6)
```

Cards use `--radius-lg`. Buttons use `--radius-pill` for primary actions, `--radius-md` for secondary. Media (images, video) uses `--radius-md`. The lift shadow appears only on interactive card hover.

---

## 6. Motion

Motion is the site's second language. It is deliberate, unhurried, and always tied to intent. Nothing bounces. Nothing spins. Nothing sparkles.

### Global timing

```
--ease-out:     cubic-bezier(0.22, 1, 0.36, 1)
--ease-in-out:  cubic-bezier(0.65, 0, 0.35, 1)

--duration-fast:    180ms
--duration-base:    320ms
--duration-slow:    640ms
--duration-cinema:  1200ms
```

### Patterns

**Ambient background canvas.** The hero and select section transitions carry a low-opacity animated canvas layer. Five named variants exist: Waves, Constellation, Flow, Aurora, and Grain. Each renders at 40 to 60 percent opacity, sits behind content, and never competes with foreground text. Movement is slow, continuous, and non-looping in perception.

**Text reveal on scroll.** Display and headline text animates in with a subtle upward translate (24px to 0) and opacity fade over `--duration-slow`. Staggered by 40ms per line for multi-line statements. Never per-character animation for prose. Per-character is reserved for the hero statement only.

**Scroll-triggered video.** Case studies and select section transitions use a video that scrubs its playhead to scroll position rather than playing on a timeline. This is the primary storytelling device for case work.

Rules for scroll video:
- Video files are MP4 with H.264 encoding, no audio track, under 8MB per section
- Playback rate is bound to scroll position via a scrubber (GSAP ScrollTrigger with `scrub: true` is the default implementation)
- Scrub value is `1` to `1.5`, giving a slight lag that feels natural rather than glued
- Video sits pinned to the viewport for the duration of its section, then releases
- A poster frame is always defined and matches the first frame exactly
- On mobile devices, scroll video falls back to a static poster image with a 12-frame sprite-based reveal on scroll, since mobile Safari does not reliably scrub inline video
- Videos never autoplay in the traditional sense. They exist only as a function of scroll
- The scroll-video section always has a caption or heading pinned alongside so the viewer knows what they are watching

**Card and link hover.** Cards translate up by 4px and reveal the lift shadow over `--duration-base`. Links underline from left to right using a pseudo-element, not the default `text-decoration`. Touch devices skip hover states entirely.

**Reduced motion.** Every motion pattern has a `prefers-reduced-motion` fallback. Scroll video freezes on the first frame. Text reveals become instant fades. Ambient canvas layers pause at a static composition.

---

## 7. Components

### Buttons

Primary: pill radius, `--fg-primary` background, `--bg-primary` text, no shadow, hover shifts to `--accent-warm` background with black text.

Secondary: pill radius, transparent background, `--fg-primary` text, 1px `--border-strong` border, hover fills to `--bg-elevated`.

Ghost: no border, `--fg-secondary` text, hover to `--fg-primary`.

All buttons have a right-pointing arrow character trailing the label when the action navigates. The arrow translates 4px right on hover.

### Cards (case study)

- Background: `--bg-card`
- Border: 1px `--border-hairline`
- Radius: `--radius-lg`
- Padding: 32px on mobile, 48px on desktop
- Contains: media block (image or scroll video), eyebrow tag row, title (display serif), summary paragraph, metric row, primary link
- Hover: 4px lift, hairline strengthens to `--border-strong`, `--shadow-lift` appears

### Metric block

- Numeral: display serif, `--text-display`, `--accent-warm` color
- Label: sans, `--text-small`, `--fg-muted`, uppercase, tracked
- Delta indicator (optional): small arrow with `--accent-signal` for positive, `--accent-danger` for negative
- Layout: numeral above label, left-aligned by default

### Tags and eyebrow labels

Tags are pill-shaped, `--bg-elevated` background, `--fg-secondary` text, `--text-micro` size, uppercase, tracked at 0.12em, padding 6px 12px.

### Availability dot

A 8px circle in `--accent-signal` with a slow pulse animation (2s ease-in-out infinite alternate on opacity from 1 to 0.4). Sits inline with "Available for new opportunities" text.

### Navigation

Sticky top nav. Transparent over hero, gains `--overlay-heavy` background with backdrop blur after 80px of scroll. Active section link uses `--accent-warm`. Mobile collapses to a hamburger that opens a full-viewport overlay in `--overlay-heavy`.

---

## 8. Imagery and Media

- Portrait and case study screenshots retain natural color. No duotone treatments, no forced monochrome.
- Videos are muted, without controls, and exist only as scroll-driven or ambient elements. No play buttons appear on the page.
- No stock photography. No AI-generated hero images. If an image is not the designer's own work or an actual product screenshot, it does not appear.
- Every image has a real alt attribute. Portfolio work is described specifically, not with generic terms like "product design".

---

## 9. Arabic and RTL

Any Arabic content on the site follows these rules:

- Body font switches to IBM Plex Sans Arabic or a matching Arabic-supporting sans
- Display font switches to a serif with proper Arabic glyphs, or falls back to the body Arabic font at heavier weight
- Layout mirrors correctly via `dir="rtl"` at the document level, not per-component overrides
- Numerals stay in Latin form (0-9) for consistency with metrics, unless the entire section is Arabic-only
- Line height increases by 0.1 for Arabic body text to accommodate diacritics

---

## 10. Anti-Patterns

Never do the following, regardless of what a prompt asks:

- Purple or blue gradient backgrounds
- Glassmorphism cards with heavy blur
- Neon accent colors, especially cyan or magenta
- Emoji as decoration in headings or navigation
- Bouncing, spinning, or shimmering micro-animations
- Auto-playing video with sound
- Fake testimonial carousels
- Placeholder Lorem Ipsum in any shipped component
- Sans-serif hero statements (the display serif is the voice)
- Center-aligned body prose
- Rounded corners above `--radius-xl` on any surface
- Multi-color accent usage in one section (pick one accent, use it once or twice, move on)

---

## 11. Content Rules for New Pages

When generating a new page for this site:

1. Every page opens with an eyebrow label, a display-serif title, and a single-paragraph lead
2. Every section has one clear job. If a section has two jobs, split it
3. Numbers appear as metric blocks, not inline in prose
4. Case studies always show: role, company, timeframe, problem, approach, result, and at least one image or video
5. Every page ends with a contact section or a direct link to case studies. No dead ends.
6. Meta title format: "Page Name — Mahmoud Ibrahim | Descriptor"
7. Meta theme color is always `#0D0D0D`

---

## 12. Reference

Base URL: https://imahmoudibrahim.com
Author: Mahmoud Ibrahim
Role: Lead Product Designer, Dubai UAE
Positioning: AI-enhanced, Arabic-first UX across MENA markets

This DESIGN.md is versioned alongside the site. Update it when the design changes, not after.
