[Home](Home) / [Devices](Devices)

# Text-to-Speech

![Text-to-Speech device artwork](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/googlecloudtts.png)

*Device artwork from Google Services.*

Make speech with Google Cloud voices. The app creates an audio file and supplies a temporary local URL, or can play it directly on a supported speaker.

## Before you start

Complete [cloud speech setup](Getting-Started#google-cloud-setup), save the JSON and choose a default voice in [App settings](App-Settings). Add **Text-to-Speech** in Homey. Your player must accept the chosen audio format and reach Homey's local address on TCP port 47333.

![Live Homey Flow editor screenshot of a Cloud Text-to-Speech action](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/cloud-tts-card-live.png)

*Live HP2023 capture: the device's basic Cloud Text-to-Speech action with an example announcement.*

## Device settings

| Setting | Meaning and default |
| --- | --- |
| Speed % | Speech rate, default 1; range 0.25–4. A value of 1 is normal. |
| Pitch | Default 0; range −20 to 20 semitones. |
| Delay for each file to (finish) playing in ms | Extra time added to the measured audio duration for the completion timer; default 1000 ms. Set `0` for no extra delay. |
| Device Profile | Audio effect profile, default No Profile. Choose the closest output device; see [Google audio profiles](https://cloud.google.com/text-to-speech/docs/audio-profiles). |
| Volume Gain (dB) | Default 0; range −96 to 16. Start low; more than +10 dB generally brings little benefit. |
| Prefix Pause (ms) / Suffix Pause (ms) | Default 0; range 0–60000. Prefix can make room for a speaker's startup sound. Test suffix pauses with your own text before relying on them. |
| Always use SSML | Default off; wraps plain input in speak tags. SSML is Google's speech markup language. |
| Encoding | MP3 by default; LINEAR16 produces WAV. Choose a format your player supports. |

Card inputs override the corresponding settings when provided; an explicit pitch or volume gain of `0` is an override. A voice selected on the card takes priority over the device voice selected in Pair or Repair, followed by the app-wide default.

## Audio, timing and privacy

Cloud audio URLs use plain HTTP on your local network. Anyone who can reach the URL can listen while it remains cached; don't expose the port to the internet or use sensitive announcements on untrusted networks. Homey keeps up to 100 recently used recordings in memory; old URLs stop working after eviction or app restart. Matching requests can reuse audio. The duration token is milliseconds and is an estimate based on the generated file, not a confirmation from the speaker. New speech on the same device replaces its pending completion timer.

“Get URL” conditions update the device URL and duration but do not trigger playback. “Start saying … and finish” conditions trigger the URL route and wait for the estimated duration plus delay. This is not player feedback. A new request on the same device can end the earlier wait early. **Finished** fires after the generated duration plus delay, but does not confirm playback. If your device is missing its URL or duration readings, try **Repair**. See [the announcement example](Flow-Examples#play-an-announcement).

## Direct speaker announcements

Use **Announce text on a speaker** to generate and play speech directly on Google Cast, Sonos or a compatible UPnP/DLNA speaker. It uses this device's Cloud voice and audio settings; no separate player URL action is needed. Choose a speaker or saved group in the card, or leave **Speaker** empty to use the device default. The optional card settings control speaker volume, the Sonos mode and whether the Flow continues immediately or waits for playback and restoration where supported.

The device setting **Run When cards for speaker announcements** is off by default. When enabled, successful direct playback can also run the URL trigger and **Finished**. **Finished** is timed from the generated audio duration and device delay, not actual speaker feedback. A playback or restoration failure does not count as a successful announcement. See [speaker settings](App-Settings-Speakers) and the [direct announcement card](Device-Text-to-Speech-Flowcards-Actions-announce-googlecloudtts).

For a chime followed by speech, and for spacing out sentences, see [Play a sound before speech](Flow-Examples#play-a-sound-before-speech). Direct speaker announcements can be queued while a previous managed announcement finishes; URL-based speech timing does not confirm player completion.

## SSML example

![Live Homey Flow editor screenshot of a Cloud Text-to-Speech card containing SSML](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/cloud-tts-ssml-live.png)

*Live HP2023 capture: the Text input contains SSML markup for a short pause between phrases.*

Google accepts supported [SSML](https://cloud.google.com/text-to-speech/docs/ssml), for example:

```xml
<speak>Hello.<break time="1s"/>Dinner is ready.</speak>
```

Send this as the Text argument. Use a valid single `<speak>` root and test with your chosen voice; unsupported markup can fail.

## Flow cards

[Open Text-to-Speech Flowcards](Device-Text-to-Speech-Flowcards) · [All cards](Flows) · [Examples](Flow-Examples) · [Troubleshooting](Troubleshooting)
