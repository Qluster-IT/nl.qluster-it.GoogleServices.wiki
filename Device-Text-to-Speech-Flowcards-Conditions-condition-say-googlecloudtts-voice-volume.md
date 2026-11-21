[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Conditions](Device-Text-to-Speech-Flowcards-Conditions)

# Start saying Text in Voice with volume gain Volume Gain and finish

Generates speech, triggers the URL Flow and waits for estimated completion.

## Inputs

- **Text** (`text`): The text to speak or search.
- **Voice** (`voice`): Choose a voice from Google’s suggestions; it overrides the app default.
- **Volume Gain (dB)** (`volumeGainDb`): Volume gain from −96 to 16 dB; start at 0.

## Outputs and behavior

No card output tokens. The condition succeeds after its operation; device values may be used by later cards.

The URL trigger routes the audio; the condition waits for estimated duration plus delay, not confirmed playback. A later speech request on the same device replaces the timer.
An explicit pitch or volume gain of `0` overrides the device setting when that input is available.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`, select an English voice from the suggestions, set Volume Gain to `0`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech) · [Conditions](Device-Text-to-Speech-Flowcards-Conditions) · [Troubleshooting](Troubleshooting)
