[Home](Home) / [Devices](Devices) / [Google Translate](Device-Google-Translate) / [Flowcards](Device-Google-Translate-Flowcards) / [Triggers](Device-Google-Translate-Flowcards-Triggers)

# Translation announced on a speaker

Runs after a Google Translate device successfully starts a direct speaker announcement, when **Run When cards for speaker announcements** is enabled in Pair, Repair or Advanced Settings. It is off by default. Failed playback does not fire this trigger.

## Inputs

No additional inputs. Select the Google Translate device.

## Outputs and behavior

| Output | Token |
| --- | --- |
| Audio URL | `url` |
| Source text | `text` |
| Translation | `translation` |
| Source language | `sourcelanguagecode` |
| Target language | `targetlanguagecode` |

The audio URL can be passed to another player Flow if you want to route playback there. Avoid routing the same successful announcement to a second player when the direct speaker action already played it.

## Example

Connect this trigger to a notification that includes **Translation**, or to another action that needs the translated text. For direct playback setup, see [Translate and announce text on a speaker](Device-Google-Translate-Flowcards-Actions-translate-and-announce).

[Device setup](Device-Google-Translate) · [Triggers](Device-Google-Translate-Flowcards-Triggers) · [Examples](Flow-Examples)
