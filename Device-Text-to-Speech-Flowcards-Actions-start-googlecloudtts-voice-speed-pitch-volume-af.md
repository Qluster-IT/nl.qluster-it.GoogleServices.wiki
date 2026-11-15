[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Actions](Device-Text-to-Speech-Flowcards-Actions)

# Start saying Text in Voice speed Speed pitch Pitch with volume gain Volume Gain (with tokens)

Generates speech and triggers the URL Flow; also returns tokens.

## Inputs

- **Text** (`text`): The text to speak or search.
- **Voice** (`voice`): Choose a voice from Google’s suggestions; it overrides the app default.
- **Speed** (`speakingRate`): Speech speed from 0.25 to 4; 1 is normal.
- **Pitch** (`pitch`): Pitch from −20 to 20 semitones.
- **Volume Gain (dB)** (`volumeGainDb`): Volume gain from −96 to 16 dB; start at 0.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.
- **Duration** (`duration`): Audio duration in milliseconds, not confirmed playback.

This action fires Url triggered. Connect its Url to a player or use the action token directly; avoid both routes to the same player.
A zero pitch or gain falls back to the device setting in the current implementation; set the device value to zero too if needed.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`, select an English voice from the suggestions, set Speed to `1`, set Pitch to `0` and the device pitch to `0`, set Volume Gain to `0` and the device gain to `0`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech) · [Actions](Device-Text-to-Speech-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
