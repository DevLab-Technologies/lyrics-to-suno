---
name: lyrics-to-suno
description: Converts existing song lyrics into SUNO-ready lyrics. It asks for the music style, language, country/dialect and accent, then adds SUNO section and performance tags, respells every word the way it must be sung (full تشكيل and dialect letters for Arabic, accent respelling for English and others), cleans numbers, symbols and line breaks, and writes the SUNO style prompt. Use when the user pastes or uploads lyrics and says make it SUNO ready, format for SUNO, prepare lyrics for Suno, add tashkeel for singing, جهز الكلمات لسونو, حوّل الكلمات لسونو, شكّل الأغنية, or wants an existing song, poem, zajal or jingle turned into SUNO input.
---

# Lyrics to SUNO (تجهيز الكلمات لـ SUNO)

Take lyrics the user already has and return a version SUNO sings correctly: right sections, right pronunciation for the chosen dialect and accent, a matching style prompt, and a list of every change made.

Reply in the user's language.

## How to ask

- Free text (the lyrics themselves, a custom style) is collected as a plain chat message or through the "Other" field. Never offer an option that leaves nowhere to type.
- Everything else uses `AskUserQuestion` when available: at most 4 options, the **recommended option first** with `(Recommended)` / `(موصى به)` and a one-line reason drawn from the lyrics. The tool adds "Other" for manual entry; say so in the question text. Without the tool, show a numbered list with the recommendation first and `Other — write your own` last.
- Ask up to 4 independent questions per call; never bundle a question whose options depend on an earlier answer.
- "You choose" / "اختار انت" → take every remaining recommendation and list them in the output summary.

## Workflow

### Step 1 — Get the lyrics
If the message has no lyrics, ask in a plain message: "Paste the lyrics (or upload the file). Add the title and any notes on the song if you have them." End the turn and wait.

If the lyrics look like a published song by someone else, say so and ask the user to confirm they wrote it or hold the rights before converting.

### Step 2 — Analyse (silently)
Detect and note:
- **Language and likely dialect/accent** from vocabulary and spelling (e.g. دلوقتي/عشان → Egyptian Cairo; وايد/شلونك → Gulf; بزاف/واش → Maghreb; "y'all" → Southern US; "mate/innit" → UK).
- **Structure**: repeated stanzas (→ chorus/مذهب), verses (→ كوبليه), a free-rhythm opening (→ موال), a spoken part, an ending tag.
- **Problems**: lines too long to sing in one breath, unequal line lengths between parallel lines, missing تشكيل, letters that will be read in the wrong dialect (ق، ج، ث، ذ، ظ، ك), numbers, symbols, abbreviations, URLs, emojis, Latin words inside Arabic, brand or foreign names, stage notes written as plain text (SUNO sings everything outside `[ ]`).
- **Mood and tempo** implied by the words.

### Step 3 — Language, dialect, accent
Ask one question at a time down this chain. The detected answer is always the recommended first option.
1. **Language**: detected language first, then the closest alternatives (e.g. Arabic, English, French).
2. **Country / dialect**:
   - Arabic: detected country first, two likely alternatives, then `الفصحى (MSA)`. In the question text, list the rest so the user can type any: Saudi, Kuwaiti, Qatari, Emirati, Bahraini, Omani, Egyptian, Sudanese, Syrian, Lebanese, Palestinian, Jordanian, Iraqi, Moroccan, Algerian, Tunisian, Libyan. Full tree in [references/arabic-dialects.md](references/arabic-dialects.md).
   - English: USA, UK, Australia, Other (Canada, Ireland, NZ, South Africa, India, Nigeria, neutral international).
   - Other languages: see [references/other-languages.md](references/other-languages.md).
3. **Accent inside the country** (only if the country has accents in the references), e.g. Egyptian → قاهري، فلاحي، صعيدي، سيناوي (+ Other: إسكندراني، بورسعيدي، نوبي); Saudi → Najdi, Hijazi, Southern, Eastern; USA → General American, Southern, New York, California; UK → RP, London/Estuary, Northern, Scottish. For Fallahi, follow up with the governorate.

If the chosen dialect differs from the dialect the lyrics are written in, ask: `Respell only (keep the words, change pronunciation) (Recommended)`, `Translate the vocabulary to the new dialect too`.

### Step 4 — Style and edits (one call)
1. **Music style / genre**: recommend from the lyrics' mood + dialect using the genre table in [references/suno-guide.md](references/suno-guide.md); offer the recommended one, an alternative direction, and a third if useful.
2. **Vocals**: male, female, duet, group/choir, kids. Recommend from the lyrics' voice (who is speaking, to whom; Arabic verb and pronoun gender tells you).
3. **Mood & tempo**: recommended BPM range for the genre.
4. **How much may I change?**
   - `Pronunciation and tags only — keep every word (Recommended)`
   - `Light fixes — split long lines, even out parallel lines, I list every change`
   - `Full polish — also fix meter (الوزن) and rhyme (القافية)`; uses [references/arabic-prosody.md](references/arabic-prosody.md) or the meter notes in other-languages.md

### Step 5 — Convert
Follow [references/suno-formatting.md](references/suno-formatting.md) in order:
1. Structure and section tags.
2. Cleaning (numbers, symbols, abbreviations, URLs, emojis, stage notes).
3. Line breaks (one sung phrase per line, blank line between sections).
4. Pronunciation spelling for the chosen dialect and accent (rules in the references).
5. Performance tags and ad-libs.
6. Edits allowed by the chosen edit level only.
7. Length check (lyrics box under ~3000 characters).

### Step 6 — Style prompt
Build it with the formula in [references/suno-guide.md](references/suno-guide.md): compact (≤ 200 characters), extended (≤ 1000), and exclude styles. Name the language and dialect in it; never name real artists or songs.

### Step 7 — Output
In this order:
1. **Summary** — language → dialect → accent · style · vocals · tempo · edit level.
2. **Title** for SUNO.
3. **Style** — compact, extended, exclude (each in its own code block).
4. **SUNO lyrics** — one code block, ready to paste, ending with `[End]`.
5. **Change log** — table: original → SUNO version → reason (pronunciation, cleaning, line split, meter...). With "Pronunciation and tags only" the log shows respellings and cleaning only.
6. **Watch list** — words kept or shifted on a judgement call, and words most likely to be mispronounced on the first generation and the fallback spelling to try.
7. **Tips** — number of generations to compare, crop or extend advice.

Then offer: `Another style`, `Another dialect/accent`, `Full polish of meter and rhyme`, Other.

## Rules
- Pronunciation is decided word by word, never letter by letter: a dialect sound change does not apply to every word (Cairo قلبي → ءَلْبِي but الرقم stays الرَّقَمْ). See §2 of [references/arabic-dialects.md](references/arabic-dialects.md).
- Never change meaning. At "Pronunciation and tags only", the words stay the same; only their spelling, line breaks and tags change.
- Every word outside `[ ]` is sung: no notes, chord names, numbering or speaker names in plain text.
- Keep the chorus identical every time it repeats, including its spelling.
- Brand names and foreign words are spelled as they must be sung; give the official spelling in the change log.
- Mark any dialect choice that needs a native ear (rare village accents, Hassaniya, Tamazight words) in the watch list.
