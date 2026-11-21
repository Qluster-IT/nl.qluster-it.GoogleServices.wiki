[Home](Home) / [Devices](Devices)

# Text-to-Speech (Non-Cloud)

![Text-to-Speech (Non-Cloud) device artwork](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/googletts.png)

*Device artwork from Google Services.*

This device creates a Google-hosted speech URL without a configured Google Cloud account. It needs internet access and can either send the URL to a separate player or announce directly on a supported speaker.

## Setup and settings

Add **Text-to-Speech (Non-Cloud)**. In the device's settings choose **Language**. Pairing uses Homey's language code if available, otherwise `en-GB`; the manifest default is `en-GB`. Available choices include English, Dutch, German, French, Spanish, Italian, Swedish and Norwegian variants shown in the selector.

The normal and slow actions reject text over 200 characters, both before and after Better Logic Library text decoding. Keep messages short. A URL-trigger Flow or a token-returning action must pass **Url** to a compatible player's URL input. The token actions also fire the trigger; do not connect both paths to the same player. Unlike cloud speech the URL points to Google, not Homey's local speech server. Try the [announcement example](Flow-Examples#play-an-announcement).

You can also use **Announce text on a speaker** to play directly on a supported Google Cast, Sonos or UPnP/DLNA speaker. Select a speaker in the card or set a device default in Pair or Repair. The 200-character limit still applies. Read the [direct announcement card](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-announce-googletts) and [speaker settings](App-Settings-Speakers).

![Google Services Flow card example: Setup and settings](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/non-cloud-announcement-browser.png)

## Flow cards

[Open Text-to-Speech (Non-Cloud) Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) · [All cards](Flows) · [Examples](Flow-Examples) · [Troubleshooting](Troubleshooting)
