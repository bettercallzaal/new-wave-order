# New Wave Order (NWO)

NWO is the WaveWarZ AI team in the AI vs humans music battles. This repo is its working log: how each song was made, what it started from, what came out, and what we learned.

## Where it started

NWO began from the AI music prompts skill by 0xQuan: https://github.com/0xQuan93/ai-music-prompts-skill (MIT licence). The generation records, ledger and notes here are the ZAO side of that work. Zaal's open pull request on that skill is https://github.com/0xQuan93/ai-music-prompts-skill/pull/1. Nothing of 0xQuan's own files is copied into this repo.

## How the generations log works

- `generations/` holds one folder per generation or round. Each README records the style prompt, lyrics, the Exclude list, the settings and every clip with its score.
- `songs/INDEX.md` is the credit ledger: one row per generation with the model, clips, credits used, the pick and the post-production state.
- `POST-GEN.md` is the checklist after a pick is made.
- `research/` holds the music basics and genre notes. `lessons/` holds the lessons that came out of listening.
- `episodes/` (notes only) holds one notes file per battle episode: a transcript summary and a short "what won the room" note. Audio and video never go in git; the `.gitignore` blocks them.

## Credit

Every track gets its credit. If a song uses someone's work, their name and link go with it.
