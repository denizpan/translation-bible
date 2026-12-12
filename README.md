# Translation Bible

Three writing standards for Claude Code, each loaded as a skill:

| Skill | What it does |
|---|---|
| **translation-bible** | Professional human translation between any two languages. Five modes (standard, business, marketing, technical, official), terminology and formatting rules, accuracy rules for AI output (its "AI Safety Rules" section: never add, remove or guess), a decision framework and a final delivery checklist. |
| **human-style-writing** | Writing new professional content (emails, articles, web pages, reports, announcements) that reads as if an experienced person wrote it. |
| **human-style-rewrite** | Editing an existing draft so it reads naturally, without changing its meaning, facts, intent, structure or tone. |

All three ban em dashes and common AI writing patterns. The standards are in English, but the
rules apply to any target language.

## Install

In Claude Code:

```
/plugin marketplace add denizpan/translation-bible
/plugin install translation-bible@translation-bible
```

## Use

The skills load on their own when you ask Claude to translate, write or edit text:

```
Translate this contract summary into German. It is an official document.
Write an announcement email about the new opening hours.
Rewrite this draft so it reads naturally. Do not change the meaning.
```

To call one by name, type `/translation-bible:translation-bible`,
`/translation-bible:human-style-writing` or `/translation-bible:human-style-rewrite`.

## Customise for your sector

The three standards are generic on purpose: they carry no company, product or sector knowledge.
That knowledge lives in your own project. Three steps:

1. Open the `CLAUDE.md` file at the root of your project (create it if there is none) and paste
   the block below.
2. Fill it in. For a first draft, give Claude two or three documents you already trust (a
   catalogue, a contract, your website) and ask: "Read these and fill in the translation rules
   block in CLAUDE.md. Mark every term you are not sure about."
3. Each time you correct a translation, add the corrected term to the glossary so the same
   mistake does not happen again.

```markdown
## Translation and writing rules for this project

- What we do: <one line: what the company makes or does, and for whom>
- Languages and variants: <for example: English (UK) to French (France), formal "vous">
- Default translation mode: <standard | business | marketing | technical | official>
- Tone: <for example: plain and factual, no superlatives>
- Never translate: <product names, model codes, slogans that stay in the original>
- Units and numbers: <for example: metric only, prices in EUR>

### Glossary (one concept, one term)

| Source term | Approved translation | Note |
|---|---|---|
| <term> | <translation> | <where it applies, or what it must not be confused with> |

### Words we do not use

| Avoid | Use instead |
|---|---|
| <word> | <our word> |
```

Claude Code reads `CLAUDE.md` in every session, and the Translation Bible tells Claude to prefer
terminology supplied by the user, so these rules apply as soon as they are in the file. If they
conflict with the standards, your project rules win.

## Related

- [turkce-dil-uzmanlari](https://github.com/denizpan/turkce-dil-uzmanlari): Turkish and English language experts with a live Turkish dictionary checker
- [denetci-ajani](https://github.com/denizpan/denetci-ajani): an independent auditor agent that checks work before it is called done (in Turkish)
- [kling-ai-skill](https://github.com/denizpan/kling-ai-skill): Kling AI video guide
- [elevenlabs-skill](https://github.com/denizpan/elevenlabs-skill): ElevenLabs guide
- [chatgpt-claude-bridge](https://github.com/denizpan/chatgpt-claude-bridge): a local mailbox that lets Claude Code and Codex leave each other messages
- [voiceover-quality-gate](https://github.com/denizpan/voiceover-quality-gate): checks generated narration before it is published
- [public-release-audit](https://github.com/denizpan/public-release-audit): audits a private skill, plugin or repository before it is published
- [picture-book-kit](https://github.com/denizpan/picture-book-kit): writes the text of a children's picture book and builds a fixed-layout EPUB 3 from finished page images
- [kids-content-review-board](https://github.com/denizpan/kids-content-review-board): AI readers for children's stories and texts, and a safety and privacy check for the pages and apps that carry them

## Licence

MIT. See `LICENSE`.

---

Profesyonel çeviri, yeni metin yazımı ve var olan metni anlamını değiştirmeden doğallaştırma
için üç standart. Standartlar İngilizce, kurallar her dilde geçerli. Kendi sektörüne uyarlamak
için "Customise for your sector" bölümündeki bloğu projenin `CLAUDE.md` dosyasına kopyalayıp
doldur: sözlük, çevrilmeyecek adlar, hedef dil ve ton.
