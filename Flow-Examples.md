[Home](Home) / [Flows](Flows)

# Flow examples

- [Play an announcement](#play-an-announcement)
- [Play a sound before speech](#play-a-sound-before-speech)
- [Translate a message](#translate-a-message)
- [Search YouTube](#search-youtube)
- [Combine translation and speech](#combine-translation-and-speech)
- [Maps examples](Maps-Examples)

Use Homey's Advanced Flow editor and a manual **Start** for tests. Save before running. Text in `code` is an example you can enter; insert named tokens using Homey's token picker.

## Play an announcement

**Before you start:** set up [Text-to-Speech](Device-Text-to-Speech) and a speaker with a Homey action that accepts an audio URL. For cloud speech the speaker must reach Homey on port 47333 and support your encoding (MP3 by default).

![Google Services Flow card example: Play an announcement](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/announcement-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Connect **Start** to [Start TTS with voice at speed with pitch (with tokens)](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-af). Enter `Dinner is ready.` Choose an English voice, set **Speed** to `1` and **Pitch** to `0`; leave device pitch at `0` too.
2. Connect the successful output to your speaker's play-URL action. Put the speech action's **Url** token in the player's URL argument.
3. Add a private failure notification on the speech action's error path. Save and run: you should hear the sentence. **Duration** is audio length in milliseconds, not a playback acknowledgment. If the Flow succeeds but there is no sound, [check the player and URL](Troubleshooting#speech-url-does-not-play).

For regular Flows or waiting conditions, make one enabled Flow with **Url triggered** for the same speech device, passing its **Url** token to the player. A different Flow can then run **Start TTS**. Choose either this trigger route or the direct token connection for the same player; cloud token actions also fire the trigger. For [Non-Cloud speech](Device-Text-to-Speech-Non-Cloud) use its own **Start TTS** action or **Url triggered** card and a short text up to 200 characters.

This follows the app author's [announcement tutorial](https://community.homey.app/t/43481). [Edgar's Advanced Flow](https://community.homey.app/t/71507/1) routes announcements by room with sensors and variables; Google Services doesn't determine your room.

### Play on a supported Homey speaker

Use [Music Url Converter](App-Music-Url-Converter) only on Homey models with supported speaker playback. With the setup above, connect the speech action's **Url** token to Music Url Converter's **Play URL** action, URL field. If using the trigger route instead, use that trigger's **Url**, not both routes. Test with `Dinner is ready.` in MP3. The converter's action completion does not confirm the speaker finished.

![Google Services Flow card example: Set up and test](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/homey-speaker-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

## Play a sound before speech

**Before you start:** make the announcement work, set the default cloud voice, and set up [Universal Media Player](App-Universal-Media-Player) with a UPnP server (a server that shares media on your network). Put a short, known two-second MP3 such as `chime.mp3` on that server. Use the player that already plays your announcements.

![Google Services Flow card example: Set up and test](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/chime-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Start with Universal Media Player's **Play a UPnP file** action that returns tokens. Select your chime in **File** and leave **Finish** off. Use the action's **Url** in the speaker action's URL field, not a separate UPnP URL trigger.
2. On the speaker action's success path, add a four-second delay before the [speech action with tokens](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-af) above. Enter `Dinner is ready.` Use its **Url** in a second speaker action. Connect errors to a notification, not to the next audio action.
3. Save and run. Expect the chime, then the sentence. Allow more time if they overlap or the chime starts late. Prefer actual playback completion from the player if it provides it.

For two spoken messages with an enabled trigger-based player Flow, use two **Start saying Text and finish** conditions chained from the first condition's true path to the next, with Text `Dinner is ready.` and `Please come to the table.` The conditions wait for the generated duration plus the device's delay, not for feedback from the speaker. Another speech request to the same device can replace the pending timer. See the [Advanced Triggers discussion](https://community.homey.app/t/65651/163) and [optional sequencing](App-Advanced-Triggers); Google Services does not queue independent requests.

![Google Services Flow card example: Play a sound before speech](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/two-speech-conditions-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

## Translate a message

**Before you start:** configure the Cloud Translation JSON and project ID, and add [Google Translate](Device-Google-Translate).

![Google Services Flow card example: Device settings and results](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/translation-flow-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Connect **Start** to [Translate (with tokens)](Device-Google-Translate-Flowcards-Actions-action-translate-af-oc). Enter `Hello`, choose **English** (`en`) under **Source Language** and **Dutch** (`nl`) under **Target Language**.
2. Connect the success path to a notification. Insert **Translation** in the message. Connect the error path to a separate translation failure message.
3. Save and run. Expect a Dutch translation, typically “Hallo”. If suggestions are empty, check [translation troubleshooting](Troubleshooting#translation-or-language-suggestions-fail).

## Search YouTube

**Before you start:** enable YouTube Data API v3, save a [YouTube API key](App-Settings#google-api-key-for-youtube) and add [YouTube](Device-YouTube).

![Google Services Flow card example: Setup and behavior](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/youtube-flow-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Connect **Start** to [Search within YouTube (with tokens)](Device-YouTube-Flowcards-Actions-youtube-search-af). Enter `Homey smart home`.
2. Connect success to a notification with **YouTube link** in its message. Add a separate error notification for no result, invalid key or quota issues.
3. Save and run. Expect a link to the first video in this search; results vary. The action also fires **YouTube triggered**. Use one result path per notification to avoid duplicates.

## Combine translation and speech

**Before you start:** make the translation and cloud announcement above work.

![Google Services Flow card example: Combine translation and speech](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/translated-announcement-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Keep the **Translate (with tokens)** action and its `Hello`, **English** → **Dutch** inputs. On success, connect to the [cloud speech action with tokens](Device-Text-to-Speech-Flowcards-Actions-start-googlecloudtts-voice-speed-pitch-af).
2. Insert **Translation** into the speech card's **Text**. Select a Dutch voice, **Speed** `1` and **Pitch** `0` (also `0` on the device). Connect success to the speaker action with **Url** in its URL field.
3. Connect both error paths to notifications, not the speaker. Save and run. Expect the player to speak the Dutch translation. Don't also route the trigger to the same speaker.

To add the current time or another expression to **Text**, see [BLL coding](BLL-Coding). For a trip estimate, go to [Maps examples](Maps-Examples).
