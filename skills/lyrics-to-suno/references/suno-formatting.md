# Converting lyrics for SUNO — step by step

## 1. Structure and section tags
- Put each tag in square brackets on its own line before its section: `[Intro]` `[Verse 1]` `[Pre-Chorus]` `[Chorus]` `[Post-Chorus]` `[Hook]` `[Bridge]` `[Breakdown]` `[Drop]` `[Instrumental Break]` `[Outro]` `[End]`.
- A stanza that repeats (same or nearly the same words) is the **chorus**. Where it repeats, write it out in full again; don't write "Chorus x2".
- Arabic forms:

| Form in the lyrics | SUNO tag |
|---|---|
| مذهب / مطلع | `[Chorus]` (keep it first if the song opens with it) |
| كوبليه / مقطع | `[Verse 1]`, `[Verse 2]` ... |
| قفلة | `[Outro]` or the last line of the verse leading back to `[Chorus]` |
| موال / free-rhythm opening | `[Intro: Mawwal, free rhythm, solo vocal]` |
| ردّة / كورال | `[Chorus: Group Vocals]` |
| شيلة chant | `[Verse: Group Chant]` |
| عتابا / أبوذية | `[Verse: Ataba, free rhythm]` / `[Verse: Abudhiya, free rhythm]` |
| spoken line / رسالة | `[Spoken]` |

- If the lyrics have no clear structure, propose one in the summary: Verse → Chorus → Verse → Chorus → Bridge → Chorus → Outro.

## 2. Cleaning
| Found | Do |
|---|---|
| Numbers | Write as words in the chosen dialect: 3 → تَلَاتَة (Cairo) / ثَلَاثَة (MSA) / three |
| Symbols & % + @ # / | Write as spoken: "و"، "في المية"، "and", "percent" |
| Abbreviations | Spell as sung: "KSA" → "كِي إِسْ إِيهْ" or the full name; "Dr." → "دكتور" / "doctor" |
| URLs, emails, handles | Spell as spoken: "دُوتْ كُومْ", "dot com"; or move them out of the lyrics into the change log |
| Emojis, decorative characters, tatweel ـــ | Remove |
| Line numbers, bullets, speaker names ("Singer:", "الكورس:") | Remove; turn speaker names into tags `[Verse: Female Vocal]`, `[Chorus: Group Vocals]` |
| Stage notes ("repeat", "slowly", "يتكرر", "بصوت عالي") | Turn into tags (`[Whispered]`, `[Slow]`, `[Belting]`) or write the repetition out |
| Chords, timings | Remove |
| Latin words inside Arabic lyrics | Respell in Arabic script as pronounced (ڤ for v, پ for p), unless the user wants them sung with an English accent; then keep them in Latin |

## 3. Line breaks
- One sung phrase per line, singable in one breath: Arabic 3–6 words, English 4–9 words.
- Split a long line at its natural pause (the صدر/عجز split in Arabic poetry).
- Parallel lines (same melody) should have about the same number of syllables; at "Pronunciation and tags only" don't change the words, only note the mismatch in the watch list.
- Leave one blank line between sections and none inside a section.

## 4. Pronunciation spelling
- **Arabic**: full تشكيل on every letter that needs it, and the sounds of the chosen dialect and accent from arabic-dialects.md, checked **word by word** (§2), never as a letter replacement (Cairo قلبي → ءَلْبِي, but رقم → رَقَمْ and القرآن keeps ق). Write assimilations and elisions as heard (الشمس → إِشَّمْسْ, عند الناس → عَنْدِ النَّاسْ). For MSA: full classical تشكيل with سكون at line ends.
- **English and other languages**: respell only accent features that change the sung sound (Southern "y'all", "tahm"; RP non-rhotic "cah"; London "wa'er") and names or foreign words, keeping lines readable.
- Write elongations only where the original clearly asks for them (يا لَيْلْ → يَا لِيييلْ); at most one extra vowel letter.

## 5. Performance tags and ad-libs
- Voice tags inside section tags: `[Verse 1: Male Vocal]`, `[Chorus: Duet]`, `[Bridge: Whispered]`, `[Outro: Fade Out]`.
- Backing vocals, echoes and ad-libs go in parentheses after the line: `يَا حَبِيبِي (يَا حَبِيبِي)`, `(oh-oh)`. Don't put main words in parentheses; SUNO sings them quieter or skips them.
- Instrumental moments: `[Instrumental Break]`, `[Oud Solo]`, `[Darbuka Break]`, `[Guitar Solo]`.
- End with `[End]` so the track stops.

## 6. Length
- Keep the lyrics box under ~3000 characters including tags.
- If it is longer: suggest splitting into two generations (generate part one, then use SUNO's Extend with part two), and say where to split.
