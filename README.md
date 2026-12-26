# Museum of Maybe

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

A bilingual (English and Persian) browser game about inventing whimsical objects for three little challenges. A Pollinations text model plays the museum curator: it scores each submission on brief fit, wonder and clarity, explains each score, offers a suggestion and highlights a quote only when it appears verbatim in the player's idea. The verdict is subjective and may vary. The offline example is clearly marked as prewritten and is never represented as a live response.

## Play

Open the published site, connect your own Pollinations account and provide an invention name and description. Each live judgment sends the text, challenge, and instruction to Pollinations and its model provider. A request can incur a charge even if it fails. Scores and names remain in the current page session only. Do not enter sensitive data. The default `openai/gpt-5.4-nano` was listed as `paid_only: false` at the time of development and supports Quest credit. Availability and pricing can change.

## Run locally

Serve this folder with `python3 -m http.server` and open localhost. Pollinations sign-in requires an allowed browser origin and network access. No key is included in this repository; the official Pollinations Connect component handles sign-in and the player pays from their own balance.

## License

MIT for the application; Vazirmatn is licensed under the SIL Open Font License, included in FONT-LICENSE.txt.
