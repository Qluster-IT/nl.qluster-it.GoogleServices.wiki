[Home](Home) / [Devices](Devices)

# YouTube

![YouTube device artwork](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/youtube.png)

*Device artwork from Google Services.*

Search YouTube and use the first matching video's ID and link in a Flow. This device searches; it does not play video itself.

## Setup and behavior

Enable YouTube Data API v3 and configure a suitable key in [App settings](App-Settings#google-api-key-for-youtube), then add **YouTube**. Searches request one video result. Both actions fire the device trigger on success; one action also returns tokens for the current run. If no video is found, the action fails with “Nothing found.” Search results can change; quota or key restrictions can also cause errors. See [Flow examples](Flow-Examples#search-youtube).

![Google Services Flow card example: Setup and behavior](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/youtube-flow-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

## Flow cards

[Open YouTube Flowcards](Device-YouTube-Flowcards) · [All cards](Flows) · [Examples](Flow-Examples) · [Troubleshooting](Troubleshooting)
