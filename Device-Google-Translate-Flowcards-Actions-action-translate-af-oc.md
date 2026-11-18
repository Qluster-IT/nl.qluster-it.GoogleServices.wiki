[Home](Home) / [Devices](Devices) / [Google Translate](Device-Google-Translate) / [Flowcards](Device-Google-Translate-Flowcards) / [Actions](Device-Google-Translate-Flowcards-Actions)

# Translate Text from Source Language into Target Language (with tokens)

Translates using selected or device-default languages and returns tokens.

## Inputs

- **Text** (`translate`): Text to translate.
- **Source Language** (`sourcelanguagecode`): Choose a source language; if omitted, the device Language is used.
- **Target Language** (`targetlanguagecode`): Choose the target language; actions fall back to Default TargetLanguage when omitted.

## Outputs and behavior

- **Text to translate** (`text`): Input after supported BLL expressions are evaluated.
- **Translation** (`translation`): Translated text.
- **Source language** (`sourcelanguagecode`): Source language code used.
- **Target langauge** (`targetlanguagecode`): Target language code used.

The app updates the device’s last input and translation. The action decodes Better Logic Library expressions and uses the device settings when language inputs are omitted.

## Example

Follow [Translate a message](Flow-Examples#translate-a-message). Enter `Hello`, use English as source and Dutch as target. A successful result is typically “Hallo”; connect **Translation** to a notification. Google controls the wording.

[Device setup](Device-Google-Translate) · [Actions](Device-Google-Translate-Flowcards-Actions) · [Troubleshooting](Troubleshooting)
