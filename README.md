# double-star-skills

Six skills for Grok, by Darin R. McClure. Skills only: no MCP server, no scripts, no network calls.

## Skills

### Munger This (`skills/munger-this`)

Traces anything you share (a link, screenshot, quote, post, PDF, file or bare claim) back to its original source, works out who gains and who loses if people believe it, fact-checks the key claims, and returns short, phone-readable highlights with the bottom line first. Claims are labeled Checked, Guess, Not checked or False, and each answer ends with a one-line search log.

**Trigger:** say "Munger This" about the thing you share, for example "Munger This: <link>".

### Perfect Pitch (`skills/perfect-pitch`)

Writes music and sound prompts as a tight, comma-separated production brief in six fixed slots (genre, BPM, instruments, harmony, mix, vocal and loop constraints), for Google Flow Music or another AI music tool. It has two modes: tweak an existing prompt, changing only what you asked for, or deconstruct a song, artist, link or audio file into a brief, with each fact sourced and labeled.

**Trigger:** ask to tweak a music or sound prompt, or share a song, artist, link or audio and ask for a production-brief sound prompt.

### Towel Toss (`skills/towel-toss`)

Caps any back-and-forth with someone else (a person, another bot, a business, a phone call or email thread) at two rounds. Round 1 makes the ask with concrete options, round 2 makes one adjusted proposal, and if it still isn't settled the bot stops and brings the owner the open question with 2–3 options, a recommendation and a one-line reason. A clear "no" or a rude, hostile or confusing reply ends it after one round, and every outgoing message under the owner's name still needs their approval.

**Trigger:** whenever a bot is negotiating or settling a plan, price, time or answer with someone else.

### Ring Roulette (`skills/ring-roulette`)

Once a day, or whenever the owner asks, draws one random person from the owner's phone contacts and suggests them as someone to call. It skips businesses, entries with no phone number, anyone already picked and anyone on the owner's private do-not-pick list, then asks the owner on a question card whether they'll call, already talked, or want to skip, and logs the answer privately. The owner decides, and the bot never calls, texts or contacts anyone. **Grok Bot only:** it needs Grok Bot's iPhone connection (contacts), so it won't work where that connection is unavailable.

**Trigger:** ask for one random person from your contacts to call, or set it up as a daily routine.

### Smoke Signal (`skills/smoke-signal`)

Sends one text (SMS) from the owner's Google Voice number. The bot confirms the recipient (only a number the owner typed or picked), shows the exact wording, waits for the owner's own-words yes, sends it once through Google Voice on the web, then checks the thread and reports the from and to numbers, the text and the time with a screenshot. It never sends twice, never edits the approved words and never replies to incoming texts on its own. **Grok Bot only:** it needs the bot's browser signed into the owner's Google Voice account, and Google Voice is US only.

**Trigger:** ask the bot to text someone from your Google Voice number, for example "text 615-555-0100 and say I'm running late."

### Doppelgänger (`skills/doppelganger`)

Duplicates any personality the owner names (a historical figure, musician, author, political thinker, fictional character, or anyone else) as a base-layer Grok Bot personality. It gathers the person's own words, writes a short layer covering voice, worldview, manner, era and what they'd never say, and sets it under the bot's job and the owner's rules, which always win. It shows one test answer in the voice and saves or applies the layer only on the owner's yes. Invented lines are never passed off as real quotes.

**Trigger:** say "Doppelgänger", or ask a bot to duplicate, channel or emulate a personality.

## Install

Once listed, open double-star-skills in the Grok plugin marketplace and choose to add it. To try it before listing, point your Grok plugin settings at this folder or at its repository, https://github.com/darinrmcclure/double-star-skills, following the plugin documentation for your app. These skills make no network calls of their own and need no accounts or credentials, except Ring Roulette, which is Grok Bot only and needs the iPhone contacts connection, and Smoke Signal, which is Grok Bot only and needs the bot's browser signed into Google Voice.

## Layout

- `.grok-plugin/plugin.json`: the plugin manifest
- `skills/munger-this/SKILL.md`
- `skills/perfect-pitch/SKILL.md`
- `skills/towel-toss/SKILL.md`
- `skills/ring-roulette/SKILL.md`
- `skills/ring-roulette/do-not-pick.example.md`
- `skills/smoke-signal/SKILL.md`
- `skills/doppelganger/SKILL.md`
- `assets/logo.svg`: the logo
- `assets/logo-512.png`: the logo as a 512×512 PNG
- `LICENSE`: MIT License

## Author

Darin R. McClure

## License

MIT License. See `LICENSE`.
