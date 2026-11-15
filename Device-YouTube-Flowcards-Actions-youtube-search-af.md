[Home](Home) / [Devices](Devices) / [YouTube](Device-YouTube) / [Flowcards](Device-YouTube-Flowcards) / [Actions](Device-YouTube-Flowcards-Actions)

# Search Text (with tokens)

Finds the first matching video and returns its details.

## Inputs

- **Text** (`text`): The text to speak or search.

## Outputs and behavior

- **YouTube ID** (`id`): ID of the first matching video.
- **YouTube link** (`link`): Link to the first matching video.
- **Searched text** (`text`): Input text.

The first video result is used. Search failures or no result fail the action; YouTube results can change.

## Example

Follow [Search YouTube](Flow-Examples#search-youtube). Search for `Homey smart home`; the first matching video fires the YouTube trigger and **YouTube link** can be connected to a notification. The result may vary.

[Device setup](Device-YouTube) · [Actions](Device-YouTube-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
