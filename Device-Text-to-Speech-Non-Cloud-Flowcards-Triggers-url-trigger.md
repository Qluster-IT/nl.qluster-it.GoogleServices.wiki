[Home](Home) / [Devices](Devices) / [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) / [Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) / [Triggers](Device-Text-to-Speech-Non-Cloud-Flowcards-Triggers)

# Url triggered

Passes the generated speech URL to a Flow.

## Inputs

No additional inputs. Select the device instance for this card.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.

Text is limited to 200 characters before and after expression decoding. The generated URL points to Google; a compatible player must fetch it.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use this trigger in the receiving Flow and run a speech action with Text `Dinner is ready.`. Insert its **Url** token in the player’s URL input; expect the player to speak the sentence.

[Device setup](Device-Text-to-Speech-Non-Cloud) · [Triggers](Device-Text-to-Speech-Non-Cloud-Flowcards-Triggers) · [Troubleshooting](Troubleshooting)
