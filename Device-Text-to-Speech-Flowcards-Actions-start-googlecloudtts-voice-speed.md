[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Actions](Device-Text-to-Speech-Flowcards-Actions)

# Start saying Text in Voice speed Speed

Generates speech and triggers the URL Flow.

## Inputs

- **Text** (`text`): The text to speak or search.
- **Voice** (`voice`): Choose a voice from Google’s suggestions; it overrides the app default.
- **Speed** (`speakingRate`): Speech speed from 0.25 to 4; 1 is normal.

## Outputs and behavior

This card has no output tokens of its own.

This action fires Url triggered. Connect its Url to a player or use the action token directly; avoid both routes to the same player.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`, select an English voice from the suggestions, set Speed to `1`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech) · [Actions](Device-Text-to-Speech-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
