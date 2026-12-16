# Open communication across all human languages: why scattered projects aren't enough, and what might be

**Date:** Dec 16, 2026 (America/Chicago). Facts and links were checked on that date.
**Origin:** A conversation between Richard Collins and Grok Bot on Dec 16, 2026, while working on Bangla. Grok Bot drafted this from that discussion.
**Framing:** This is analysis plus plans and hopes, not promises. Views marked "Richard Collins's view" are his. Statements marked "Inference" are reasoning, not sourced facts. Every figure has a link.

---

## 1. The problem on the ground

**Richard Collins's view:** Every country, every city and every larger region now has a complex mix of immigrants and families who speak many languages and are often still cut off from the country they live in. Schools are paid to teach second languages, which helps somewhat. But for places that must handle 50 or more languages, it's a burden and a bureaucratic mess. Each school district, clinic, court and city office ends up solving the same problem by itself.

**Scale, one example:** The New York City area is home to more than 700 languages, according to the Endangered Language Alliance, a nonprofit that documents them ([National Geographic, 2025](https://www.nationalgeographic.com/culture/article/new-york-city-700-languages); [ELA](http://language-ecologies.c4sr.columbia.edu/beyond-the-census-ELA.html)).

**Two large languages, for scale:** Ethnologue's 2025 counts put English at 1,528 million speakers (390 million first-language) and Bengali at 284 million (242 million first-language) ([Ethnologue 2025 via Wikipedia](https://en.wikipedia.org/wiki/Most_spoken_languages)). Nobody publishes a worldwide count of readers for each language.

## 2. What the big closed services are, and aren't

**Richard Collins's view:** Google Translate ought to be useful, and in many ways it is. But it's a closed department of a huge closed corporation, run as a cost center or profit center. Its aim isn't universal open communication, though the people who build it might want that.

**Inference:** Any closed service puts its effort where the users and revenue are. It can change or withdraw features, models and languages without public notice. Its methods can't be inspected, its output can't be reproduced, and its errors can't be fixed by the people who speak the language. The places with the hardest language problems, many small languages and little money, end up with the least control over their tools.

## 3. What exists in the open today

Each project below lists who runs it, what it does, its license and its limits. (Written as lists rather than a table so it pastes cleanly into editors without table support.)

### [NLLB-200](https://github.com/facebookresearch/fairseq/tree/nllb) ("No Language Left Behind")

- Who runs it: Meta AI
- What it does: Translates directly between any pair of 200 languages ([Nature, June 2024](https://www.nature.com/articles/s41586-024-07335-x))
- License: Code MIT. Models CC BY-NC 4.0, non-commercial only ([model card](https://huggingface.co/facebook/nllb-200-3.3B))
- Limits: The model card calls it a research model, "not released for production deployment", and says it isn't intended for medical or legal text or whole documents

### [Firefox Translations](https://github.com/mozilla/translations) (from the EU-funded Bergamot project)

- Who runs it: Mozilla
- What it does: Translates pages entirely on your own device, with no text sent anywhere
- License: Models and code MPL-2.0
- Limits: Every model pairs a language with English, so other pairs go through English. Roughly 58–60 languages, by one third-party mirror's count ([example](https://github.com/Quad4-Software/translatasm)), Bengali among them

### [LibreTranslate](https://docs.libretranslate.com/guides/supported_languages/) and [Argos Translate](https://github.com/argosopentech/argos-translate)

- Who runs it: Small open-source community
- What it does: Self-hostable translation service and offline library
- License: Code open. Models trained on OPUS open data, CC0 or CC BY 4.0 ([model licenses](https://community.libretranslate.com/t/model-licenses-for-argos-translate/2442))
- Limits: Dozens of languages, mostly through English, and a small volunteer base

### [OPUS and OPUS-MT](https://opus.nlpl.eu/)

- Who runs it: University of Helsinki
- What it does: Open collection of translated texts and models trained on it
- License: Models CC BY 4.0
- Limits: Quality varies with how much open text exists for each language

### [MinT](https://www.mediawiki.org/wiki/Content_translation/Machine_Translation/MinT) ("Machine in Translation")

- Who runs it: Wikimedia Foundation
- What it does: Hosts several open models (NLLB-200, OPUS-MT, IndicTrans2, Softcatalà, MADLAD-400) for Wikipedia editors, runnable without a GPU ([source](https://github.com/wikimedia/mediawiki-services-machinetranslation))
- License: Service MIT. Each model keeps its own license
- Limits: It inherits NLLB's non-commercial restriction for those languages. It was available in Content Translation for 155 languages at launch, 44 of them with MinT as the only machine translation option ([June 2023](https://diff.wikimedia.org/2023/06/13/mint-supporting-underserved-languages-with-open-machine-translation/))

### [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2)

- Who runs it: AI4Bharat, IIT Madras
- What it does: Translation for over 20 Indian languages, Bengali included
- License: Models CC0, as listed by Wikimedia ([table](https://meta.wikimedia.org/wiki/Machine_learning_models/Production/Machine_translation))
- Limits: Indian languages only

### [Common Voice](https://commonvoice.mozilla.org/)

- Who runs it: Mozilla, with volunteers
- What it does: Recordings of people reading sentences aloud, checked by other volunteers. Release 27.0 has 42,593 hours in 295 languages, 29,295 hours validated, data cut-off Sept 11, 2026 ([DataPacts summary](https://datapacts.com/datasets/common-voice/))
- License: CC0, public domain
- Limits: Mostly read speech, not everyday talk. A newer "Spontaneous Speech" set is much smaller. Speakers can give accent and region, but that information isn't complete

### [MMS](https://ai.meta.com/blog/multilingual-model-speech-recognition/) (Massively Multilingual Speech)

- Who runs it: Meta AI
- What it does: Speech recognition and speech synthesis for over 1,100 languages (May 2023)
- License: Models CC BY-NC 4.0, non-commercial ([example model](https://huggingface.co/facebook/mms-tts-xtd))
- Limits: The same non-commercial restriction as NLLB

### [eSpeak NG](https://github.com/espeak-ng/espeak-ng)

- Who runs it: Open-source community
- What it does: Rule-based speech synthesis and text-to-IPA for many languages. It runs offline and gives the same output every time
- License: GPL-3.0
- Limits: Robotic sound and crude rules for many languages, but exact and inspectable

### [Wiktionary](https://www.wiktionary.org/), [Lingua Libre](https://lingualibre.org/), [Tatoeba](https://tatoeba.org/)

- Who runs it: Wikimedia communities, Tatoeba association
- What it does: Word pronunciations in IPA, recorded words, and sentences translated into many languages
- License: Open licenses (CC BY-SA and similar)
- Limits: Coverage is uneven, and the formats differ from one project to the next

### [ISO 639-3](https://iso639-3.sil.org/), [Glottolog](https://glottolog.org/), [Unicode CLDR](https://cldr.unicode.org/)

- Who runs it: SIL International, Max Planck Institute, Unicode Consortium
- What it does: Language identifiers and catalogs, and locale data (scripts, formats, names)
- License: Open or free to use, on different terms
- Limits: They identify and describe languages, but they don't translate or speak them


## 4. Why a list of projects doesn't add up to a sustainable open resource

1. **Licenses don't combine.** The widest-coverage models, NLLB-200 and MMS, are non-commercial. A city, hospital or small company can't build a lasting service on them without legal doubt. Anything built from mixed parts is only as open as its most restricted part.
2. **Most of it routes through English.** Firefox Translations and Argos mostly translate to and from English. Bangla to Assamese, or Somali to Spanish, goes through English, losing meaning twice and putting English at the center.
3. **Text and sound are separate worlds.** Translation projects handle text, and speech projects handle audio. Nothing ties a language's writing to its sounds, by place, in one open and lossless record. Yet that's what people actually need. Many families talk more than they read, and many languages are mostly spoken.
4. **No shared ground truth.** There's no open, place-labeled record of how a word or sentence is actually said in Dhaka compared with Kolkata or Sylhet. Without one, no tool or AI can be checked for "is this how people here say it?"
5. **No open, continuous measurement.** Each project tests itself on its own benchmarks, once. Nobody publicly measures every tool, closed or open, against the same tests, by language and place, over time.
6. **AI answers aren't reproducible.** General AIs, including Grok Bot, Gemini and GPT, give fluent pronunciations and translations, but the output can change from one run to the next and can't be inspected. That's useful for exploring, not as a foundation.
7. **Funding follows the funder's priorities.** Corporate research models depend on corporate strategy. Grant-funded projects depend on grant cycles: Bergamot was an EU research project, and Common Voice cites partners such as Gates, NVIDIA and GIZ ([Mozilla](https://www.mozillafoundation.org/en/blog/mozilla-common-voice-dataset-grows-by-30-and-reaches-87-languages/)). Volunteer projects depend on a few people's time. *Inference:* none of these is set up for permanent public upkeep of thousands of languages.
8. **The people who know the languages aren't part of the loop.** Speakers of small languages often contribute for free, if at all. Nothing pays them, credits them, or lets them correct a tool and see the correction spread to every tool.
9. **The places that pay aren't pooled.** *Inference:* school districts, courts, hospitals and city offices each spend money on interpreters, translation and software. That spending isn't pooled into anything shared, so the same languages get solved again and again in each place.
10. **Privacy pushes toward local tools.** Clinics, courts and families need tools that run on their own devices without sending text away. Firefox Translations and Argos show that's possible, but only for a few dozen languages.

## 5. What a sustainable open resource might need (plans and hopes)

These are hopes for what The Internet Foundation's All Human Languages work could aim at or encourage, not commitments.

1. **One lossless record per language.** Each language gets an open, versioned description of its scripts, its sounds, and how its writing maps to sound, with variants by place labeled. The Bangla files in this repo are a first small case. Every claim links to evidence.
2. **A universal sound notation, linked to IPA.** It should be learnable quickly by children and adults, with "sound reminders" written in each language's own script, so a Bangla reader can see how Somali sounds in Bangla letters and the reverse. Translation and transliteration would no longer need to go through English.
3. **Place-labeled recordings as ground truth.** Native speakers record words and sentences with consent and labels for place, age and situation, released openly, as Common Voice does but with real regional labels and everyday speech. These become the tests every tool and AI is measured against.
4. **Open, reproducible engines with permissive licenses.** Rule engines like eSpeak NG, plus models whose licenses allow any use, including commercial. Every result can be reproduced from stated inputs and versions.
5. **Public, continuous measurement.** Run every tool, closed and open, against the same open tests, by language pair and place, and publish the results over time. That gives cities and schools a real basis for choosing tools, and gives companies a public scoreboard.
6. **Paid language stewards.** Recognized speakers and linguists for each language, credited and paid, can approve corrections that then flow to every tool built on the shared record.
7. **Pooled funding from those who benefit.** *Inference:* if cities, school systems, health systems and governments pooled even part of what they already spend separately on language services, one shared resource could be kept up permanently. Commercial services could also build on it and give back corrections.
8. **Works offline, on ordinary devices.** It should run in a browser or on a phone or small computer without sending private text anywhere, using lean ordinary code wherever possible and AI only where it's really needed.
9. **Lossless exchange formats.** Tables, notation, audio links and metadata should move between editors, AIs and sites without loss. That's the same problem Richard found trying to paste Gemini's Bangla tables into the X Article Editor, which has no table type.

## 6. Where this repo fits

- `samples/bn/` holds the first worked Bangla examples: an eSpeak NG IPA rendering and audio of a Wikipedia passage, and an AI-made alphabet guide, clearly marked as unverified.
- Hoped-for next steps: a written specification for the per-language record (item 1) using Bangla, a small set of Bangla test sentences to be checked by native speakers in Bangladesh and in India, and one repeatable comparison of eSpeak NG, Google Translate's romanization, and AI answers against those sentences.

## 7. Counterarguments, fairly

- **Closed services work well and pay for themselves.** Commercial translation reaches billions of people at no direct cost to them, and companies have the money and computing power to train large models. An open effort has to show it can match that quality, not just be more principled.
- **Machine translation isn't enough for high-stakes uses.** Courts, hospitals and schools often need trained human interpreters. The NLLB-200 model card itself rules out medical and legal use. An open resource should support human interpreters, not claim to replace them.
- **Open projects have trouble lasting.** Volunteer and grant-funded projects often slow down or get archived. One example is Mozilla's standalone translation website, archived in June 2025 in favor of the version built into Firefox ([repo](https://github.com/mozilla/translate)). Pooled public funding is the hope, but it hasn't been shown at this scale.
- **Standards move slowly.** Agreeing on a universal sound notation and per-language records across thousands of communities could take decades. Starting with a few languages, like Bangla, and publishing everything openly is a way to learn what works before trying to scale.
- **Some communities may not want their language opened up.** Consent, control and cultural rights have to come first, especially for small and endangered languages.

---

*Text in this file is CC BY 4.0, as stated in this repo's licenses. Linked projects keep their own licenses.*
