[Home](Home)

# Getting started

Install [Google Services](https://homey.app/a/nl.qluster-it.GoogleServices/) on a compatible Homey Pro (app requirement: Homey software 5.0.0 or later). Use Homey's web app for the Advanced Flow examples.

## Choose what you need

| Feature | Google setup | What you get |
| --- | --- | --- |
| [Text-to-Speech](Device-Text-to-Speech) | Google Cloud project, billing, Text-to-Speech API and service-account JSON | Configurable speech audio hosted temporarily by Homey |
| [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) | No Google Cloud account or key configured in this app | Short speech URL hosted by Google |
| [Google Translate](Device-Google-Translate) | Google Cloud project, Translation API, service-account JSON and project ID; check current billing requirements | Translated text |
| [YouTube](Device-YouTube) | Google Cloud project, YouTube Data API v3 and API key | First matching video ID and link |
| [Maps](Device-Maps) | Billed Google Cloud project, Routes API and a Maps API key | Travel time, distance and estimated arrival |

![The actual Cloud credential fields in Google Services](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/setup-credentials-browser.png)

*The actual Cloud credential fields in Google Services. Credentials were cleared from this view for privacy.*

These are separate requirements. A Homey account is not a Google Cloud account. A service-account JSON is not a YouTube API key; configuring one does not configure the other. Non-Cloud speech does not require the cloud JSON. You still need internet access for these services.

## Google Cloud setup

1. Sign in to [Google Cloud Console](https://console.cloud.google.com/) with your own Google account and create or select a project.
2. For cloud speech, [enable billing](https://cloud.google.com/billing/docs/how-to/modify-project) and enable the **Cloud Text-to-Speech API** in the [API library](https://console.cloud.google.com/apis/library). For translation enable **Cloud Translation API**, and check the project's current billing status and requirements. For YouTube search enable **YouTube Data API v3**.
3. For speech or translation, [create a service account](https://cloud.google.com/iam/docs/service-accounts-create) with only the permissions needed for your chosen services. If your organization permits service-account keys, [create and download a JSON key](https://cloud.google.com/iam/docs/keys-create-delete). This file is a secret; do not share, commit, or paste it into forums. Avoid granting the project Owner role suggested in older community posts.
4. For YouTube, create an API key in the project's Credentials page; restrict it as appropriate for your setup. Test that the restriction permits Homey's requests. See [Google's key guidance](https://cloud.google.com/docs/authentication/api-keys).
5. For Maps, follow [Google Maps setup](App-Settings-Maps), then return here if you also want another service.
6. In Homey, open **Apps → Google Services → Settings**, enter only the values needed for your chosen features and select **Save settings**. See [App settings](App-Settings).

Google controls API availability, quotas and billing. Some APIs require a billing account, but linking one does not itself mean a charge. Google offers free allowances or quotas for some services, so typical personal or home use may fit within them; this is not guaranteed. Charges depend on the APIs, voices and usage, and may apply beyond relevant allowances. Check [speech pricing](https://cloud.google.com/text-to-speech/pricing), [translation pricing](https://cloud.google.com/translate/pricing), [YouTube quota information](https://developers.google.com/youtube/v3/getting-started#quota) and [Maps pricing](https://developers.google.com/maps/billing-and-pricing/pricing). Monitor actual project usage; a budget alert is not a spending cap. Do not rely on old forum limits.

## Add a device and test

In Homey choose **Add device**, select Google Services and the device type, then follow the pairing screen. Add separate instances when you want independent settings, announcement destinations or saved trips. Open [Devices](Devices) for setup. For direct speaker playback, choose a speaker in the Flow card or set a device default under [Speaker settings](App-Settings-Speakers); then try the [announcement examples](Flow-Examples#play-an-announcement). The Maps app condition can compare a fresh estimate to a limit without a device.
