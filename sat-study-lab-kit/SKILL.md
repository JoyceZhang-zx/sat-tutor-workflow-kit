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
- `insight` (optional, generated): literal meaning, figurative meaning, connotation (prose, an optional compare line, charge, register), related words (word + short gloss), and an optional not-the-same confusable note; plus a small counter of generation attempts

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

## Insight (under each word card)

Every word card carries a collapsed "Insight" section, collapsed by default so the review flow stays clean, expanding on tap. Four parts, in this order:

1. **Literal meaning** — the original, concrete sense the word grew from (one or two lines).
2. **Figurative meaning** — the extended or metaphorical use. If the word has no common figurative use, say exactly that; never invent one.
3. **Connotation** — a short prose note on the word's emotional charge and feel, an optional "Compare …:" line contrasting a near word, and a closing line in the form "Charge: … · Register: …".
4. **Related words** — one word per line, each with a short gloss and a speaker icon that pronounces it through the same Listen system as the word card (the user's own text-to-speech key, stored only in their browser; device voice as fallback). Where a genuinely confusable word exists, end with a "⚠️ Not the same:" line naming it and the difference.

Layout rule: each part's label stands on its own line, its content begins on the next line, and the parts are separated by clear spacing — never run the four parts together in one paragraph.

Generation: the Insight is stored on the word's record (see Data model). Generate it with the app's model inference the first time it is needed (when the learner expands the section), and backfill all existing words gradually and silently in the background in small batches, words in the active review cycle first. A failed generation is retried quietly (up to 3 attempts) and never shown to the learner as an error. Words added later are covered automatically.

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

## Capture words from anywhere (select-to-studio)

While studying, the learner constantly meets new words inside other words' cards and passages. Make every one of them capturable:

- In every section of the app (word cards — definition, example, hook, Roots & Parts; Daily Contexts; Test questions and answer options; Focus; Today; My Performance; Roots & Parts), when the learner selects a word or short phrase, show a small pill fixed at the bottom centre of the screen: + Add "<selection>" to studio.
- Never position the pill next to the selection: on touch devices the operating system's own edit menu (Copy / Look Up / Translate) appears there, and the pill must not overlap it.
- Tapping the pill adds the selection through the same add-word action as manual entry, so the word arrives as "In studio". If the word already exists in the Lab, the pill instead reads "<selection>" is already in your Lab and adds nothing. After a successful add, the pill briefly confirms "Added ✓" and the selection clears. The pill is visible only while a selection exists.
- Exclusions: selections inside form fields (edit forms, search boxes, settings inputs) never trigger the pill, and neither do selections that are not word-like (long passages, numbers, symbols).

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
