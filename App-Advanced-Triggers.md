# Advanced Triggers integration

[Home](Home) · [Flow examples](Flow-Examples)

Advanced Triggers can optionally route announcement requests to a shared
receiving Flow. Its Sequential mode queues Flow work, not verified speaker
playback.

## Set up and test

![Advanced Triggers receiver sends Text 1 to the Google speech condition; the Url trigger sends audio to the player](https://raw.githubusercontent.com/wiki/Qluster-IT/nl.qluster-it.GoogleServices/images/sequential-speech.svg)

*Illustration: one connection carries the sentence; a separate Flow connection carries the audio URL.*

1. Make the [trigger-based Google announcement route](Flow-Examples#play-an-announcement) work with an app default voice.
2. Follow [the Advanced Triggers Google Services guide](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/App-Google-Services) for its sender and receiver setup. Use the same event name on both and select **Sequential** on the receiver.
3. Connect the receiver's **Text 1** to **Text** on **Start saying Text and finish**. In the separate **Url triggered** Flow, pass **Url** to the player's URL argument.
4. Save both, then send `Dinner is ready.` in **Text 1**. Confirm that the player speaks it. If not, test the URL route on its own first.
5. Before trying several requests, follow the [Sequential example](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Examples#run-requests-one-after-another).

A waiting Google condition provides an estimated duration-based wait.
Read [the timing discussion](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/wiki/Execution-and-Debounce#sequential-is-not-a-speaker-playback-detector)
and [sound-before-speech example](Flow-Examples#play-a-sound-before-speech).
Firmware and the player's completion behavior affect ordering; do not assume
the queue proves every spoken message finished.
