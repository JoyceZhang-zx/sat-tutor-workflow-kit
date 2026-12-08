# SAT Study Lab — build specification

Build a personal vocabulary study app ("the Lab") with the features and rules
below. The learner is one person studying their own words (SAT-level English
vocabulary). All data belongs to that learner's copy only; nothing is shared,
synced to the kit author, or sent anywhere except the learner's own text-to-
speech key (see Listen).

## Data model — one record per word

- `word` — the word or phrase as the learner saved it.
- `meaning` — a plain definition.
- `example` — one example sentence that actually uses the word.
- `category` — a free label (e.g. where the word came from).
- `status` — `In studio` (saved, not yet studied) → `Reviewing` (on the
  schedule) → `Mastered`.
- `dateAdded`, `dateFinished` (when the learner marked it studied),
  `nextDue` (next scheduled review date), `missCount`.
- `rootsParts` — the generated breakdown (below), generated once and stored.
- `hookImage` — the generated illustration (below), generated once and stored.

## The word card

Shows, in order: the word (with a speaker button), the meaning, the example
sentence (with a speaker button), then the **Roots & parts** panel:

1. **One row per word part**, in order: the part's text (e.g. `in-`, `cognit`,
   `-o`), a kind badge (**Prefix / Root / Suffix / Word**), the part's meaning,
   and its origin (e.g. "Latin in-, not, opposite of").
2. **An explanation paragraph**: how the parts combine into the word's modern
   meaning, grounded in the word's real etymology.
3. **A hook line**, labelled "Hook:", one vivid sentence picturing the parts as
   a scene.
4. **The hook illustration**: an image generated from the hook, so the picture
   *mirrors the memory hook* — the learner sees the scene the hook describes.

Etymology rules: real and dictionary-grounded, never invented. If a word was
borrowed whole and has no genuine split, say so in the explanation and use a
single "Word" row instead of forcing a fake breakdown. Generate the breakdown
and the image once per word, store them with the record, and serve the stored
versions afterwards (a background backfill may fill gaps for older words,
a few at a time, review-due words first).

## Study flow and the review ladder

- New words arrive as **In studio** — no schedule yet.
- The learner studies In-studio words as cards (with Edit and a "Finished"
  button). Marking a word finished stamps today's date and **starts its
  schedule**.
- Review intervals: **+1, +3, +7, +16, +35 days** from the last successful
  review. A miss sends the word back to +1 day. A word missed twice or more is
  a **worst word** and leads warm-up lists.
- A review queue shows words due today or overdue.

## Test Section

- Before each question, a **confidence tap**: the learner picks "I know it" or
  "Not sure"; only then is the question shown.
- Each question offers **four full sentences**, each using the tested word.
  The correct sentence is the word's **own stored example, verbatim**. The
  three wrong sentences are other words' stored examples with the tested word
  swapped in.
- Only words whose stored example actually uses the word are sentence-testable.
- Test pools: due & overdue / worst words / a focus list / random 10 / all
  reviewing.

## Daily Contexts

- For each day, take the words the learner studied that day and weave them
  into **saved, dated passages**: if the day has 30 or fewer words, one full
  passage; if more, split into passages of roughly 20–30 words each.
- In each passage, **target words appear in bold**, and words the learner
  missed that day lead the passage.
- **Coverage check**: every studied word of the day must appear in that day's
  passages before the context is considered complete; if generation stops
  partway, resume and complete it rather than saving a partial wrap.
- The Contexts view groups passages by day, with day tabs. For multi-passage
  days, a **passage navigator** sits above the passages: Prev / Next buttons,
  a "Passage N of M" counter, and numbered chips to jump to any passage.
  Passages show one at a time by default; a "Show all passages" toggle
  restores the stacked view (chips and Prev/Next then scroll to the passage).
  Single-passage days are unchanged.

## Listen (human-voice pronunciation)

- Speaker buttons pronounce the word and read the example sentence aloud;
  each passage has a Listen control that reads the whole passage.
- Voice: a high-quality cloud text-to-speech voice, with a **Female / Male**
  choice and **0.85× / 1×** speed, remembered between sessions.
- The learner's TTS API key is **theirs**: entered by them, stored only in
  their browser's local storage, never in the app's data, never transmitted
  anywhere except the TTS service itself. If no key is saved, fall back to
  the device's built-in voice and show a small note saying so.

## Design

Follow `DESIGN.md`. In short: calm, light, rounded, uncluttered — white cards
on a soft light background, dark navy for selected states and headings, pill-
shaped tabs and buttons, a serif for large headings. The app should feel like
a quiet study desk, not a dashboard.

## Build notes for the builder

- Build it as a small web app with persistent storage for the word records,
  contexts, and review state.
- Generation (roots & parts, hook, hook image, contexts) runs on the
  builder-user's own account and is stored per word/day as specified — never
  regenerated on every view.
- Keep every rule above checkable: if a feature can't be built as specified,
  say so rather than silently substituting a weaker version.
