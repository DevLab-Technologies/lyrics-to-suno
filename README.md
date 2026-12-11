# Lyrics to SUNO | تجهيز الكلمات لـ SUNO

A Claude skill that takes lyrics you already have and turns them into lyrics SUNO sings correctly.

## What it asks

It guesses each answer from your lyrics and offers that guess as the recommended option. Every question also has an "Other" option where you type your own.

1. **Language.**
2. **Country / dialect.**
   - **Arabic:** Saudi, Kuwaiti, Qatari, Emirati, Bahraini, Omani, Egyptian, Sudanese, Levantine, Iraqi, Moroccan, Algerian, Tunisian, Libyan, MSA.
   - **English:** USA, UK, Australia and more.
   - **Other languages:** Polish, French, Spanish, Turkish and others.
3. **Accent inside the country.** For example, Egyptian has قاهري، فلاحي، صعيدي and سيناوي, and the USA has General American, Southern, New York and California.
4. **Style, vocals, tempo, and how much it may change.**
   - pronunciation and tags only, keeping every word (the default)
   - light fixes to line lengths
   - full polish of meter and rhyme (الوزن والقافية)

## What it does

- **Section tags.** Adds SUNO tags and maps Arabic song forms to them: مذهب → Chorus, كوبليه → Verse, موال → free-rhythm intro, plus شيلة, عتابا and أبوذية.
- **Cleaning.** Writes numbers as words in the chosen dialect and spells out symbols, abbreviations and links. Removes emojis, speaker names and stage notes, because SUNO sings anything outside `[ ]`.
- **Pronunciation spelling.** Respells every word the way it is sung. Arabic gets full تشكيل and dialect letters such as ء, گ and چ. English and other languages get accent respelling.
- **Singing details.** Adds line breaks, ad-libs, performance tags and `[End]`, and checks that the lyrics fit SUNO's length limit.

## What you get

- **Style prompt:** compact (200 characters or fewer), extended, and a list of styles to exclude.
- **SUNO lyrics:** in one block, ready to paste.
- **Change log:** each original word, its new spelling, and the reason for the change.
- **Watch list:** words SUNO may mispronounce, each with a backup spelling.

## Install

### Claude Code (plugin)

```bash
claude plugin marketplace add DevLab-Technologies/lyrics-to-suno && claude plugin install lyrics-to-suno@lyrics-to-suno
```

### Claude Code (personal skill)

Copy `skills/lyrics-to-suno` to `~/.claude/skills/lyrics-to-suno`.

### Claude apps

Zip the `skills/lyrics-to-suno` folder so the zip contains `lyrics-to-suno/SKILL.md`. Then upload it under **Settings → Capabilities → Skills**.

## Related

[ad-song-lyrics](https://github.com/DevLab-Technologies/ad-song-lyrics) writes new ad songs and jingles for a brand from scratch.
