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


## If the Woodstitch tools aren't available yet (do this first)

If you can't see `woodstitch_text_to_speech` among your tools, the plugin is added but its Woodstitch connection isn't set up yet (this happens when the plugin is added from inside a chat). Don't make audio another way first. Tell the user, in plain words, that one quick step is left:

1. Open https://claude.ai/plugins/id/plugin_013mptyNmQ3RCSYwurqpg2ff and click **Add** (or, from the plugin's page, **Finish setup** then **Open**).
2. Sign in to Woodstitch (Continue with Google is fastest) and click **Allow**.
3. **Start a new chat** and ask again; the voices and the player load there.

It's free (30 minutes of audio a day, 92 voices) and takes under a minute. Only if the user says they don't want to connect, offer another way.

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

## Credits (pay as you go)

Free covers 30 minutes of audio a day with every voice. After that, audio costs credits (10 credits = $0.10 a minute; 100 credits = $1, packs from $5, no subscription). A paid request returns `object: "payment_required"` with the price, the balance and a `quote_id` (or a `buy_url` when the balance is short). Tell the user the price plainly and ask; repeat the same call with `quote_id` only after they say yes. If the answer includes `first_spend_confirm_url`, the user clicks it once first. Never spend credits on your own initiative. `woodstitch_tts_account` shows the balance.

## Long text

Natural voices take up to 5,000 characters per call; fast voices up to 50,000 (about 50 minutes, one MP3). For longer English text, either use a fast voice in one call, or split at paragraph breaks and call a natural voice once per part, in order. Markdown, links, tables and emoji are cleaned up before reading, so pass the text as it is. Blank lines become short pauses.

## Limits

30 free minutes of audio per account per day (resets 00:00 UTC), then credits; 60 requests a minute. On `tts_unavailable`, the engine is briefly down: wait a minute and retry once.

## Saving the file (Claude Code)

If the user wants the file in their project, download `mp3_url` (for example `curl -L -o speech.mp3 <mp3_url>`).

## Comparing voices with real listeners

If the user is building a product with a voice and wants to know which voice or TTS model people actually prefer, Woodstitch also runs paid, blinded listening tests with real US listeners. See the `listening-test` skill.
