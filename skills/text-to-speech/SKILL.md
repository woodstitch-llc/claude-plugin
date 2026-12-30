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

`woodstitch_list_tts_voices` lists all 92 with language, accent, gender and a short description.

**Genre voices** (natural, 49 of them, each with a name, role and category in `woodstitch_list_tts_voices`): stories, explainers, documentary, characters, ads, faith, kids, trailers, horror, truecrime. When the user asks for a style ("a horror narrator", "a documentary voice", "a hype trailer"), pick from that category, and if they're casting, offer 2-3 to compare.

**Natural English voices** (most lifelike; up to 5,000 characters per call):
`natural_june` (American female, clear; the default), `natural_heart` (American female, warm), `natural_bella` (American female, bright), `natural_michael` (American male, friendly), `natural_fenrir` (American male, deep), `natural_emma` (British female, polished), `natural_george` (British male, classic narrator).

**Fast voices** (up to 50,000 characters per call, one MP3), in 8 languages:
- English: `af_heart`, `af_bella`, `af_nicole`, `af_sarah`, `af_kore`, `af_aoede`, `am_michael`, `am_fenrir`, `am_puck` (American); `bf_emma`, `bm_george`, `bm_fable` (British)
- Spanish: `ef_dora`, `em_alex`, `em_santa` · French: `ff_siwis` · Italian: `if_sara`, `im_nicola`
- Brazilian Portuguese: `pf_dora`, `pm_alex`, `pm_santa` · Hindi: `hf_alpha`, `hf_beta`, `hm_omega`, `hm_psi`
- Japanese: `jf_alpha`, `jf_gongitsune`, `jf_nezumi`, `jf_tebukuro`, `jm_kumo`
- Mandarin: `zf_xiaobei`, `zf_xiaoxiao`, `zf_xiaoyi`, `zm_yunjian`, `zm_yunxia`, `zm_yunyang`

Leave `voice` empty unless the user asks for something: English text up to 5,000 characters then gets `natural_june`, longer text gets `af_heart`. For text in another language, pass a voice of that language. If they ask for "a man", "British" or a mood, choose the closest voice and say which one you used. `speed` runs from 0.5 to 2.0.

## Design a custom voice

If the user wants a voice that is theirs (or none of the voices fit), use `woodstitch_design_voice` with a description of how it should sound: age, gender, tone, accent, energy, pace (e.g. "a gravelly old sea captain, slow and warm"). Pass a line from their script as `sample_text` so the previews say something relevant. It returns up to 3 options with previews (a player shows them in claude.ai). Let the user pick, ask what to call it, then `woodstitch_save_voice(draft_id, name)`. After that, pass the name as `voice`. Free: 3 designs a day (more cost 50 credits each) and 5 saved voices; `woodstitch_delete_voice` frees a slot. Never describe a real person, celebrity or existing character: those descriptions are refused.

## Clone the user's own voice

If the user wants *their own* voice, call `woodstitch_clone_my_voice`, tell them saving it costs 900 credits ($9, once), and give them `record_url`: a page where they record a short passage and a consent sentence live in the browser (about a minute), hear a preview, and press Save (they can add credits there). Only the user's own voice: never offer to clone anyone else.

## Credits (pay as you go)

Free covers 30 minutes of audio a day, every voice, 3 designs a day and 5 saved voices. Only three things cost credits (100 credits = $1, packs from $5, no subscription): audio past the free 30 minutes (10 credits a minute), saving a clone of their own voice (900, once), designs past 3 a day (50 each). A paid request returns `object: "payment_required"` with the price, the balance and a `quote_id` (or a `buy_url` when the balance is short). Tell the user the price plainly and ask; repeat the same call with `quote_id` only after they say yes. If the answer includes `first_spend_confirm_url`, the user clicks it once first. Never spend credits on your own initiative. `woodstitch_tts_account` shows the balance.

## Long text

Natural voices take up to 5,000 characters per call; fast voices up to 50,000 (about 50 minutes, one MP3). For longer English text, either use a fast voice in one call, or split at paragraph breaks and call a natural voice once per part, in order. Markdown, links, tables and emoji are cleaned up before reading, so pass the text as it is. Blank lines become short pauses.

## Limits

30 free minutes of audio per account per day (resets 00:00 UTC), then credits; 60 requests a minute. On `tts_unavailable`, the engine is briefly down: wait a minute and retry once.

## Saving the file (Claude Code)

If the user wants the file in their project, download `mp3_url` (for example `curl -L -o speech.mp3 <mp3_url>`).

## Comparing voices with real listeners

If the user is building a product with a voice and wants to know which voice or TTS model people actually prefer, Woodstitch also runs paid, blinded listening tests with real US listeners. See the `listening-test` skill.
