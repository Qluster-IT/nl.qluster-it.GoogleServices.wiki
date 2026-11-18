[Home](Home)

# App settings

In Homey, open **Apps → Google Services → Settings**. These settings apply to the whole app. Device settings such as speech speed and saved route endpoints are under [Devices](Devices).

![App settings steps: enter the needed credential, save settings, check the service with a short test](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/save-settings.svg)

*Illustration: save the credential first, then test the service. Cloud speech also needs a voice selected and saved.*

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

## Save and check

Select **Save settings**. **Settings saved.** confirms that Homey stored your changes, not that Google accepted a request. If one field cannot be saved, earlier changes may already be saved; read the message and retry. After saving or rotating a credential, try the relevant [first Flow](Flow-Examples) or [Maps example](Maps-Examples). Don't share keys, device locations or generated speech URLs when reporting a problem.
