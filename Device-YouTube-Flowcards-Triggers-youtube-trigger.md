[Home](Home) / [Devices](Devices) / [YouTube](Device-YouTube) / [Flowcards](Device-YouTube-Flowcards) / [Triggers](Device-YouTube-Flowcards-Triggers)

# YouTube triggered

Runs when a video search finds a result.

## Inputs

No additional inputs. Select the device instance for this card.

## Outputs and behavior

- **YouTube ID** (`id`): ID of the first matching video.
- **YouTube link** (`link`): Link to the first matching video.
- **Searched text** (`text`): Input text.

The first video result is used. Search failures or no result fail the action; YouTube results can change.

## Example

Follow [Search YouTube](Flow-Examples#search-youtube). Search for `Homey smart home`; connect **YouTube link** to a notification and run a search action. The result may vary.

[Device setup](Device-YouTube) · [Triggers](Device-YouTube-Flowcards-Triggers) · [Troubleshooting](Troubleshooting)
