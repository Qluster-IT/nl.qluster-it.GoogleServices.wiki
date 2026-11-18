[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Actions](Device-Text-to-Speech-Flowcards-Actions)

# Start saying Text in Voice speed Speed pitch Pitch (with tokens)

Generates speech and triggers the URL Flow; also returns tokens.

## Inputs

- **Text** (`text`): The text to speak.
- **Voice** (`voice`): Choose a voice from Google’s suggestions; it overrides the app default.
- **Speed** (`speakingRate`): Speech speed from 0.25 to 4; 1 is normal.
- **Pitch** (`pitch`): Pitch from −20 to 20 semitones.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): The text after supported BLL expressions are evaluated.
- **Duration** (`duration`): Audio duration in milliseconds, not confirmed playback.

This action fires Url triggered. Connect its Url to a player or use the action token directly; avoid both routes to the same player.
Zero pitch falls back to the device's pitch. Set the device pitch to zero if you want no adjustment.

## Example

Use Text `Dinner is ready.`, select an English voice, set Speed to `1` and set both the card and device pitch to `0`. In the [announcement example](Flow-Examples#play-an-announcement), pass this action's **Url** to the speaker's URL field.

[Device setup](Device-Text-to-Speech) · [Actions](Device-Text-to-Speech-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
