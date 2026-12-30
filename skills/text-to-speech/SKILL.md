---
name: text-to-speech
description: Free text to speech through Woodstitch. Use when the user wants text read aloud or turned into audio - "read this aloud", "say this", "text to speech", "TTS", "make an MP3", "voiceover", "narrate this", "turn this into audio", a podcast or audiobook draft, or sample audio for an app or demo. Returns a link to play and download an MP3; in Claude Code the MP3 can also be saved into the project.
---

# Free text to speech on Woodstitch

`woodstitch_text_to_speech(text, voice="", speed=1.0)` turns text into natural speech and returns:

- `player_url`: a page where the user plays the audio and downloads the MP3. Give the user this link.
- `mp3_url`: the MP3 file itself.
- `duration_s` and `free_remaining_today_s`.

Free, with no payment. Links last 30 days. The first call asks the user to connect a Woodstitch account (sign in with Google or an emailed link, then Allow).

## Voices

`woodstitch_list_tts_voices` lists all 42 with language, accent, gender and a short description.

**Natural English voices** (most lifelike; up to 5,000 characters per call):
`natural_june` (American female, clear; the default), `natural_heart` (American female, warm), `natural_bella` (American female, bright), `natural_michael` (American male, friendly), `natural_fenrir` (American male, deep), `natural_emma` (British female, polished), `natural_george` (British male, classic narrator).

**Fast voices** (up to 50,000 characters per call, one MP3), in 8 languages:
- English: `af_heart`, `af_bella`, `af_nicole`, `af_sarah`, `af_kore`, `af_aoede`, `am_michael`, `am_fenrir`, `am_puck` (American); `bf_emma`, `bm_george`, `bm_fable` (British)
- Spanish: `ef_dora`, `em_alex`, `em_santa` · French: `ff_siwis` · Italian: `if_sara`, `im_nicola`
- Brazilian Portuguese: `pf_dora`, `pm_alex`, `pm_santa` · Hindi: `hf_alpha`, `hf_beta`, `hm_omega`, `hm_psi`
- Japanese: `jf_alpha`, `jf_gongitsune`, `jf_nezumi`, `jf_tebukuro`, `jm_kumo`
- Mandarin: `zf_xiaobei`, `zf_xiaoxiao`, `zf_xiaoyi`, `zm_yunjian`, `zm_yunxia`, `zm_yunyang`

Leave `voice` empty unless the user asks for something: English text up to 5,000 characters then gets `natural_june`, longer text gets `af_heart`. For text in another language, pass a voice of that language. If they ask for "a man", "British" or a mood, choose the closest voice and say which one you used. `speed` runs from 0.5 to 2.0.

## Long text

Natural voices take up to 5,000 characters per call; fast voices up to 50,000 (about 50 minutes, one MP3). For longer English text, either use a fast voice in one call, or split at paragraph breaks and call a natural voice once per part, in order. Markdown, links, tables and emoji are cleaned up before reading, so pass the text as it is. Blank lines become short pauses.

## Limits

30 free minutes of audio per account per day (resets 00:00 UTC) and 60 requests a minute. On `daily_limit`, tell the user when it resets. On `tts_unavailable`, the engine is briefly down: wait a minute and retry once.

## Saving the file (Claude Code)

If the user wants the file in their project, download `mp3_url` (for example `curl -L -o speech.mp3 <mp3_url>`).

## Comparing voices with real listeners

If the user is building a product with a voice and wants to know which voice or TTS model people actually prefer, Woodstitch also runs paid, blinded listening tests with real US listeners. See the `listening-test` skill.
