[Home](Home) / [Devices](Devices) / [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) / [Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) / [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions)

# Start saying Text slow speed (with tokens)

Generates a slow speech URL and returns tokens.

## Inputs

- **Text** (`text`): The text to speak or search.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.

Text is limited to 200 characters before and after expression decoding. The generated URL points to Google; a compatible player must fetch it.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech-Non-Cloud) · [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
