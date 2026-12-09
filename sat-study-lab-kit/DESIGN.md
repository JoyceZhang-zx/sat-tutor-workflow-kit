# SAT Study Lab — design language

Match this look and feel. It is a calm study surface, not a dashboard.

## Palette and surfaces

- **Background:** soft, very light grey-lavender, flat — no gradients, no
  patterns.
- **Cards:** white, generously rounded corners (large radius), soft shadow,
  comfortable padding. One card per word, per passage, per day section.
- **Ink:** dark navy for headings, body text, and selected states.
- **Secondary text:** muted grey-blue for counts, dates, and hints.

## Typography

- **Large headings** (dates, section titles): a serif face, dark navy,
  unhurried size.
- **Body and controls:** a clean sans-serif.
- Target words inside passages are **bold** — that bolding is the main visual
  event on the page; keep everything else quiet.

## Controls

- **Pill-shaped** tabs and buttons everywhere: section tabs (Today / Words /
  Focus / Test / Contexts / Roots & Parts), day tabs, voice and speed
  selectors, passage chips.
- **Selected state:** filled dark navy pill, white text. Unselected: white
  pill, navy text, thin border.
- Speaker buttons are small, round, and quiet; they sit beside the word or
  sentence they read.
- The passage navigator reuses the same pill language: Prev / Next pills, a
  plain "Passage N of M" counter, numbered chips with the current passage in
  the selected style.
- Selection pill — a single dark navy pill, white text, fully rounded, fixed at the bottom centre of the screen with safe-area padding; it appears only while text is selected and is never placed next to the selection (the system edit menu lives there).

## Layout habits

- Single column, phone-first, generous line height in passages (they are
  meant to be read slowly and listened to).
- Nothing blinks, badges, or shouts. Counts and progress are stated in plain
  words ("221 words studied · 8 passages"), not gamified.
- Empty states are one calm sentence, never an illustration or a sales pitch.
- Insight sections — part labels stand on their own line with the content starting on the next line and clear space between parts; related words are listed one per line.
