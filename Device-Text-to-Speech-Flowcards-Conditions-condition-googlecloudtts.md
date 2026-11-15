[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Conditions](Device-Text-to-Speech-Flowcards-Conditions)

# Get URL for saying Text

Generates a URL and updates device values without triggering playback.

## Inputs

- **Text** (`text`): The text to speak or search.

## Outputs and behavior

No card output tokens. The condition succeeds after its operation; device values may be used by later cards.

The generated URL and duration are stored on the device. This condition does not fire Url triggered or play audio.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`. Run the Flow. The device URL and duration update; use the URL in a later player action.

[Device setup](Device-Text-to-Speech) · [Conditions](Device-Text-to-Speech-Flowcards-Conditions) · [Troubleshooting](Troubleshooting)
