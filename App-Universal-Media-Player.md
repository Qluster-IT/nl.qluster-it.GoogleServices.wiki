# Universal Media Player integration

[Home](Home) · [Flow examples](Flow-Examples)

Universal Media Player can optionally provide a chime before Google speech.
It browses a UPnP media server and returns a file URL; a compatible player
must play both the chime and the speech.

## Set up and test

![Google Services Flow card example: Set up and test](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/chime-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Add a [UPnP Player](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/wiki/Getting-Started)
   and verify one short known-good sound.
2. Make [Google's announcement route](Flow-Examples#play-an-announcement) work.
3. Follow [Play a sound before speech](Flow-Examples#play-a-sound-before-speech).
4. Use the media action's direct **Url** output with **Finish** off, then
   test the delay before starting speech.

Universal Media Player has a current URL-trigger filter limitation, so the
first test uses direct Advanced Flow outputs. Neither returned duration nor
a waiting speech condition confirms actual speaker completion. Test spacing
on your real destination before combining longer messages.
