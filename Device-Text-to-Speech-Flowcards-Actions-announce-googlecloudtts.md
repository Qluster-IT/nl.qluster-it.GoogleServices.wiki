[Home](Home) / [Devices](Devices) / [Text-to-Speech](Device-Text-to-Speech) / [Flowcards](Device-Text-to-Speech-Flowcards) / [Actions](Device-Text-to-Speech-Flowcards-Actions)

# Announce text on a speaker (Cloud Text-to-Speech)

Generate speech with this device's Cloud Text-to-Speech settings and play it directly on selected speakers. This action does not need a separate URL-player action.

## Inputs

| Input | Meaning |
| --- | --- |
| **Text** | Text or supported SSML. BLL coding is supported. The device's Cloud voice and audio settings are used. |
| **Speaker** | Optional speaker, saved group or **All speakers** choice. If empty, the device's default speaker is used; set a default in Pair or Repair if needed. |
| **Speaker volume (%)** | Optional value from 0 to 100. Empty leaves volume unchanged; `0` is a valid override. This is speaker volume, not Cloud Text-to-Speech volume gain. |
| **Sonos mode** | **Use device default**, **Play Separately** or **Play in Sync**. The app setting is the default, the device's Advanced Settings can override it, and this card can override both. |
| **Completion** | **continue** (default) continues after playback starts. **wait to finish** waits for playback and restoration where supported. |

Supported targets include Google Cast, Sonos and compatible UPnP/DLNA speakers on Homey's local network. Read [speaker settings](App-Settings-Speakers) for discovery, saved groups and Sonos modes.

Playback or restoration errors fail the action. Speaker volume is restored where supported unless it changed during the announcement. If **Run When cards for speaker announcements** is enabled in the device settings, a successful direct announcement can fire the URL trigger and the timed **Finished** trigger. Those triggers are disabled for direct playback by default. **Finished** uses the audio duration and device delay, not speaker feedback.

## Example

Connect **Start** to this action, enter `Dinner is ready.`, choose a speaker and set **Completion** to **wait to finish** if later Flow steps must wait. Connect the error path to a private notification. For the setup and mode choices, see [Play an announcement](Flow-Examples#play-an-announcement).

[Device setup](Device-Text-to-Speech) · [Actions](Device-Text-to-Speech-Flowcards-Actions) · [Speaker settings](App-Settings-Speakers)
