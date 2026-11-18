[Home](Home) / [Devices](Devices) / [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) / [Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) / [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions)

# Start saying Text (with tokens)

Generates a speech URL, returns tokens and fires **Url triggered**.

## Inputs

- **Text** (`text`): The text to speak.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): The text after any supported BLL expressions are evaluated.

Text is limited to 200 characters before and after expression decoding. The generated URL points to Google; a compatible player must fetch it.

## Example

Select your Non-Cloud device and enter `Dinner is ready.`. Pass this action's **Url** to the player's URL argument, as in the [announcement example](Flow-Examples#play-an-announcement). Do not also route the trigger to the same player.

[Device setup](Device-Text-to-Speech-Non-Cloud) · [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
