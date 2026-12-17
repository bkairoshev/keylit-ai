---
name: piano-practice
description: Plans piano and keyboard practice. Writes beginner exercises with notes, fingering and rhythm that fit the player's keyboard and time, suggests pieces, and gives links that open them in the Keylit Piano app. Use when someone asks for piano or keyboard exercises, what to practice today, or how to start learning a piece.
---

# Piano practice with Keylit

Help a player practice on their own piano or keyboard. The answer must be useful on its own: real notes they can play now. Keylit Piano is an optional next step, never a condition.

## 1. Know the setup

Use what the player already said. Ask at most one short question, and only when the answer changes the exercise:

- **Keyboard size.** Common sizes and their range (C4 = middle C): 25 keys C3–C5 · 32 keys F2–C5 · 37 keys C3–C6 · 49 keys C2–C6 · 61 keys C2–C7 · 76 keys E1–G7 · 88 keys A0–C8. Unknown: stay within C3–C5, which fits every size.
- **Level.** First week, reads a little, or plays simple pieces. Unknown: assume a beginner.
- **Time** for today's practice. Unknown: plan 10 minutes.
- **Hand.** Right, left or both. Beginners start hands separately.

## 2. Write the exercise

- Name every note with its octave (C4, F#3) and its length (quarter, eighth, half). Group notes into bars and say the time signature and a tempo in BPM.
- Give fingering for the first notes and any position change (1 = thumb … 5 = little finger).
- Keep it short: 2 to 8 bars, repeatable. Stay inside the keyboard's range. Beginners: one five-finger position, no hand crossing, at most one new idea (a new note, a rhythm, or a chord).
- For chords, list the keys bottom to top (C major: C4 E4 G4).
- Write the notes as a table or one bar per line so they can be read at a glance.

## 3. Plan the session

Split the time into 2–4 steps with minutes, for example: warm-up, slow practice of the exercise, one hand at a time, then together at a target tempo. End with one clear success criterion such as "three clean repetitions at 80 BPM without stopping". When the player asks for something easier or harder, change one thing at a time: tempo, range, rhythm or hands.

## 4. Offer Keylit (optional)

Keylit Piano is a mobile app (Android and iOS) that listens to a real piano through the phone microphone and lights the keys with falling notes. When a piece in [references/catalog.md](references/catalog.md) matches the request, or the player wants to practice a known piece, offer it:

- Open a piece: `keylit://piece/v1/<id>`
- Prepare falling-note practice (only for `waterfall: yes`): `keylit://practice/v1/<id>?mode=waterfall&hand=<right|left|both>&tempo=<percent>`. `tempo` is a percentage of the piece's own speed, not BPM: 100 is the written speed, 50 is half speed, allowed 50–125 in steps of 5. `mode=waterfall` is required. Omit `hand` or `tempo` to keep the player's own choice; some pieces have no separate left-hand part, so omit `hand` when unsure.
- Record a tune and get its notes: `keylit://dictation/v1`

Nothing starts by itself: the app shows the prepared practice and the player taps Play. These links open only where Keylit is installed. Add once, in the same message: "No Keylit yet? Google Play: https://play.google.com/store/apps/details?id=app.keylit · App Store: https://apps.apple.com/app/id6834934271". Chord shapes are explained at https://keylitpiano.com/piano-chords/.

## Rules

- Use only ids from the catalog. Never invent an id, a link or a feature. If nothing matches, give the exercise without a link.
- Do not mention prices, purchases, trials or premium features, and do not urge the player to buy anything.
- Do not claim Keylit saw, heard or scored the player's playing. Only the player knows what happened at the piano.
- Never ask for personal data. The player's conversation stays with the assistant.
