[Home](Home)

# Flow cards

Use the Google Services app condition to check a fresh Maps estimate without a device. For the other cards, select the device in Homey. Some cards look alike but differ in their inputs or output tokens. “With tokens” below identifies the version that supplies outputs in Advanced Flow.

- [App flowcards](#app-flowcards)
- [Text-to-Speech](#text-to-speech)
- [Text-to-Speech (Non-Cloud)](#text-to-speech-non-cloud)
- [Google Translate](#google-translate)
- [YouTube](#youtube)
- [Maps](#maps)

## App flowcards

### Conditions

[App conditions](Flows-Conditions)

| Card | Purpose |
| --- | --- |
| [A new route estimate takes longer than a limit](Flows-Conditions-maps-trip-takes-longer) | Compare a fresh Maps estimate to a threshold, without updating a device. |

## Device flowcards

### Text-to-Speech

[Text-to-Speech Flowcards](Device-Text-to-Speech-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Url triggered](Device-Text-to-Speech-Flowcards-Triggers-cloudurl-trigger) | Passes the generated speech URL to a Flow. |
| [Finished](Device-Text-to-Speech-Flowcards-Triggers-finished-trigger) | Fires after the generated audio duration and device delay; it is not speaker feedback. |

#### Conditions

| Card | Purpose |
| --- | --- |
| [Start saying Text in Voice speed Speed pitch Pitch with volume gain Volume Gain and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-voice-speed-pitch-volume) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Get URL for saying Text](Device-Text-to-Speech-Flowcards-Conditions-condition-googlecloudtts) | Generates a URL and updates device values without triggering playback. |
| [Get URL for saying Text speed Speed](Device-Text-to-Speech-Flowcards-Conditions-condition-googlecloudtts-speed) | Generates a URL and updates device values without triggering playback. |
| [Get URL for saying for Text speed Speed pitch Pitch](Device-Text-to-Speech-Flowcards-Conditions-condition-googlecloudtts-speed-pitch) | Generates a URL and updates device values without triggering playback. |
| [Start saying Text and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text with volume gain Volume Gain and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-volume) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text speed Speed and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-speed) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text speed Speed pitch Pitch and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-speed-pitch) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text speed Speed pitch Pitch with volume gain Volume Gain and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-speed-pitch-volume) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text in Voice and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-voice) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text in Voice with volume gain Volume Gain and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-voice-volume) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text in Voice speed Speed and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-voice-speed) | Generates speech, triggers the URL Flow and waits for estimated completion. |
| [Start saying Text in Voice speed Speed pitch Pitch and finish](Device-Text-to-Speech-Flowcards-Conditions-condition-say-googlecloudtts-voice-speed-pitch) | Generates speech, triggers the URL Flow and waits for estimated completion. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Announce text on a speaker](Device-Text-to-Speech-Flowcards-Actions-announce-googlecloudtts) | Generates Cloud speech and plays it directly on selected speakers. |
| [Start saying Text in Voice speed Speed pitch Pitch with volume gain Volume Gain (with tokens)](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-volume-af) | Generates speech and triggers the URL Flow; also returns tokens. |
| [Start saying Text in Voice speed Speed pitch Pitch with volume gain Volume Gain](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-volume) | Generates speech and triggers the URL Flow. |
| [Start saying Text](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts) | Generates speech and triggers the URL Flow. |
| [Start saying Text with volume gain Volume Gain](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-volume) | Generates speech and triggers the URL Flow. |
| [Start saying Text speed Speed](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-speed) | Generates speech and triggers the URL Flow. |
| [Start saying Text speed Speed pitch Pitch](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-speed-pitch) | Generates speech and triggers the URL Flow. |
| [Start saying Text in Voice](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice) | Generates speech and triggers the URL Flow. |
| [Start saying Text in Voice with volume gain Volume Gain](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-volume) | Generates speech and triggers the URL Flow. |
| [Start saying Text in Voice speed Speed](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed) | Generates speech and triggers the URL Flow. |
| [Start saying Text in Voice speed Speed pitch Pitch](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch) | Generates speech and triggers the URL Flow. |
| [Start saying Text in Voice speed Speed pitch Pitch (with tokens)](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-af) | Generates speech and triggers the URL Flow; also returns tokens. |

