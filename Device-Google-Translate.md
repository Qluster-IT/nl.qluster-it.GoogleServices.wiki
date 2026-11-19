[Home](Home) / [Devices](Devices)

# Google Translate

![Google Translate device artwork](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/translate.png)

*Device artwork from Google Services.*

Translate text through Google Cloud Translation. Add **Google Translate** after setting up the [service account and project](Getting-Started#google-cloud-setup), and enter both JSON and project ID in [App settings](App-Settings).

## Device settings and results

**Language** is the source language used by the condition and as a fallback for actions. Pairing uses Homey's language code when available, otherwise `en-GB`. **Default TargetLanguage** defaults to `en-GB` and is a fallback for actions when no target is provided. Select the appropriate source and target; the app sends an explicit source rather than requesting automatic detection.

The device stores the last input as **To translate** and the result as **Translation**. Actions with output tokens return the input, translation, source and target for that run; use these in Advanced Flow when possible so overlapping requests do not confuse a shared last value. The condition updates device values and returns true after a successful translation, but does not return action tokens. Its language choices come from the fixed dropdown; action language suggestions come from Google's supported-language list.

For a reproducible translation see [Flow examples](Flow-Examples#translate-a-message). Text sent to Google may be billed; don't send private information unless appropriate.

![Google Services Flow card example: Device settings and results](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/translation-flow-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

## Flow cards

[Open Google Translate Flowcards](Device-Google-Translate-Flowcards) · [All cards](Flows) · [Examples](Flow-Examples) · [Troubleshooting](Troubleshooting)
