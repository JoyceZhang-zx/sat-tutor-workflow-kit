# SAT Study Lab — a build-your-own vocabulary lab kit

A vocabulary study app built around how memory actually works: every word is
broken into its **roots & parts**, given a **memory hook** with a matching
**picture**, pronounced in a **human voice**, read aloud inside its **example
sentence**, and finally wrapped into a short **reading passage** with the other
words you studied that day.

This kit is the Lab's *design and logic*, written so an AI builder (Muse,
Codex, or a similar tool) can recreate it for you, in your own account, with
your own words. It contains no one's personal data — no word lists, no study
records, no keys.

## What studying in the Lab feels like

1. **Add a word.** It lands "In studio" — waiting to be studied, not yet on a
   review schedule.
2. **Study the card.** Word, meaning, example sentence — plus a Roots & parts
   panel (each part's meaning and origin, how they combine, a one-line memory
   hook) and an illustration drawn from the hook. Tap the speaker to hear the
   word and its example sentence read aloud.
3. **Mark it finished.** The review schedule starts: the word comes back after
   **1, 3, 7, 16, then 35 days**. Miss it and it returns to 1 day; miss it
   twice and it joins a "worst words" warm-up list.
4. **Test yourself.** First say whether you know it ("I know it" / "Not sure"),
   then pick which of four full sentences uses the word the way *your* example
   does — the correct sentence is your word's own example, word for word.
5. **Read the day in context.** Each day's studied words are woven into short
   saved passages (targets in bold, words you missed placed first), so you meet
   the day's words once more as reading — and can listen to the whole passage
   read aloud, moving between passages with Prev / Next.
6. **Insight, one tap away.** Under every word, an Insight section unpacks the word four ways: its literal meaning (the original picture it grew from), its figurative meaning, its connotation — the feeling it carries, and how it differs from a near-twin — and its related words, each with a speaker icon so you can hear it. It is where a word stops being a definition and becomes a small network.
7. **Steal words from anywhere.** Reading a hook, an example, a test question, a Contexts passage — select any word you don't know and a small button at the bottom of the screen offers to add it to your studio. Words you meet while studying other words are the best words to learn next.

## How to use this kit

1. Download or copy this folder.
2. Give it to your AI builder and say: **"Build this for me — follow SKILL.md."**
3. Your builder creates your own private copy of the Lab. Add your words and
   study; everything you save lives in your copy only.

## What you need

- An AI builder account (the build and the per-word generation — roots, hooks,
  pictures, passages — run on *your* account, at your cost, not the kit
  author's).
- *Optional, for the human voice:* a Google Cloud Text-to-Speech API key of
  your own. The Lab stores it only in your browser and uses it only to read
  words, sentences, and passages aloud. Without a key, it falls back to your
  device's built-in voice.

## Files in this kit

- `SKILL.md` — the full buildable specification: data model, features, rules.
- `DESIGN.md` — the visual language to match.
- `EXAMPLE.md` — one fully worked word, showing the quality bar for roots &
  parts, the hook, the picture brief, and a Daily Context.

## License

MIT — use it, adapt it, share it. If you improve it, consider sharing your
version back so other learners benefit too.
