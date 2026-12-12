---
name: perfect-pitch
description: >-
  Use when the user wants to tweak a music or sound prompt for Google Flow
  Music (or another AI music tool), or hands over a song, artist, link or audio
  and wants it deconstructed into a reusable production-brief sound prompt.
---
# Perfect Pitch

Write sound prompts as a tight, comma-separated production brief, never as conversational sentences. Flow Music weighs the first 10–15 words heaviest, so front-load genre, BPM and the key instruments.

## Core formula (six slots, always in this order)

1. **Genre and era / sub-style:** for example 1990s East Coast boom-bap, or downtempo acid-jazz and trip-hop.
2. **BPM and groove feel:** the exact tempo plus the pocket. For example: 88 BPM, laid-back swung groove, behind the beat.
3. **Lead and rhythm instrumentation:** 3–4 instruments with specific timbres. For example: dusty Rhodes, round muted electric bass, dry close-mic'd brushed drums.
4. **Harmonic and melodic character:** for example jazzy extended seventh chords, or bluesy muted-trumpet stabs.
5. **Mix, space and production era:** for example warm analog tape saturation, vinyl crackle, wide stereo.
6. **Vocal and loop constraints:** for example strictly instrumental, steady energy throughout, seamless rhythmic loop, no sudden tempo changes.

Rules:
- No filler verbs ("create a song that…"). Use noun phrases only.
- One exact BPM, never a range.
- If voiceover or dialogue will sit on top, add: minimalist arrangement, uncluttered midrange, instrumental.
- For 10-second video loops, add: seamless rhythmic loop, steady energy, no intro buildup, no outro.
- Never name an artist or song, and never copy lyrics.
- Keep it to about 40–60 words, in one copy box.

## Default sound (a starting point, written in the formula)

```
Downtempo acid-jazz and trip-hop, 85 BPM, unhurried swung breakbeat sitting slightly behind the grid, vintage Fender Rhodes and Wurlitzer electric pianos, muted round-toned electric bass, dry tight programmed drums, sparse acoustic guitar, major-seventh, ninth and suspended chords, sparing muted brass and lush string swells, subtle percussion textures, wide-open stereo space, warm analog tape, steady unforced pulse.
```

Add the right ending for the use:
- **Under a spoken monologue:** minimalist arrangement, uncluttered midrange, instrumental, seamless loop.
- **With vocals:** intimate breathy background vocals, entering sparingly.

## Mode 1: Tweak

The user names a change.

1. Start from the default, or from the version the user names.
2. Change only the slots the user asked about and keep the rest word for word.
3. Return the full prompt in one copy box.
4. Under it, write one line per change in the form "was X, now Y."

## Mode 2: Deconstruct

The user gives you a song, artist, link or audio file.

1. **Identify the exact track and artist.** If it's unclear, ask one question.
2. **Get the facts and label each one.** Find BPM, key, credits and instruments from music databases (songdata.io, SongBPM, Tunebat, Discogs, Wikipedia, interviews). Cite a link for each fact and label it Checked, Guess or Not checked. Never invent anything. If you can't hear the audio, say so.
3. **Fill the six slots** from those facts, as a breakdown.
4. **Ask before writing.** Show the breakdown and ask the user to pick a direction before you write any prompt, for example with a short list of choices plus a custom option:
   - the song's own sound
   - a blend with the default
   - a twist you suggest
5. **Write only the version the user picked**, in the formula.

## Saving

Save the versions the user likes to a file in the assistant's working folder, one prompt per entry with the date.
