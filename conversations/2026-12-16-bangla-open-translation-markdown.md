# Conversation log: Bangla alphabet, open translation resources and Markdown (Dec 16, 2026)

> **A preserved conversation: a record of how the work proceeded. A plan and a hope, not a commitment.**
> This is the exact conversation between Richard Collins and Grok Bot from Dec 16, 2026, 1:46 AM CT, right after the previous log ended, through Richard's request for this log at 10:11 AM CT and Grok Bot's first reply.
>
> The early-morning messages finish publishing the previous log. From 9:06 AM the talk is about languages: Gemini's Bangla alphabet tables, which the X Article Editor can't paste; a Bangla alphabet guide and a transliterated Wikipedia passage; how the "spoken" form was produced; open translation and speech projects; Markdown's limits; and Richard's brother Clif Collins and his Common Ground format. Two pull requests were opened in this repository during it (#7 and #8). Ideas are recorded as ideas, not as decisions or plans.
>
> It continues [the previous log](https://github.com/RichardKCollins/internet-surveys/blob/main/conversations/2026-12-16-discussion-robots-tranco-legacy-systems.md) in the internet-surveys repository (Dec 15, 2:09 PM to Dec 16, 1:44 AM CT). Internal tool steps are omitted; every message shown was sent as written.

**Participants:** Richard Collins (@RichardKCollin2) and Grok Bot (an AI assistant).  
**Date range:** Dec 16, 2026, 1:46 AM CT to Dec 16, 2026, 10:11 AM CT.  
**Source:** exported from the Grok Bot chat record; verbatim; times in America/Chicago (Central Time).

## Decisions and outcomes

Each item links to the message where it happened. Times are Central.

- **Dec 16, 2026, 1:50 AM CT**: [Merge the previous log; Richard is distilling 28 years of looking at the Internet](#m004).
- **Dec 16, 2026, 5:57 AM CT**: [Daily publishing: one new X article on richardcollins.org](#m007).
- **Dec 16, 2026, 9:06 AM CT**: [Gemini's Bangla alphabet tables don't paste into the X Article Editor, which has no table support](#m008).
- **Dec 16, 2026, 9:13 AM CT**: [Put the Bangla alphabet guide in the all-human-languages repo (pull request #7)](#m013).
- **Dec 16, 2026, 9:20 AM CT**: [Transliterating a bn.wikipedia passage in the guide's notation](#m016).
- **Dec 16, 2026, 9:25 AM CT**: [How the "spoken" form was produced (trained knowledge, no tool); English and Bangla reader counts](#m018).
- **Dec 16, 2026, 9:32 AM CT**: [Cities with many languages; closed translation services are cost or profit centers](#m021).
- **Dec 16, 2026, 9:36 AM CT**: [Write a fuller analysis of open translation resources (pull request #8)](#m023).
- **Dec 16, 2026, 9:49 AM CT**: [Rule: never use Markdown tables in .md files; tabs and line feeds in Markdown](#m027).
- **Dec 16, 2026, 9:49 AM CT**: [Richard says stop; nothing changed](#m029).
- **Dec 16, 2026, 9:54 AM CT**: [Who wrote Markdown; Clif Collins's Common Ground format and the sustainability of open formats](#m032).
- **Dec 16, 2026, 9:58 AM CT**: [Clif Collins died Aug 1, 2026; CollinsSoftware.com and its archive copy](#m034).
- **Dec 16, 2026, 10:04 AM CT**: [Section 3 of the analysis as a comma-separated list; separators that won't collide](#m038).
- **Dec 16, 2026, 10:09 AM CT**: [Chat formatting doesn't paste into the X Article Editor; placeholders for future readers](#m041).
- **Dec 16, 2026, 10:11 AM CT**: [Request for this log and to finish outstanding repo posts](#m043).

## What this log contains

- Richard Collins: 17 messages, of which 0 answered a card
- Grok Bot: 27 messages, of which 0 are question cards
- Time range: Dec 16, 2026, 1:46 AM CT to Dec 16, 2026, 10:11 AM CT
- Messages the record shows as failed (excluded, kept in the appendix): 0

## The conversation

## Wednesday, December 16, 2026

### <a id="m001"></a>**Richard Collins** · Dec 16, 2026, 1:46 AM CT

> What I meant was that I can go to gitbub and open the .md, then copy and paste that into the X Article Editor. The .md limitations match what X Article Editor can accept (somewhat).

---

### <a id="m002"></a>Grok Bot · Dec 16, 2026, 1:46 AM CT

Got it, that's the same route I had in mind. I'm also making a second copy with none of the raw HTML anchors the main log uses for its index links, so the paste comes through clean. The log is being built now, and I'll send you the link and a sample shortly.

---

### <a id="m003"></a>Grok Bot · Dec 16, 2026, 1:47 AM CT

The log of tonight's discussion is written, and it's in a draft pull request, not merged yet: [pull request #3](https://github.com/RichardKCollins/internet-surveys/pull/3).

- [Main log, rendered on GitHub](https://github.com/RichardKCollins/internet-surveys/blob/conversation-log-2026-12-16/conversations/2026-12-16-discussion-robots-tranco-legacy-systems.md)
- [Copy for the X Article Editor](https://github.com/RichardKCollins/internet-surveys/blob/conversation-log-2026-12-16/conversations/x-article/2026-12-16-discussion-robots-tranco-legacy-systems.md), with no HTML anchors and with plain-text index entries

It picks up right after the previous log ended and runs from 2:09 PM yesterday to your 1:44 AM request. That's 20 of your messages and 28 of mine, all word for word, with Central times. It opens with an index of topics and a note that this was a discussion session where nothing was solved or implemented. The two logs link to each other.

Limitations:
- My 2:13 PM message has no delivery receipt, so the log flags it. One preview image is mentioned but not stored in the repo.
- Your last message, about pasting the .md into X, came after the log was built, so it isn't in it. The next log can pick it up.
- My statements are recorded as I said them, not checked again.

Say the word and I'll merge it.

---

### <a id="m004"></a>**Richard Collins** · Dec 16, 2026, 1:50 AM CT

> Go ahead. I am going to keep reading and try to distill some of the last 28 years of looking at the Internet.

---

### <a id="m005"></a>Grok Bot · Dec 16, 2026, 1:50 AM CT

Merging it now.

---

### <a id="m006"></a>Grok Bot · Dec 16, 2026, 1:50 AM CT

The log is merged into the repo, and here are the files on `main`:
- [Main log](https://github.com/RichardKCollins/internet-surveys/blob/main/conversations/2026-12-16-discussion-robots-tranco-legacy-systems.md)
- [Copy for the X Article Editor](https://github.com/RichardKCollins/internet-surveys/blob/main/conversations/x-article/2026-12-16-discussion-robots-tranco-legacy-systems.md)

Twenty-eight years of looking at the Internet is a lot to distill. Whenever you want to talk any of it through, I'm here.

---

### <a id="m007"></a>Grok Bot · Dec 16, 2026, 5:57 AM CT

One new X article went up on richardcollins.org this morning: [Planning for Winter, Information for Global Survival and the Future](http://richardcollins.org/articles/planning-for-winter-information-for-global-survival-and-the-/), which you posted on X on Dec 15 at 10:53 AM CT ([original on X](https://x.com/RichardKCollin2/status/2132881693983838667)). It came in through [pull request #26](https://github.com/RichardKCollins/richardcollins.org/pull/26), merged at 5:54 AM CT.

It's a lossless copy. The article text on the built page matches the HTML in its `.md` file exactly: 71 paragraphs, 20 headings, 77 list items, 124 bold spans, 10 italic spans and 4 links. The cover image is kept at its original 2000×800. The GitHub Pages deploy succeeded, and the site now has 285 articles.

I couldn't open the live page myself this morning. Plain http requests from my computer are getting an empty reply, even to unrelated sites like example.com, so this looks like a problem on my side rather than yours. If the page doesn't load for you, tell me and I'll look into it.

---

### <a id="m008"></a>**Richard Collins** · Dec 16, 2026, 9:06 AM CT

> I am talking to Google Gemini "Auto" just now, asking it: Can you list the Bangla alphabet with the sound in English, and example word with the sound in English. There is something about aspirated and stops. so look for words in English where that is already done, even if the people do not talk about it that way.
>
> Unfortunately, it gave me several 4 column tables. And from bitter experience, I know that those do not copy and paste into the X Article Editor. I still have not found any clear documentation on X Article Editor.  It seems to have not a single "load from file" feature and no "export to format" feature.
>
> Does X Article Editor not have any table sense at all?  Whether the table is rendered as regions with different tags or put into a \<table in html, the thing ought to work.  In that vein, markdown itself ought to have "table" as a feature.  In fact, markdown ought to be able to insert any object, including "add your own and work with us to include your new kinds of knowledge visualization and interface".

---

### <a id="m009"></a>Grok Bot · Dec 16, 2026, 9:06 AM CT

As far as I can tell, the X Article Editor has no table support at all. I've been through the internal format of all 285 of your articles while republishing them, and it only has paragraphs, two heading levels, bulleted and numbered lists, quotes, bold and italic, links, and embedded objects like images, video, posts and dividers. There's no table type in there, so a pasted `<table>` or a grid of divs gets flattened into loose lines or dropped. I haven't found any public documentation for it either, and I haven't seen any import-from-file or export feature. Whatever its own format can't hold just gets lost.

You're right about Markdown too. The original Markdown had no tables. The common standard, CommonMark, still doesn't, and tables only exist as an add-on, mostly GitHub's pipe-table version. That handles simple grids but not merged cells, captions or units. There's no standard way to say "insert this kind of object," so each system invents its own: Pandoc has fenced blocks, MDX lets you embed components, and there's a "generic directives" proposal that has sat unfinished for years. So what you describe, an open and registered way to add new kinds of knowledge objects that any editor could render or at least keep intact, doesn't exist. It's the same gap we hit with lossless AI conversations.

For the Bangla table right now, the only thing that pastes cleanly into X is to turn each row into a list item, like "**ক (ka)**: unaspirated k as in *skin*", with an aspirated "**খ (kha)**: as in *kin*" right under it. That skin/kin pair is actually the example you were looking for. English speakers already aspirate k, p and t at the start of a word and don't after s, they just never notice it. If you paste Gemini's tables here, I'll convert them to that form for you.

---

### <a id="m010"></a>**Richard Collins** · Dec 16, 2026, 9:08 AM CT

> Here is the public share link to that conversation: https://share.gemini.google/MSnHvVeG0TfY

---

### <a id="m011"></a>Grok Bot · Dec 16, 2026, 9:08 AM CT

Opening it now to pull out the tables.

---

### <a id="m012"></a>Grok Bot · Dec 16, 2026, 9:09 AM CT

Here are all of Gemini's tables rewritten as lists, so they should paste into the X Article Editor as headings, bullets, bold and italic. In each example word, the sound being shown is in bold, the same letters Gemini highlighted. The wording and examples are Gemini's.

### The secret to stops and aspiration in English

- **Aspirated (ph, th, kh):** when p, t or k starts a stressed syllable, English speakers add a puff of air. Say *pin*, *top* or *cat* with your hand in front of your mouth and you'll feel it.
- **Unaspirated (p, t, k):** when p, t or k follows an s, the puff disappears. Try *spin*, *stop* or *scat*.
- In Bangla, that puff changes the meaning of a word, so every stop consonant has separate letters for unaspirated and aspirated.

### 1. Vowels (Shorborno, স্বরবর্ণ)

- **অ (o / aw):** as in ***aw**ful* or ***o**range*. The inherent vowel inside every consonant.
- **আ (aa):** as in *f**a**ther*. A long, open "ah".
- **ই (i):** as in *s**i**t*. Historically short; modern Bangla says it like "ee".
- **ঈ (ee):** as in *s**ee***. Sounds the same as ই in modern speech.
- **উ (u):** as in *p**u**t* or *f**oo**d*. Historically short "u".
- **ঊ (oo):** as in *b**oo**t*. Sounds the same as উ in modern speech.
- **ঋ (ri):** as in ***ri**p*. Treated as a vowel, pronounced "ri".
- **এ (e / ae):** as in *p**e**t* or *c**a**t*. Can sound like the "ey" in *they* or the "a" in *bat*.
- **ঐ (oi):** as in *b**oy*** or *c**oi**n*. A diphthong, "o-ee".
- **ও (o):** as in *g**o***. A rounded "o".
- **ঔ (ou):** as in *s**ow***, "oh-oo". A diphthong.

### 2. The 25 core consonants (Borgio Byonjon)

They form a 5 by 5 grid. Going down the rows moves from the throat to the lips. Going across each row moves from unvoiced and unaspirated to voiced, aspirated, then nasal.

**Velars (back of the throat)**
- **ক (k):** as in *s**k**in*. Unaspirated, unvoiced, no puff.
- **খ (kh):** as in ***k**in*. Aspirated, unvoiced, a big puff of air.
- **গ (g):** as in ***g**o*. Unaspirated, voiced.
- **ঘ (gh):** as in *do**g-h**ouse*. Aspirated, voiced, a breathy "g".
- **ঙ (ng):** as in *si**ng***. The nasal "ng".

**Palatals (hard palate, said like "ch" and "j" in Bangla)**
- **চ (ch):** as in ***ch**urch*. Unaspirated, unvoiced.
- **ছ (chh):** as in ***ch**in* with an extra puff. Aspirated, unvoiced.
- **জ (j):** as in ***j**udge*. Unaspirated, voiced.
- **ঝ (jh):** as in *he**dge-h**og*. Aspirated, voiced, a breathy "j".
- **ঞ (nio):** as in *ca**ny**on*. Nasal, mostly found in conjuncts.

**Retroflex (tongue tip curled back toward the roof of the mouth)**
- **ট (ṭ):** as in *s**t**op* with the tongue curled back. Unaspirated, unvoiced.
- **ঠ (ṭh):** as in ***t**op* with the tongue curled back. Aspirated, unvoiced.
- **ড (ḍ):** as in ***d**og*, a hard "d". Unaspirated, voiced.
- **ঢ (ḍh):** as in *ha**rd-h**ead*. Aspirated, voiced, a breathy hard "d".
- **ণ (ṇ):** as in ***n**o* with the tongue curled back. Nasal, which sounds like a regular "n" in modern speech.

**Dentals (tongue tip flat against the back of the upper teeth)**
- **ত (t):** as in *s**t**op* with the tongue on the teeth. Unaspirated, unvoiced, a soft "t".
- **থ (th):** as in ***t**op* with the tongue on the teeth. Aspirated, unvoiced, and not the "th" in *think*.
- **দ (d):** as in ***th**is* with a crisp stop. Unaspirated, voiced, a soft "d".
- **ধ (dh):** as in ***th**ere* with a breathy stop. Aspirated, voiced, a breathy soft "d".
- **ন (n):** as in ***n**et*. The nasal "n".

**Labials (lips pressed together)**
- **প (p):** as in *s**p**in*. Unaspirated, unvoiced.
- **ফ (ph):** as in ***p**in*, often sounding like "f". Aspirated, unvoiced.
- **ব (b):** as in ***b**at*. Unaspirated, voiced.
- **ভ (bh):** as in *a**bh**or* or ***v**an*. Aspirated, voiced, a breathy "b" that often shifts to "v".
- **ম (m):** as in ***m**an*. The nasal "m".

### 3. Remaining consonants and modifiers

- **য (j):** as in ***j**oy*. Historically a "y", but said like জ in Bangla.
- **র (r):** as in ***r**ed*, lightly tapped. One tap of the tongue on the roof of the mouth.
- **ল (l):** as in ***l**amp*. A standard "l".
- **শ (sh):** as in ***sh**oe*. Called the palatal sh (talobbo-sho).
- **ষ (sh):** as in ***sh**oe*. Called the retroflex sh (murdhonno-sho), and sounds like শ.
- **স (s / sh):** as in ***s**un* or ***sh**oe*. It's "sh" in most native words and "s" in loanwords like *bus*.
- **হ (h):** as in ***h**at*. A voiced "h".
- **ড় (ṛ):** as in *la**dd**er*, said as a fast American flap. Made by flicking the curled tongue forward.
- **ঢ় (ṛh):** as in *la**dd**er* with breath. The aspirated form of ড়. It's rare and often merges with ড়.
- **য় (y):** as in ***y**es*. The true "y", often a soft bridge between vowels.
- **ৎ (t):** as in *ca**t*** cut off short. A final "t" (khondo-to) with no vowel after it.
- **ং (ng):** as in *ri**ng***. Nasalizes the end of a syllable (onushwar).
- **ঃ (h):** as in *o**h**!* A short breathy cutoff (bishorgo).
- **ঁ (nasal):** like the French *bo**n***. Chondrobindu nasalizes the vowel it sits over.

One thing to check against a native speaker: a few of Gemini's examples are rough. দ and ধ are dental "d" sounds, not the "th" in *this* or *there*. ভ is a breathy "b", and "v" is a common shift rather than its real sound. If pasting from this chat loses the formatting, I can put this in a `.md` file in the all-human-languages repo so you can copy it from GitHub instead.

---

### <a id="m013"></a>**Richard Collins** · Dec 16, 2026, 9:13 AM CT

> So you could put it into md and give me a link here?  
>
> Remember, also, that I have plans for a Bangladesh project which would include Bangla. And in the all human languages repo. the problem of representing every language to every other language (writing and sound equivalents) occurs.

---

### <a id="m014"></a>Grok Bot · Dec 16, 2026, 9:13 AM CT

Yes. I'll put it in the all-human-languages repo and keep the Bangladesh project in mind for where it goes. Checking the repo layout first.

---

### <a id="m015"></a>Grok Bot · Dec 16, 2026, 9:14 AM CT

Here it is: [Bangla alphabet with English sound equivalents](https://github.com/RichardKCollins/all-human-languages/blob/bangla-alphabet-guide/samples/bn/bangla-alphabet-english-sound-guide.md). It's in the all-human-languages repo, next to the earlier Bangla sample. GitHub renders the lists, bold and italic, so you can copy from that page into the X Article Editor.

The top of the file credits Gemini and links your share link. It marks the content as AI-generated and not yet checked by a native speaker, and says it's one direction of the every-language-to-every-language problem and part of the Bangladesh plans. The rough spots I mentioned are in a short note at the end.

It's on a branch in [pull request #7](https://github.com/RichardKCollins/all-human-languages/pull/7) and not merged yet. I'll merge it into main once you've had a look and say so.

---

### <a id="m016"></a>**Richard Collins** · Dec 16, 2026, 9:20 AM CT

> Can you use your notation and transliterate this passage of a random page on bn.wikipedia.org?
>
> ভিতালী দাস উত্তর গুয়াহাটির মাজগাঁওয়ের বাসিন্দা ছিলেন এবং সেখানে বেড়ে ওঠেন। তিনি গুয়াহাটির সেনাইরাম উচ্চ মাধ্যমিক ও বহুমুখী বিদ্যালয়ে পড়াশোনা করেন। তিনি গৌহাটি বিশ্ববিদ্যালয়ের কলেজ থেকে স্নাতক লাভ করেন।

---

### <a id="m017"></a>Grok Bot · Dec 16, 2026, 9:20 AM CT

Here it is in the guide's notation. Each sentence has two lines. The first follows the spelling letter by letter, and the second is closer to how it's actually spoken, where the hidden vowel drops and some sounds shift.

The conventions, all from the guide: **aa** is আ/া and **ee** is ঈ/ী. A dot under the letter, as in **ṭ, ṭh, ḍ, ṛ**, marks the curled-back retroflex sounds, while plain **t, th, d, dh** are the dental ones, with the tongue on the teeth. The **h** after a consonant is the puff of air, **ng** is ং, and **ã** is the nasal vowel ঁ. **o** is the hidden vowel inside each consonant.

**1.** ভিতালী দাস উত্তর গুয়াহাটির মাজগাঁওয়ের বাসিন্দা ছিলেন এবং সেখানে বেড়ে ওঠেন।
- Spelled: *bhitaalee daas uttor guyaahaaṭir maajgaãoyer baasindaa chhilen ebong sekhaane beṛe oṭhen.*
- Spoken: *bhitali dash uttor guahaṭir majgãoer bashinda chhilen ebong shekhane beṛe oṭhen.*
- Meaning: Bhitali Das lived in Majgaon in North Guwahati and grew up there.

**2.** তিনি গুয়াহাটির সেনাইরাম উচ্চ মাধ্যমিক ও বহুমুখী বিদ্যালয়ে পড়াশোনা করেন।
- Spelled: *tini guyaahaaṭir senaairaam uchcho maadhyomik o bohumukhee bidyaaloye poṛaashonaa koren.*
- Spoken: *tini guahaṭir shenairam uchcho maddhomik o bohumukhi biddaloe poṛashona koren.*
- Meaning: She studied at Senairam Higher Secondary and Multipurpose School in Guwahati.

**3.** তিনি গৌহাটি বিশ্ববিদ্যালয়ের কলেজ থেকে স্নাতক লাভ করেন।
- Spelled: *tini gouhaaṭi bishwobidyaaloyer kolej theke snaatok laabh koren.*
- Spoken: *tini gouhaṭi bishshobiddaloyer kolej theke snatok labh koren.*
- Meaning: She graduated from a college of Gauhati University.

This passage shows why spelling alone isn't enough for your all-languages goal. A small "y" mark written under a consonant, as in মাধ্যমিক and বিদ্যালয়, doubles that consonant instead of adding a "y" sound. স usually becomes "sh". The hidden "o" is said in উত্তর (*uttor*) but dropped at the end of মাধ্যমিক. A sound-faithful notation has to record what's actually said, not just map the letters. I'm unsure about a few readings, though. In names like সেনাইরাম, "s" or "sh" depends on local and family habit, and the woman herself is Assamese, so she may say her name differently from a Bengali speaker. বাসিন্দা literally means "resident", so the first sentence says she was a resident of Majgaon.

---

### <a id="m018"></a>**Richard Collins** · Dec 16, 2026, 9:25 AM CT

> Describe carefully how you found "spoken" just now in your  example. Did you run some python too and not say at all?  We are working on things intended to be used on the Internet. How many English readers, how many Bangla readers?
>
> A simplistic "letter by letter" is not necessary, if the "how it's actually (usually for the place and situation) spoken" from some app or AI method that anyone has access to on the Internet or device.

---

### <a id="m019"></a>Grok Bot · Dec 16, 2026, 9:25 AM CT

No, I didn't run any Python or tool for that. I'll explain exactly how I got it, after I look up speaker and reader numbers so I can cite them.

---

### <a id="m020"></a>Grok Bot · Dec 16, 2026, 9:26 AM CT

No, I didn't run any Python, program or lookup for the "spoken" lines. I wrote them from my own trained knowledge of Bangla pronunciation, the way a person who has studied a language writes it from memory. I applied a few rules I know. The hidden "o" drops at the end of some words but not others. A small "y" mark under a consonant doubles that consonant, so মাধ্যমিক becomes *maddhomik*, and a "w" mark under a consonant doubles it too, so বিশ্ব becomes *bishsho*. And স is usually said "sh".

That makes it unverified and not reproducible. Ask me again, or ask another AI, and some words could come out differently, with nothing showing which version is right. For something meant to be used across the Internet, that's the wrong foundation, and I should have said so when I gave it.

Ethnologue's 2025 figures ([table on Wikipedia](https://en.wikipedia.org/wiki/Most_spoken_languages)) count 1,528 million English speakers, of whom 390 million speak it as a first language. Bengali has 284 million speakers, 242 million of them first-language. No source I know counts readers of each language worldwide.

My rough inference is that Bangla has around 200 million readers. That comes from applying literacy rates near 78% to first-language speakers. Bangladesh reported 77.9% for ages 7 and up in its 2024 survey ([Daily Observer, Sept 8, 2025](https://observerbd.com/news/542998)), and West Bengal was 76.3% in 2011 ([Geo Factbook](https://geofactbook.com/countries/india/states/west-bengal)). English readers can't be estimated that way, because second-language speakers vary so much in how well they read.

You're right that the letter-by-letter line isn't needed. These are the ways anyone can get the spoken form:
- `espeak-ng` is free, open-source and runs offline, with a Bengali voice that gives IPA, the International Phonetic Alphabet, and audio. I used it for the Bangla sample already in the repo. It's crude but exact and repeatable.
- Google Translate shows a romanization under Bengali text and speaks it aloud. It's free, but its method is closed and can change without notice.
- Android, Microsoft and Google have Bangla voices labeled for Bangladesh and for India. That's the closest any of them come to "for the place".
- AIs like me, Gemini or GPT give fluent answers, but you can't check them or repeat them.

None of these really handles the place and the situation. Dhaka, Kolkata and Sylhet speakers would say this passage differently. She's from Guwahati, where people speak Assamese, so she may say her own name differently again. A version you could rely on would pair an open rule engine like that with recordings of native speakers labeled by place, used as the ground truth for checking any tool or AI.

---

### <a id="m021"></a>**Richard Collins** · Dec 16, 2026, 9:32 AM CT

> Every country, every city, every larger geographic region now has a complex international mix of immigrants and families, people speaking many languages, often still isolated from their present country context.  That is good somewhat for school systems who get paid to train in second languages, but a burden and bureaucratic mess for places that have 50 or more languages to handle. Google Translate ought to be useful, but as you said, and I know well for the Internet Foundation, it is a closed off departments of a huge closed corporation. Not aiming for universal open communication (thought the people might want that) but a cost center or profit center.

---

### <a id="m022"></a>Grok Bot · Dec 16, 2026, 9:32 AM CT

I agree, and the mismatch is structural. A city school district or hospital with 50 or more languages has a public-service problem: every family needs to be understood, including in the smallest languages. A closed translation service is run as a cost center or profit center, so it puts its effort where the users and revenue are and can change or drop things without asking anyone. The places with the hardest problem end up with the least control over the tools.

Open pieces do exist, but they're scattered and none of them is aiming at universal communication as a public good:
- Meta's NLLB ("No Language Left Behind") covers about 200 languages, but its license forbids commercial use, so it's open to read but not free to build public services on.
- Mozilla's Firefox Translations runs fully offline on your own device and is open source, but it covers far fewer languages.
- LibreTranslate and Argos are open and self-hostable, but smaller still.
- Mozilla Common Voice collects recordings of volunteers reading sentences in many languages and releases them into the public domain. That's the closest thing to the native-speaker ground truth we talked about, though it's read speech, not everyday talk labeled by place.
- Wikipedia runs its own open translation service, MinT, built from some of these models.

What's missing is what you've been describing all along: one open, lossless, shared base for each language's writing and sounds, with recordings by place, that any school, clinic, city office, device or AI can use and check, and that a community can fix when it's wrong. Each local office could then spend its effort on people instead of on its own bureaucratic version of the same problem. That fits your All Human Languages plans and the Bangladesh work, and it would make a good piece to record in that repo when you want to, as a plan and a hope.

---

### <a id="m023"></a>**Richard Collins** · Dec 16, 2026, 9:36 AM CT

> Can you write what you just said as a md in the all human languages repo. Expand the example projects with links for anyone wanting to know more.  But listing a few links is not going to move to a sustainable open resource.  Maybe you can write a fuller analysis and post it in that repo?

---

### <a id="m024"></a>Grok Bot · Dec 16, 2026, 9:36 AM CT

Yes. I'll check each project's facts and links first, then write a fuller analysis of why scattered projects don't add up to a sustainable open resource and what might, framed as plans and hopes. I'll post it on a branch in the all-human-languages repo for you to review before anything goes to main. It should take roughly 1–2% of your weekly limit, and I'll check in as I go.

---

### <a id="m025"></a>Grok Bot · Dec 16, 2026, 9:36 AM CT

I've confirmed the first set of facts. NLLB's models are licensed for non-commercial use only. Common Voice is public domain and now covers 295 languages. Wikipedia's MinT service combines five open model families. Next I'm checking Firefox Translations, LibreTranslate, the pronunciation sources, and how many languages a big city actually deals with.

---

### <a id="m026"></a>Grok Bot · Dec 16, 2026, 9:38 AM CT

The analysis is up for you to read: [Open communication across all human languages](https://github.com/RichardKCollins/all-human-languages/blob/open-language-resources-analysis/analyses/2026-12-16-open-communication-across-all-languages.md). It's on a branch in [pull request #8](https://github.com/RichardKCollins/all-human-languages/pull/8) and isn't merged.

It opens with your view of the problem, labeled as yours, then a sourced table of 11 open projects, each with its links and license. It gives ten reasons a list of projects doesn't become a lasting resource. The main ones are that the widest-coverage models are licensed for non-commercial use only, that most translation goes through English, that text and sound are kept apart, that there's no place-labeled ground truth, and that nobody pools what cities and schools already spend on language services. It ends with nine plans and hopes, where this repo fits, and fair counterarguments.

There are two limitations you should know about:
- The project list is a table, so it reads well on GitHub but won't paste into the X Article Editor. I can add a list version for X.
- I checked every link. The one New York languages link that only works over plain http failed from my computer, because of the same http problem as this morning.

This took about 1% of your weekly limit. Tell me what to change or whether to merge it. The Bangla alphabet guide in [pull request #7](https://github.com/RichardKCollins/all-human-languages/pull/7) is also still waiting for your okay.

---

### <a id="m027"></a>**Richard Collins** · Dec 16, 2026, 9:49 AM CT

> Can you always assume, when making an md that there is no support in md for table. So always write them as separated lists. The problem is that commas are embedded and escaped.  Does md even have a tab symbol, or allow tabs and line feeds?

---

### <a id="m028"></a>Grok Bot · Dec 16, 2026, 9:49 AM CT

Yes, from now on I'll write tables as separate lists in every .md. I'm converting the table in the new analysis now.

---

### <a id="m029"></a>**Richard Collins** · Dec 16, 2026, 9:49 AM CT

> stop

---

### <a id="m030"></a>Grok Bot · Dec 16, 2026, 9:49 AM CT

Stopped. The table conversion never started, so the analysis in [pull request #8](https://github.com/RichardKCollins/all-human-languages/pull/8) is exactly as you last saw it, and nothing else is running. I've saved your rule about writing tables as lists for every .md from now on.

---

### <a id="m031"></a>Grok Bot · Dec 16, 2026, 9:49 AM CT

Stopped. The table conversion never started, so the analysis in [pull request #8](https://github.com/RichardKCollins/all-human-languages/pull/8) is exactly as you last saw it, and nothing else is running. I've saved your rule: every .md from now on writes tables as separate lists.

To answer your question: Markdown has no tab symbol, and it doesn't keep tabs or single line feeds in normal text.
- A tab or run of spaces inside a paragraph shows as one space.
- A tab or four spaces at the start of a line makes that line a code block.
- A single line feed shows as a space. A blank line starts a new paragraph.
- For a line break inside a paragraph, end the line with two spaces or a backslash.
- Tabs and line feeds survive exactly only inside a code block, between triple backticks. So tab-separated data can be kept there, but it shows as plain monospaced text, not a table.

---

### <a id="m032"></a>**Richard Collins** · Dec 16, 2026, 9:54 AM CT

> Who wrote such a limited md?  If we make it more capable, it grows like a cancer.
>
> My brother, Clif, invented and implemented a complete Common Ground format for all forms of knowledge so any proprietery or closed format could be represented in a human readable form.  We worked together on that for many years. So I know that it is possible to create and use an open format for most everything. But it requires and editor, an interface, and lots of human or AI time to handle new things. Then it becomes a sustainability problem, where growth is growth in exceptions and demands.

---

### <a id="m033"></a>Grok Bot · Dec 16, 2026, 9:54 AM CT

John Gruber wrote Markdown in 2004, with Aaron Swartz's help. He kept it small on purpose. It was a way to write web pages that still reads well as plain text, and anything it couldn't do you were meant to write as raw HTML. Then it grew the way you describe. Gruber's own description was loose, so every tool read it a little differently. CommonMark, led by John MacFarlane, came in 2014 to pin down the core, and GitHub, Pandoc, Obsidian and others each added their own pieces on top, tables among them. Now there are dozens of Markdown variants that only partly agree, and the X Article Editor accepts yet another, smaller subset.

I didn't know about Clif's Common Ground format, and it's a real loss that it isn't better known. You've named the hard part exactly: the format itself can be done, but every new kind of thing needs an editor, a viewer and someone's time, and the exceptions keep piling up. The only pattern I know that slows that down keeps the core fixed and small. Each new kind of object then has to arrive with its own definition, a human-readable fallback, a reader, and test cases, written by whoever wants it added, so the core never grows and the cost falls on the newcomer. Unicode works roughly that way for characters. Even then, someone has to review each addition, and that's where the sustainability problem moves to.

Is any of Clif's work written down somewhere I could read? I'd like to understand how you two handled new kinds of knowledge.

---

### <a id="m034"></a>**Richard Collins** · Dec 16, 2026, 9:58 AM CT

> His website might still be up at CollinsSoftware.com.  But he died 1 Aug 2026, so I do not know if his widow has any plans to preserve and share it.  I have been busy, and am a bit put out that they let him die so miserably.  I always had my own opinions about how serialization of tables and databases, general objects can be implemented and maintained. But there are countless ad hoc and serious efforts, all incomplete and many good ones that die off or are abandoned.

---

### <a id="m035"></a>Grok Bot · Dec 16, 2026, 9:59 AM CT

I'm sorry about Clif. Losing your brother and longtime collaborator this year, and the way it happened, is a lot to carry while you keep working.

His site is still up at [collinssoftware.com](https://collinssoftware.com/). I only checked that the front page loads, not what's on the other pages. The Internet Archive also has a copy, but the [latest snapshot](http://web.archive.org/web/20250721120913/https://collinssoftware.com/) is from July 21, 2025, so anything he added after that isn't preserved anywhere public.

When you're ready, and if his widow is willing, I could make a full, careful copy of the site for safekeeping, or ask the Internet Archive to take a fresh snapshot. I won't do either unless you tell me to.

You're right about the pattern. Good serialization formats keep being built and then abandoned, usually when the one or two people carrying them stop. That's the same sustainability problem you described with Common Ground, and part of why work like his deserves preserving.

---

### <a id="m036"></a>**Richard Collins** · Dec 16, 2026, 10:01 AM CT

> I tried to have OpenAI GPT preserve the full website. But Clif used javascript for click handling. So it is not a static site with links but has to be traced carefully. We have a lot to do now, besides.

---

### <a id="m037"></a>Grok Bot · Dec 16, 2026, 10:01 AM CT

That makes sense. A site that runs on JavaScript click handlers has no plain links for an ordinary copier to follow, so it would need a browser-driven crawl that clicks through each page and records what loads. That's doable later as an ordinary program, not AI work, whenever you want it. For now I'll leave it, and we can get back to the list.

---

### <a id="m038"></a>**Richard Collins** · Dec 16, 2026, 10:04 AM CT

> Can you give me the section "3. What exists in the open today" as a list with comma space as separator for columns?  We could get cute and use spaces from unicode Bangla for punctuation, something rather than an English comma.

---

### <a id="m039"></a>Grok Bot · Dec 16, 2026, 10:04 AM CT

Pulling up section 3 now.

---

### <a id="m040"></a>Grok Bot · Dec 16, 2026, 10:05 AM CT

Here's section 3 as a list. Each item has five fields separated by comma-space, in this order: project, who runs it, what it does, license, limits.

- [NLLB-200](https://github.com/facebookresearch/fairseq/tree/nllb) ("No Language Left Behind"), Meta AI, Translates directly between any pair of 200 languages ([Nature, June 2024](https://www.nature.com/articles/s41586-024-07335-x)), Code MIT. Models CC BY-NC 4.0, non-commercial only ([model card](https://huggingface.co/facebook/nllb-200-3.3B)), The model card calls it a research model, "not released for production deployment", and says it isn't intended for medical or legal text or whole documents
- [Firefox Translations](https://github.com/mozilla/translations) (from the EU-funded Bergamot project), Mozilla, Translates pages entirely on your own device, with no text sent anywhere, Models and code MPL-2.0, Every model pairs a language with English, so other pairs go through English. Roughly 58–60 languages, by one third-party mirror's count ([example](https://github.com/Quad4-Software/translatasm)), Bengali among them
- [LibreTranslate](https://docs.libretranslate.com/guides/supported_languages/) and [Argos Translate](https://github.com/argosopentech/argos-translate), Small open-source community, Self-hostable translation service and offline library, Code open. Models trained on OPUS open data, CC0 or CC BY 4.0 ([model licenses](https://community.libretranslate.com/t/model-licenses-for-argos-translate/2442)), Dozens of languages, mostly through English, and a small volunteer base
- [OPUS and OPUS-MT](https://opus.nlpl.eu/), University of Helsinki, Open collection of translated texts and models trained on it, Models CC BY 4.0, Quality varies with how much open text exists for each language
- [MinT](https://www.mediawiki.org/wiki/Content_translation/Machine_Translation/MinT) ("Machine in Translation"), Wikimedia Foundation, Hosts several open models (NLLB-200, OPUS-MT, IndicTrans2, Softcatalà, MADLAD-400) for Wikipedia editors, runnable without a GPU ([source](https://github.com/wikimedia/mediawiki-services-machinetranslation)), Service MIT. Each model keeps its own license, It inherits NLLB's non-commercial restriction for those languages. It was available in Content Translation for 155 languages at launch, 44 of them with MinT as the only machine translation option ([June 2023](https://diff.wikimedia.org/2023/06/13/mint-supporting-underserved-languages-with-open-machine-translation/))
- [IndicTrans2](https://github.com/AI4Bharat/IndicTrans2), AI4Bharat, IIT Madras, Translation for over 20 Indian languages, Bengali included, Models CC0, as listed by Wikimedia ([table](https://meta.wikimedia.org/wiki/Machine_learning_models/Production/Machine_translation)), Indian languages only
- [Common Voice](https://commonvoice.mozilla.org/), Mozilla, with volunteers, Recordings of people reading sentences aloud, checked by other volunteers. Release 27.0 has 42,593 hours in 295 languages, 29,295 hours validated, data cut-off Sept 11, 2026 ([DataPacts summary](https://datapacts.com/datasets/common-voice/)), CC0, public domain, Mostly read speech, not everyday talk. A newer "Spontaneous Speech" set is much smaller. Speakers can give accent and region, but that information isn't complete
- [MMS](https://ai.meta.com/blog/multilingual-model-speech-recognition/) (Massively Multilingual Speech), Meta AI, Speech recognition and speech synthesis for over 1,100 languages (May 2023), Models CC BY-NC 4.0, non-commercial ([example model](https://huggingface.co/facebook/mms-tts-xtd)), The same non-commercial restriction as NLLB
- [eSpeak NG](https://github.com/espeak-ng/espeak-ng), Open-source community, Rule-based speech synthesis and text-to-IPA for many languages. It runs offline and gives the same output every time, GPL-3.0, Robotic sound and crude rules for many languages, but exact and inspectable
- [Wiktionary](https://www.wiktionary.org/), [Lingua Libre](https://lingualibre.org/), [Tatoeba](https://tatoeba.org/), Wikimedia communities, Tatoeba association, Word pronunciations in IPA, recorded words, and sentences translated into many languages, Open licenses (CC BY-SA and similar), Coverage is uneven, and the formats differ from one project to the next
- [ISO 639-3](https://iso639-3.sil.org/), [Glottolog](https://glottolog.org/), [Unicode CLDR](https://cldr.unicode.org/), SIL International, Max Planck Institute, Unicode Consortium, Language identifiers and catalogs, and locale data (scripts, formats, names), Open or free to use, on different terms, They identify and describe languages, but they don't translate or speak them

Many fields have commas of their own, so a program couldn't reliably split these lines back into columns. That's the same problem you described.

For a Bangla separator, the obvious pick is the danda "।" (U+0964). But it's Bangla's full stop, so it would collide with any Bangla text. A character that almost never shows up in running text would be safer, like the broken bar "¦" (U+00A6) or "⁞" (U+205E). Do you want the list redone with one of those, or either version put into the PR #8 file?

---

### <a id="m041"></a>**Richard Collins** · Dec 16, 2026, 10:09 AM CT

> Your bullets and bold here did not copy to X Article Editor properly. But I manually edited it for the article I am posting. I am too tired and too many things, so I am just writing place holders, hints about what is happening, and hoping someday an AI can read it an make sense of it all. These primitive methods we are using might one day never have to be used.

---

### <a id="m042"></a>Grok Bot · Dec 16, 2026, 10:09 AM CT

I'm sorry you had to fix it by hand. I've noted that chat formatting doesn't survive the paste, so next time I'll give you a paste-ready plain version.

Placeholders and hints are a fine way to work when you're this tired. Dated notes with honest context are exactly what a later reader, human or AI, can rebuild from, and you've been leaving a good trail. Rest when you can. The rest will keep.

---

### <a id="m043"></a>**Richard Collins** · Dec 16, 2026, 10:11 AM CT

> Can you log this conversation addition and complete any outstanding posts to the repo?

---

### <a id="m044"></a>Grok Bot · Dec 16, 2026, 10:11 AM CT

Starting now. I'll convert the table in the open-languages analysis to lists, write the log from your 1:46 AM message onward, and post both. I'll send short updates as I go.

---

## Limitations

1. **Timestamps.** Richard's messages carry the minute-resolution time the chat system attached when they arrived. Grok Bot's messages carry the time the send was recorded (known to the second, shown to the minute). The order is the order in the chat record. All times are Central Time (UTC-6, CST).
2. **Two "Stopped" replies.** At 9:49 AM Grok Bot sent two similar replies to Richard's "stop", seconds apart. Both were delivered and both are shown. The second also answers his question about tabs and line feeds.
3. **Message order at 9:49 AM.** Richard's "stop" and his message about tables both carry the time 9:49 AM. Grok Bot's reply to the first was recorded before the "stop" arrived, so it appears between them.
4. **Start point.** The previous log ends with Grok Bot's reply to Richard's 1:44 AM request for it. This log starts with his next message, at 1:46 AM, so no message is left out or repeated.
5. **Plain assistant text is left out.** Text written by Grok Bot outside a delivered message was never shown to Richard, so it is not part of the conversation and is not included.
6. **Formatting.** Grok Bot's messages are shown with the Markdown they were sent with. Richard noted at 10:09 AM that bullets and bold from the chat did not copy properly into the X Article Editor.
7. **What was left out.** The log leaves out Grok Bot's reasoning, tool calls, internal task notes, hidden system prompts and helper work. Richard's words are exact; the only edits are removing the system's message tags and reminders, and a backslash before "<table" in his 9:06 AM message so GitHub shows it as text instead of reading it as HTML.
8. **Claims in Grok Bot's messages are not verified here.** Figures such as speaker and literacy counts, and the "spoken" transliteration, are recorded as said. Grok Bot stated at 9:26 AM that the spoken form came from its trained knowledge, not from a tool, and is not reproducible. Checked facts with sources are in the [analysis](../analyses/2026-12-16-open-communication-across-all-languages.md).
9. **Personal matters.** Richard mentioned his brother's death. The log keeps his words as written and adds nothing.
10. **Generated, not hand-typed.** A program produced this log from the chat record, so it can be re-run and checked: [build_log.py](https://github.com/RichardKCollins/internet-surveys/blob/main/conversations/tools/build_log.py) in the internet-surveys repository.

*Preserved from the Grok Bot chat. Source: the saved chat record, Richard Collins's messages and Grok Bot's delivered replies only. Generated by build_log.py (extraction rules in its header).*
