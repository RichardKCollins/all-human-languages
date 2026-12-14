# All Human Languages

*A project of The Internet Foundation. A plan and a hope, not a commitment.*

Open data, programs and archives to make **every human language readable and speakable by every person**, starting with sound.

Most of the world's 8.3 billion people, and most Internet users, cannot read most of the world's scripts. This project converts each script to **the sounds of its own language** (not to English), and works toward a **small universal set of sound symbols** that anyone can learn quickly, with ways to practice listening, transcribing and speaking the **Sounds of All Human Languages**.

Topic page with background and articles: https://richardcollins.org/topics/all-human-languages/

## Layers

Every text is kept in parallel layers, so nothing is lost and every conversion can be checked:

1. **Original script** (for example Bangla: সাংবিধানিক নাম)
2. **Exact letters**, a reversible transliteration (sāmbidhānika nāma)
3. **Pronunciation** in the language's own sounds, in IPA (ʃˈaŋbidʰˌanik nˈam)
4. **Universal core symbols**, to be designed
5. **Audio**, synthesized now and recorded by people later

## Repository layout

| Folder | Contents |
|---|---|
| `data/` | Open tables: letters to sounds for each script, and sound inventories |
| `tools/` | Small converters and checkers, as ordinary programs that log uncertain cases for human review |
| `samples/` | Test texts with every layer, starting with `samples/bn/` (Bangla) |
| `archive/` | Index of Richard Collins' articles and AI conversations on these topics |

## First sample

`samples/bn/` holds the opening of the Bangla Wikipedia article on China, with an exact transliteration (ICU), a pronunciation (espeak-ng 1.52, IPA) and an audio file of espeak-ng reading it.

## Principles

- Open data and open code, readable by anyone, without logins.
- Lossless: the original is always kept alongside every conversion.
- Efficient: use AI to understand problems, then automate routine work as ordinary programs. Programs stop and ask a human on genuinely ambiguous cases.
- Every human language, not only the largest.

## Collaboration

Plans are tracked as Issues. Comments are open to collaborators for now.

## License

Code (`tools/`) is under the MIT License (`LICENSE`). Text, data, samples and archives are under Creative Commons Attribution 4.0 International (`LICENSE-CC-BY-4.0.txt`). The Bangla sample text comes from Bangla Wikipedia, which is under CC BY-SA 4.0.
