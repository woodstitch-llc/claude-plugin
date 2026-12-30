---
name: text-to-speech
description: Free text to speech through Woodstitch. Use when the user wants text read aloud or turned into audio - "read this aloud", "say this", "text to speech", "TTS", "make an MP3", "voiceover", "narrate this", "turn this into audio", a podcast or audiobook draft, or sample audio for an app or demo. Returns a link to play and download an MP3; in Claude Code the MP3 can also be saved into the project.
---

# Free text to speech on Woodstitch

`woodstitch_text_to_speech(text, voice="af_heart", speed=1.0)` turns text into natural speech and returns:

- `player_url`: a page where the user plays the audio and downloads the MP3. Give the user this link.
- `mp3_url`: the MP3 file itself.
- `duration_s` and `free_remaining_today_s`.

Free, with no payment. Links last 30 days. The first call asks the user to connect a Woodstitch account (sign in with Google or an emailed link, then Allow).

## Voices

`woodstitch_list_tts_voices` lists them with a short description. English only:

- American female: `af_heart` (default, warm and natural), `af_bella` (bright, expressive), `af_nicole` (soft, close-mic), `af_sarah`, `af_kore`, `af_aoede`
- American male: `am_michael` (steady, friendly), `am_fenrir` (deep), `am_puck` (upbeat)
- British: `bf_emma` (female, polished), `bm_george` (male, classic narrator), `bm_fable` (male, storyteller)

If the user doesn't pick, use `af_heart`. If they ask for "a man", "British" or a mood, choose the closest voice and say which one you used. `speed` runs from 0.5 to 2.0.

## Long text

Up to 50,000 characters per call (about 50 minutes of audio), returned as one MP3. Only split text longer than that, at paragraph breaks, calling once per part in order. Markdown, links, tables and emoji are cleaned up before reading, so pass the text as it is. Blank lines become short pauses.

Write the text the way it should be spoken: spell out symbols and abbreviations that would be read wrongly ("$5" is fine, but "e.g." reads better as "for example"), and drop markdown, URLs and code unless the user wants them read.

## Limits

30 free minutes of audio per account per day (resets 00:00 UTC) and 20 requests a minute. On `daily_limit`, tell the user when it resets. On `tts_unavailable`, the engine is briefly down: wait a minute and retry once.

## Saving the file (Claude Code)

If the user wants the file in their project, download `mp3_url` (for example `curl -L -o speech.mp3 <mp3_url>`).

## Comparing voices with real listeners

If the user is building a product with a voice and wants to know which voice or TTS model people actually prefer, Woodstitch also runs paid, blinded listening tests with real US listeners. See the `listening-test` skill.