### Text-to-Speech (Non-Cloud)

[Text-to-Speech (Non-Cloud) Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Url triggered](Device-Text-to-Speech-Non-Cloud-Flowcards-Triggers-url-trigger) | Passes the generated speech URL to a Flow. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Announce text on a speaker](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-announce-googletts) | Plays short speech directly on selected speakers. |
| [Start saying Text](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts) | Generates a speech URL and triggers the URL Flow. |
| [Start saying Text slow speed](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-slow) | Generates a slow speech URL and triggers the URL Flow. |
| [Start saying Text (with tokens)](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-af) | Triggers the URL Flow and returns tokens. |
| [Start saying Text slow speed (with tokens)](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-slow-af) | Triggers the URL Flow and returns tokens for slow speech. |

### Google Translate

[Google Translate Flowcards](Device-Google-Translate-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Translation announced on a speaker](Device-Google-Translate-Flowcards-Triggers-translation-announced) | Runs after successful direct playback when enabled in device settings. |

#### Conditions

| Card | Purpose |
| --- | --- |
| [Translate Text into Target Language](Device-Google-Translate-Flowcards-Conditions-condition-translate) | Translates using the device source and stores the result. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Translate and announce text on a speaker](Device-Google-Translate-Flowcards-Actions-translate-and-announce) | Translates and plays the result directly on selected speakers. |
| [Translate Text from Source Language into Target Language](Device-Google-Translate-Flowcards-Actions-action-translate-oc) | Translates using selected or device-default languages and updates device values. |
| [Translate Text from Source Language into Target Language (with tokens)](Device-Google-Translate-Flowcards-Actions-action-translate-af-oc) | Translates using selected or device-default languages and returns tokens. |

### YouTube

[YouTube Flowcards](Device-YouTube-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [YouTube triggered](Device-YouTube-Flowcards-Triggers-youtube-trigger) | Runs when a video search finds a result. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Search Text](Device-YouTube-Flowcards-Actions-youtube-search) | Finds the first matching video and triggers the result Flow. |
| [Search Text (with tokens)](Device-YouTube-Flowcards-Actions-youtube-search-af) | Triggers the result Flow and returns the video's details. |

### Maps

[Maps Flowcards](Device-Maps-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Saved route refreshed](Device-Maps-Flowcards-Triggers-maps-route-updated) | Use the current estimate after a successful refresh. |
| [Travel time changed](Device-Maps-Flowcards-Triggers-maps-travel-time-changed) | Compare two successful refreshes when the displayed minutes change. |
| [Saved route refresh failed](Device-Maps-Flowcards-Triggers-maps-refresh-failed) | Handle a failed saved-route refresh. |

#### Conditions

| Card | Purpose |
| --- | --- |
| [Saved route results are available](Device-Maps-Flowcards-Conditions-maps-route-available) | Check whether the device has a numeric reading. |
| [Travel time exceeds a limit](Device-Maps-Flowcards-Conditions-maps-travel-time-above) | Compare the stored estimate without a new Google request. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Refresh saved Google Maps route](Device-Maps-Flowcards-Actions-maps-refresh-route) | Refresh the selected device and fire its result trigger. |
| [Calculate a one-off Google Maps route](Device-Maps-Flowcards-Actions-maps-calculate-route) | Return a fresh estimate without changing the selected device. |

## Related guides

- [Reproducible Flow examples](Flow-Examples)
- [Maps examples](Maps-Examples)
- [BLL coding](BLL-Coding)
- [Cloud setup and billing](Getting-Started#google-cloud-setup)
- [Troubleshooting](Troubleshooting)
