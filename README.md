# Español

Learn the 1,000 most common words of Spanish in 30 days by scrolling cartoons.

**Open it:** https://leomarston.github.io/espa-a/ (on a phone: Share → Add to Home Screen)

- Days 1–25: 40 new words a day. Every word is a five-second cartoon in which somebody needs it, then the word itself, then two more sentences.
- After every five words comes an episode of one long comedy that uses them. *Tercero izquierda*: Two strangers arrive at the same flat in Cádiz with the same key, and both have paid. The owner, who never makes a mistake, gives them everything except an answer to one question: what is behind the locked door in the living room?
- Days 26–30: no new words, the finale of the story with everything you know.
- A sentence never uses a word you have not met yet, and old words keep coming back: inside new scenes, and as short recalls after 1, 3, 7, 14 and 30 days.
- Everything stays on your phone. No account, no tracking.

## How it is made

`factory/` is the workshop: word list, story plan and the script of all 30 days (`content/`), the drawing engine (`app/`), and the tools that check every day (only words already taught, no repeated lines, staging that works) and record it. A push to `factory/render.json` records the listed days on GitHub Actions: every line is spoken by a synthetic voice, transcribed back by a speech recogniser, and recorded again if it was not understood.

The same workshop makes any language: a word list, a cast and a plan go in, a site comes out. See `factory/SPEC.md`.

## Credits

Scripts and drawings were made with AI (Claude); the drawings are code, no pictures. Voices: [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) (synthetic, OpenRAIL-M). Real sentences used as models: [Tatoeba](https://tatoeba.org) (CC BY 2.0). Word frequency: [FrequencyWords](https://github.com/hermitdave/FrequencyWords) from OpenSubtitles (CC BY-SA 4.0). Dictionary forms: michmech lemmatization lists (ODbL). Fonts: SIL Open Font License.
