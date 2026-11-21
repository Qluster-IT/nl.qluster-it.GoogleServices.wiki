[Home](Home) / [Devices](Devices) / [Text-to-Speech (Non-Cloud)](Device-Text-to-Speech-Non-Cloud) / [Flowcards](Device-Text-to-Speech-Non-Cloud-Flowcards) / [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions)

# Announce text on a speaker (Non-Cloud)

Speak a short message directly on selected speakers without configuring a Google Cloud account. This action uses the device's language and the basic Google TTS service.

## Inputs

| Input | Meaning |
| --- | --- |
| **Text** | Text to announce; the action supports up to 200 characters. BLL coding is supported. |
| **Speaker** | Optional speaker, saved group or **All speakers** choice. If empty, the device's default speaker is used; set a default in Pair or Repair if needed. |
| **Speaker volume (%)** | Optional value from 0 to 100. Empty leaves volume unchanged; `0` is a valid override. |
| **Sonos mode** | **Use device default**, **Play Separately** or **Play in Sync**. The app setting is the default, the device's Advanced Settings can override it, and this card can override both. |
| **Completion** | **continue** (default) continues after playback starts. **wait to finish** waits for playback and restoration where supported. |

Targets include Google Cast, Sonos and compatible UPnP/DLNA speakers on Homey's local network. The basic speech service has no guaranteed usage allowance. Read [speaker settings](App-Settings-Speakers) for speaker discovery, groups and Sonos modes.

Direct playback errors fail the action. Speaker volume is restored where supported unless it changed during playback. Enable **Run When cards for speaker announcements** in the device settings if successful announcements should also fire the URL trigger. It is off by default.

## Example

Connect **Start** to this action and enter a short sentence in a language supported by the device. Choose a speaker or leave the input empty to use its default. See [Play an announcement](Flow-Examples#play-an-announcement) for setup and Flow connections.

[Device setup](Device-Text-to-Speech-Non-Cloud) · [Actions](Device-Text-to-Speech-Non-Cloud-Flowcards-Actions) · [Speaker settings](App-Settings-Speakers)
