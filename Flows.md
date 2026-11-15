[Home](Home)

# Flow cards

Cards belong to devices; there are no separate app-only card groups. Choose the device instance in Homey. Some cards look alike but differ in their inputs or output tokens. “With tokens” below identifies the Advanced Flow variant.

## Device flowcards

### Text-to-Speech

[Text-to-Speech Flowcards](Device-Text-to-Speech-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Url triggered](Device-Text-to-Speech-Flowcards-Triggers-cloudurl-trigger) | Passes the generated speech URL to a Flow. |
| [Finished](Device-Text-to-Speech-Flowcards-Triggers-finished-trigger) | Scheduled completion event; see the current limitation. |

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
| [Start saying Text](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts) | Generates a speech URL and triggers the URL Flow. |
| [Start saying Text slow speed](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-slow) | Generates a slow speech URL and triggers the URL Flow. |
| [Start saying Text (with tokens)](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-af) | Generates a speech URL and returns tokens. |
| [Start saying Text slow speed (with tokens)](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions-start-googletts-slow-af) | Generates a slow speech URL and returns tokens. |

### Google Translate

[Google Translate Flowcards](Device-Google-Translate-Flowcards)

#### Conditions

| Card | Purpose |
| --- | --- |
| [Translate Text into Target Language](Device-Google-Translate-Flowcards-Conditions-condition-translate) | Translates using the device source and stores the result. |

#### Actions

| Card | Purpose |
| --- | --- |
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
| [Search Text (with tokens)](Device-YouTube-Flowcards-Actions-youtube-search-af) | Finds the first matching video and returns its details. |

## Related guides

- [Reproducible Flow examples](Flow-Examples)
- [Cloud setup and billing](Getting-Started#google-cloud-setup)
- [Troubleshooting](Troubleshooting)
