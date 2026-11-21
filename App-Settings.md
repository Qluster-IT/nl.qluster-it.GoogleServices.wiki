[Home](Home)

# App settings

In Homey, open **Apps → Google Services → Settings**. These settings apply to the whole app. Speaker groups and the Sonos announcement default are on the [Speakers tab](App-Settings-Speakers). Device settings such as speech speed and saved route endpoints are under [Devices](Devices).

![The actual Save settings button in Google Services](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/save-settings-browser.png)

## Free usage and billing

Expand **View allowances by service** to see Google's published allowance notes for basic Google TTS, Cloud Text-to-Speech, Translation, YouTube search and Maps. These notes are not a balance or spending cap; costs depend on the service, voice, billing plan, region and total project usage. Allowances and prices can change, so check the linked [current Google pricing and quota information](Getting-Started#google-cloud-setup) and monitor your Cloud project. Some APIs require a billing account, but linking one does not itself mean you will be charged.

## Google Cloud Service Account JSON

For cloud speech and translation, paste the **entire JSON key file**, not its filename or project ID. The field starts empty. Leave it empty if you do not use these features. Clearing it and saving removes the configured credentials. Keep the key private. [Create a service account and key](Getting-Started#google-cloud-setup).

## Google Cloud Default Voice

The field is labeled **Default Cloud voice**. It starts at **No default voice**. Save valid JSON, wait for the voice list, select a voice, then select **Save settings** again. The app caches the list for up to ten minutes. Some speech cards let you pick a different voice for that run. If the list fails to load, see [voice troubleshooting](Troubleshooting#voice-list-is-empty-or-voice-does-not-stick).

## Google Cloud Project (for Translate)

In **Google Cloud project ID (Translate only)**, enter the exact project ID, not its display name or project number. It starts empty. This value and the service-account JSON must both be configured to translate.

## Google API Key (for YouTube)

In **YouTube API key**, enter the key for a project with **YouTube Data API v3** enabled. It starts empty. This field is separate from the cloud JSON and the Maps key.

## Google API Key (for Maps)

In **Google Maps**, enter a dedicated **Maps API key** (empty by default). **Enable route images** and **Enable traffic colors on route images** start on. Follow [Google Maps setup](App-Settings-Maps) to choose which APIs and options you need, understand costs, and test the key.

## Test services

The settings page has separate checks for **Cloud Text-to-Speech**, **Translate**, **YouTube search**, **Routes API**, optional **address suggestions**, and optional **route images**. Save your credentials first: each check uses saved settings and sends a sample request to Google. A successful check confirms that sample request, not every voice, route, or billing tier.

![Illustration of saving credentials and testing configured Google services](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/google-service-checks.svg)

*Illustration, not a Homey screenshot: save first, run only the service checks you need, and read each result.*

Some APIs require a billing account. Linking one does not itself mean a charge, but charges can depend on usage and apply beyond relevant allowances. Check [Google's current pricing and quotas](Getting-Started#google-cloud-setup) and monitor your project's usage. The optional Maps checks make separate requests; run only the checks for APIs you enabled.

## Save and check

Select **Save settings**. **Settings saved.** confirms that Homey stored your changes, not that Google accepted a request. If one field cannot be saved, earlier changes may already be saved; read the message and retry. After saving or rotating a credential, run its service check or try the relevant [first Flow](Flow-Examples) or [Maps example](Maps-Examples). Don't share keys, device locations or generated speech URLs when reporting a problem, including in screenshots. Crop out sensitive fields or cover them with an opaque solid block, then inspect the exported image to confirm no values remain.
