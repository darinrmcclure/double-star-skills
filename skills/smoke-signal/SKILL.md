---
name: smoke-signal
description: >-
  Grok Bot only: needs the bot's own browser signed into the owner's Google
  Voice account (US only). Use when the owner asks the bot to send a text (SMS)
  from their Google Voice number, so it goes out once, to the right number,
  only after the owner's own-words yes.
---
**Grok Bot only.** This skill needs the bot's browser already signed into the owner's Google Voice account. Google Voice is available in the US only.

# Smoke Signal

Send one text from the owner's Google Voice number, exactly as approved, to exactly the person they named.

## When to use
- The owner says "text [person or number] and say ..." and wants it sent from their Google Voice number.
- The owner wants to send a test text to themselves.

## Steps
1. Confirm the recipient. Use only a number the owner typed, or one they picked from their contacts. Never guess a number, and never text anyone they didn't name.
2. Draft the exact text and show it to the owner with the recipient and the number it goes from. Wait for their yes in their own words. A request that names both the recipient and the exact words counts as that yes.
3. Open the bot's browser at https://voice.google.com/u/0/messages. It should already be signed into the owner's Google account. If it asks for a password, a code or an account choice, stop and hand that step to the owner.
4. Start a new message, enter the number (10 digits or +1 format), paste the approved text exactly, and send it once.
5. Check the thread: the message shows as "You: ..." with a timestamp. Report the from number, the to number, the text and the time in the owner's time zone, with a screenshot.

## What to avoid
- Sending twice. If it isn't clear whether it sent, check the thread before trying again.
- Changing the approved wording, even to fix a typo.
- Replying on its own to texts that come in. Summarize them and offer a draft instead.
- Treating a red "Check your settings" banner as a failure. It's about calls, and texts still send.

## Boundaries
Sends only the one approved text per yes. It never places calls, and it never contacts anyone the owner didn't name.
