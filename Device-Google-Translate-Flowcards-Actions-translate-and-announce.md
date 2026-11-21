[Home](Home) / [Devices](Devices) / [Google Translate](Device-Google-Translate) / [Flowcards](Device-Google-Translate-Flowcards) / [Actions](Device-Google-Translate-Flowcards-Actions)

# Translate and announce text on a speaker

Translate the text using this device's source language, then play the result directly on selected speakers.

## Inputs

| Input | Meaning |
| --- | --- |
| **Text** | Text to translate. BLL coding is supported. |
| **Target language** | Optional language selection. If empty, the device's **Default TargetLanguage** is used. |
| **Speaker** | Optional speaker, saved group or **All speakers** choice. If empty, the device's default speaker is used; set a default in Pair or Repair if needed. |
| **Speaker volume (%)** | Optional value from 0 to 100. Empty leaves volume unchanged; `0` is a valid override. |
| **Sonos mode** | **Use device default**, **Play Separately** or **Play in Sync**. The app setting is the default, the device's Advanced Settings can override it, and this card can override both. |
| **Completion** | **continue** (default) continues after playback starts. **wait to finish** waits for playback and restoration where supported. |

Basic Google TTS supports up to 200 characters of translated speech. In Pair or Repair, opt into Cloud Text-to-Speech for this device and configure preferred voices by announcement language when you need Cloud voices. A matching regional voice can be used for a regional target language; a voice from another region is not substituted.

Targets include Google Cast, Sonos and compatible UPnP/DLNA speakers on Homey's local network. Translation and speech requests may use quota or incur charges. Read [speaker settings](App-Settings-Speakers) for group selection and Sonos modes.

When **Run When cards for speaker announcements** is enabled in the device settings, a successful direct announcement fires [Translation announced on a speaker](Device-Google-Translate-Flowcards-Triggers-translation-announced). It is off by default; failed playback does not fire the trigger.

## Example

Enter `The front door is open.` and choose the target language and speaker. Use **wait to finish** if later Flow steps need to wait for playback and restoration. Connect the error path to a private notification.

[Device setup](Device-Google-Translate) · [Actions](Device-Google-Translate-Flowcards-Actions) · [Triggers](Device-Google-Translate-Flowcards-Triggers)
