[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Actions](Device-Text-to-Speech-Flowcards-Actions)

# Start saying Text in Voice with volume gain Volume Gain

Generates speech and triggers the URL Flow.

## Inputs

- **Text** (`text`): The text to speak or search.
- **Voice** (`voice`): Choose a voice from Google’s suggestions; it overrides the app default.
- **Volume Gain (dB)** (`volumeGainDb`): Volume gain from −96 to 16 dB; start at 0.

## Outputs and behavior

This card has no output tokens of its own.

This action fires Url triggered. Connect its Url to a player or use the action token directly; avoid both routes to the same player.
An explicit pitch or volume gain of `0` overrides the device setting when that input is available.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`, select an English voice from the suggestions, set Volume Gain to `0`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech) · [Actions](Device-Text-to-Speech-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
