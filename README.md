# double-star-skills

Three skills for Grok, by Darin R. McClure. Skills only: no MCP server, no scripts, no network calls.

**Status: draft for the author's review. Not published.**

## Skills

### Munger This (`skills/munger-this`)

Traces anything you share (a link, screenshot, quote, post, PDF, file or bare claim) back to its original source, works out who gains and who loses if people believe it, fact-checks the key claims, and returns short, phone-readable highlights with the bottom line first. Claims are labeled Checked, Guess, Not checked or False, and each answer ends with a one-line search log.

**Trigger:** say "Munger This" about the thing you share, for example "Munger This: <link>".

### Perfect Pitch (`skills/perfect-pitch`)

Writes music and sound prompts as a tight, comma-separated production brief in six fixed slots (genre, BPM, instruments, harmony, mix, vocal and loop constraints), for Google Flow Music or another AI music tool. It has two modes: tweak an existing prompt, changing only what you asked for, or deconstruct a song, artist, link or audio file into a brief, with each fact sourced and labeled.

**Trigger:** ask to tweak a music or sound prompt, or share a song, artist, link or audio and ask for a production-brief sound prompt.

### Two Rounds, Then Ask (`skills/two-rounds-then-ask`)

Caps any back-and-forth with someone else (a person, another bot, a business, a phone call or email thread) at two rounds. Round 1 makes the ask with concrete options, round 2 makes one adjusted proposal, and if it still isn't settled the bot stops and brings the owner the open question with 2–3 options, a recommendation and a one-line reason. A clear "no" or a rude, hostile or confusing reply ends it after one round, and every outgoing message under the owner's name still needs their approval.

**Trigger:** whenever a bot is negotiating or settling a plan, price, time or answer with someone else.

## Install

Once listed, open double-star-skills in the Grok plugin marketplace and choose to add it. To try it before listing, point your Grok plugin settings at this folder or at its repository, https://github.com/darinrmcclure/double-star-skills, following the plugin documentation for your app. These skills make no network calls and need no accounts or credentials.

## Layout

- `.grok-plugin/plugin.json`: the plugin manifest
- `skills/munger-this/SKILL.md`
- `skills/perfect-pitch/SKILL.md`
- `skills/two-rounds-then-ask/SKILL.md`
- `assets/logo.svg`: the logo
- `assets/logo-512.png`: the logo as a 512×512 PNG
- `LICENSE`: MIT License

## Author

Darin R. McClure

## License

MIT License. See `LICENSE`.
