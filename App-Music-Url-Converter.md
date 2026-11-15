# Music Url Converter integration

[Home](Home) · [Flow examples](Flow-Examples)

Music Url Converter can optionally play Google's generated speech on Homey's
supported built-in speaker. Google Services produces an audio URL, not the
speaker command.

## Set up and test

1. Make [a plain announcement](Flow-Examples#play-an-announcement) work.
2. Install Music Url Converter and follow
   [its first-sound setup](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound).
3. Follow [Play on a supported Homey speaker](Flow-Examples#play-on-a-supported-homey-speaker).
4. Connect the speech trigger's **Url** token to **Play URL**'s URL field.
   Test with a short sentence.

The converter needs the local speaker feature and a supported audio response.
Check its [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits).
Avoid sending the same URL through both a trigger route and a direct action
route to the same player, or it may play twice.
