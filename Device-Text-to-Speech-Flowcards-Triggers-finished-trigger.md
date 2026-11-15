[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Triggers](Device-Text-to-Speech-Flowcards-Triggers)

# Finished

Scheduled completion event; see the current limitation.

## Inputs

No additional inputs. Select the device instance for this card.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.
- **Duration** (`duration`): Audio duration in milliseconds, not confirmed playback.

The timer is based on duration and delay, not player feedback. The current trigger listener checks an ID not supplied by the trigger, so this event may not match; do not rely on it for safety or sequencing.

## Example

Set up the [announcement route](Flow-Examples#play-an-announcement) first. Use this trigger in the receiving Flow and run a speech action with Text `Dinner is ready.`. Because of the listener limitation above, do not assume this trigger will fire.

[Device setup](Device-Text-to-Speech) · [Triggers](Device-Text-to-Speech-Flowcards-Triggers) · [Troubleshooting](Troubleshooting)
