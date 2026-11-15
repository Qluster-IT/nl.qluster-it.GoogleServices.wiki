[Home](Home) / [Devices](Devices) / [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) / [Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) / [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions)

# Start saying Text slow speed

Generates a slow speech URL and triggers the URL Flow.

## Inputs

- **Text** (`text`): The text to speak or search.

## Outputs and behavior

This card has no output tokens of its own.

Text is limited to 200 characters before and after expression decoding. The generated URL points to Google; a compatible player must fetch it.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use Text `Dinner is ready.`. Run the Flow. The URL route should play the sentence on the selected speaker.

[Device setup](Device-Text-to-Speech-Non-Cloud) · [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
