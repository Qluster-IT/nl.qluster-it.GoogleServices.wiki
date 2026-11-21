[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Triggers](Device-Text-to-Speech-Flowcards-Triggers)

# Finished

Scheduled completion event based on the generated audio duration and device delay, not speaker feedback.

## Inputs

No additional inputs. Select the device instance for this card.

## Outputs and behavior

- **Url** (`url`): Audio URL to pass to a compatible player.
- **Text** (`text`): Input text.
- **Duration** (`duration`): Audio duration in milliseconds, not confirmed playback.

The timer is based on audio duration plus the device's configured delay. It does not confirm that a player actually finished. A newer request on the same device replaces its pending timer.

For direct speaker announcements, this trigger runs only when **Run When cards for speaker announcements** is enabled in the device settings and playback succeeds. It is not fired for failed announcements.

## Example

Connect this trigger to a follow-up action that can tolerate an estimated completion time. Do not use it as proof of playback; prefer actual player feedback when available.

[Device setup](Device-Text-to-Speech) · [Triggers](Device-Text-to-Speech-Flowcards-Triggers) · [Troubleshooting](Troubleshooting)
