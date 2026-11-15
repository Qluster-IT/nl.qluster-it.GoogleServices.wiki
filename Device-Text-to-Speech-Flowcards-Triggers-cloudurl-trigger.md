[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Triggers](Device-Text-to-Speech-Flowcards-Triggers)

# Url triggered

Passes the generated speech URL to a Flow.

## Inputs

No additional inputs. Select the device instance for this card.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.
- **Duration** (`duration`): Audio duration in milliseconds, not confirmed playback.

Generated audio is served from Homey over the local network. Pass Url to a player; the app does not play it.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use this trigger in the receiving Flow and run a speech action with Text `Dinner is ready.`. Insert its **Url** token in the player’s URL input; expect the player to speak the sentence.

[Device setup](Device-Text-to-Speech) · [Triggers](Device-Text-to-Speech-Flowcards-Triggers) · [Troubleshooting](Troubleshooting)
