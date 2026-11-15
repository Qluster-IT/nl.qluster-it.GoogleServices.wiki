[Home](Home) / [Devices](Devices) / [Google Translate](Device-Google-Translate) / [Flowcards](Device-Google-Translate-Flowcards) / [Conditions](Device-Google-Translate-Flowcards-Conditions)

# Translate Text into Target Language

Translates using the device source and stores the result.

## Inputs

- **Text** (`translate`): Text to translate.
- **Translate** (`targetlanguagecode`): Choose the target language; actions fall back to Default TargetLanguage when omitted.

## Outputs and behavior

No card output tokens. The condition succeeds after its operation; device values may be used by later cards.

The app updates the device’s last input and translation. The source is the device Language and this condition does not decode Better Logic Library expressions.

## Example

Follow [Translate a message](Flow-Examples#translate-a-message). Enter `Hello`, use English as source and Dutch as target. A successful result is typically “Hallo”; read the device translation value after the card completes. Google controls the wording.

[Device setup](Device-Google-Translate) · [Conditions](Device-Google-Translate-Flowcards-Conditions) · [Troubleshooting](Troubleshooting)
