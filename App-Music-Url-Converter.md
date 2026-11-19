# Music Url Converter integration

[Home](Home) · [Flow examples](Flow-Examples)

Music Url Converter can optionally play Google's generated speech on Homey's
supported built-in speaker. Google Services produces an audio URL, not the
speaker command.

## Set up and test

![Google Services Flow card example: Set up and test](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/homey-speaker-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Set up [cloud speech](Device-Text-to-Speech) and a default voice.
2. On a Homey with supported built-in playback, install Music Url Converter and follow
   [its first-sound setup](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound).
3. Follow [Play on a supported Homey speaker](Flow-Examples#play-on-a-supported-homey-speaker).
4. Connect the speech action's **Url** token (or the trigger's **Url** in a regular Flow) to **Play URL**'s URL field.
   Test with a short sentence.

The converter needs the local speaker feature and a supported audio response.
Check its [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits).
Avoid sending the same URL through both a trigger route and a direct action
route to the same player, or it may play twice.
